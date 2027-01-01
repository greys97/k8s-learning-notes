y 5 完整学习笔记（2027-01-01 · 节点/实例失败实操 + 云工单沙盘）

**主题**：K8s 节点维护（cordon/drain/uncordon）+ 节点 NotReady 模拟与恢复 + 云支持工单 SOP 沙盘  
**环境**：本地 master（`192.168.192.130`）+ worker（`192.168.192.131`），K8s v1.28.2，Rocky 9.3，Flannel；阿里云西南1（成都）免费 VPC/交换机 + 只读 RAM `trainee-ops`；未创建收费 ECS/EIP/SLB。  
**目标岗位口径**：云技术支持 / 云原生运维（成都 12–15k）  
**安全提醒**：提交 GitHub 前先脱敏账号 ID、请求 ID、公网 IP、具体资源 ID；AK/私钥/Token 绝不入库。

---

## 一、今日完成与验收清单

| 项 | 状态 | 说明 |
|---|---|---|
| 确认 `middleware` 资源归属 | ✅ | 原 `redis-test` / `rabbitmq-test` 为裸 Pod（无 Deployment/RS）；后确认 `demo-web` 为 Deployment Pod |
| 确认 master 污点与双节点调度行为 | ✅ | master 有 `control-plane:NoSchedule`，drain worker 后普通 Pod 可能 Pending，属正常调度 |
| cordon / drain / uncordon 学习与演练 | ✅ | 明确裸 Pod 默认拒绝 drain，不可盲 `--force` |
| 停 worker `kubelet` 模拟 NotReady | ✅ | worker `NotReady`；Conditions `Ready=Unknown`、`NodeStatusUnknown`、`Kubelet stopped posting node status.` |
| 节点失联自动污点观察 | ✅ | 自动加 `node.kubernetes.io/unreachable:NoSchedule/NoExecute` |
| 恢复 worker `kubelet` | ✅ | 节点回 `Ready=True`、`KubeletReady`；污点自动变 `<none>`；Lease 心跳恢复 |
| 理解停 kubelet 不等于容器立刻全停 | ✅ | Flannel/kube-proxy/demo-web 仍在 worker 列表，containerd 仍运行 |
| 云工单沙盘 3 张卡 | ✅ | 8080 不通 / 子用户未授权 / 拉 ACR 镜像失败 |
| Day5 笔记提交 GitHub | ⏳ | 脱敏后 `add → commit → push` |

---

## 二、模块 A：资源归属判断（为什么先查 deploy,rs,pod）

### 1. 命令拆解

```bash
kubectl get deploy,rs,pod -n middleware
# kubectl：K8s 客户端
# get：查询资源
# deploy,rs,pod：一次查 Deployment、ReplicaSet、Pod 三类，逗号分隔
# -n middleware：指定命名空间；不加默认 default
```

### 2. 你的实际输出

```text
NAME                READY   STATUS    RESTARTS        AGE
pod/rabbitmq-test   1/1     Running   6 (3d18h ago)   103d
pod/redis-test      1/1     Running   7 (3d18h ago)   109d
```

**结论**：只有 `pod/...` 行，没有 `deployment.apps/...` 和 `replicaset.apps/...` → 两个都是**裸 Pod**（`kubectl run` 创建，标签 `run=xxx`，无 `ownerReferences`）。

### 3. 三类资源层级与类比

| 资源 | 人话 | 类比 | 管什么 |
|---|---|---|---|
| Deployment | 发布/副本控制器 | 项目负责人 | 副本数、镜像版本、滚动更新 |
| ReplicaSet | 某一版本的副本清单 | 排班表 | 保证当前版本有 N 个 Pod |
| Pod | 真正运行的容器组 | 上班员工 | 实际应用 |

**文字流程图**：

```text
Deployment → ReplicaSet → Pod(1..N)
裸 Pod：没有父级控制器，删了不会自动重建
```

### 4. 裸 Pod vs Deployment Pod 对比

| 维度 | 裸 Pod（redis-test/rabbitmq-test） | Deployment Pod（demo-web） |
|---|---|---|
| owner | 无 | ReplicaSet → Deployment |
| 删了会重建吗 | 不会 | 会，按副本数自愈 |
| drain 默认行为 | **拒绝**，除非 `--force` | 允许驱逐并重建 |
| `--force` 后果 | 永久删除，业务丢失 | 一般安全重建 |
| 生产建议 | 避免长期裸 Pod | 标准做法 |

### 5. 怎么确认 owner

```bash
kubectl describe pod Pod名 -n middleware | grep -i "Controlled By"
# <none> = 裸 Pod；ReplicaSet/Deployment... = 有控制器

kubectl get pod Pod名 -n middleware -o yaml | grep -A5 ownerReferences
# 没有输出 = 裸 Pod
```

### 6. 速查表

```bash
kubectl get deploy,rs,pod -n middleware
kubectl describe pod Pod名 -n ns | grep -i "Controlled By"
kubectl get pod Pod名 -n ns -o yaml | grep -A5 ownerReferences
kubectl get pod Pod名 -n ns -o yaml > backup.yaml   # 删除裸 Pod 前备份
```

**掌握程度**：裸 Pod 与控制器 Pod 区别 `★必须脱口而出`；drain 拒绝裸 Pod 的原因 `★`；Deployment→RS→Pod 层级 `★`。

---

## 三、模块 B：节点维护 cordon / drain / uncordon

### 1. 类比：商场楼层装修

- **cordon**：挂“暂停接待新顾客”牌，新 Pod 不调度，已有 Pod 不动。
- **drain**：清场，把普通 Pod 请到其他楼层（驱逐重建）。
- **uncordon**：装修完摘牌恢复可调度。
- **DaemonSet**：每层楼必须有的消防栓/保安（Flannel、kube-proxy），不能赶。
- **emptyDir**：临时摊位，清场就拆，数据丢失。
- **taint**：节点“不接待普通客人”的条件（如 master 的 control-plane:NoSchedule）。

### 2. 操作流程（带注释）

```bash
kubectl cordon worker
# 禁止新调度；已有 Pod 继续运行

kubectl get nodes
# worker 显示 Ready,SchedulingDisabled

kubectl drain worker --ignore-daemonsets --dry-run=server
# 先演练：看会驱逐哪些 Pod、是否被裸 Pod/emptyDir 拒绝

kubectl drain worker --ignore-daemonsets
# 驱逐普通 Pod；--ignore-daemonsets 忽略 Flannel/kube-proxy 等
# 如果裸 Pod 被拒：先确认是否能删，生产不可盲 --force
# 如果 emptyDir 提示：确认无状态后再 --delete-emptydir-data

kubectl get pods -A -o wide
# 观察 Pod 重建位置

kubectl uncordon worker
# 恢复可调度

kubectl get nodes
# 确认 Ready 且无 SchedulingDisabled
```

### 3. 常见提示与处理

| 提示 | 原因 | 处理 |
|---|---|---|
| 拒绝 DaemonSet | 节点常驻 Pod | 加 `--ignore-daemonsets` |
| 拒绝裸 Pod | 没人负责重建 | 先备份/确认无状态；学习环境可记录后决定 `--force` 或先转 Deployment；生产不盲删 |
| emptyDir 数据丢失警告 | 临时卷 | 确认无状态后加 `--delete-emptydir-data` |

### 4. 双节点集群特别注意

kubeadm 默认 master 带 `node-role.kubernetes.io/control-plane:NoSchedule` 污点，所以 `drain worker` 后普通 Pod 可能 **Pending**（不会自动去 master），这是调度规则，不是集群故障。

**文字流程图**：

```text
cordon → 新 Pod 不来
→ drain --dry-run → drain
→ Pod 被驱赶到其他可调度节点；无可调度节点则 Pending
→ uncordon → 恢复调度
```

### 5. 速查表

```bash
kubectl cordon worker
kubectl drain worker --ignore-daemonsets --dry-run=server
kubectl drain worker --ignore-daemonsets
kubectl uncordon worker
kubectl get nodes
```

**掌握程度**：cordon/drain/uncordon `★`；`--ignore-daemonsets` `★`；裸 Pod/emptyDir 不盲 force `★`；master 污点导致 Pending `★`。

---

## 四、模块 C：模拟 Node NotReady 与恢复（今日核心实操）

### 1. 类比

- `kubelet` = 节点物业经理：上报状态、管理本节点 Pod。
- 停 kubelet = 物业经理失联；master 过宽限期后标 NotReady。
- containerd = 楼里水电/容器运行时，可能还在跑容器，所以 Pod 不一定立刻全停。

### 2. 操作流程（带注释）

#### worker 端模拟失联

```bash
systemctl stop kubelet
# 只停 kubelet，不要先停 containerd；模拟节点失联

systemctl status kubelet --no-pager
# 看 Active: inactive (dead) → 已停止
# 注意：Loaded 行 enabled 只代表开机自启，不代表当前在运行

systemctl is-active kubelet
# 更简洁：应输出 inactive

systemctl status containerd --no-pager
# 容器运行时仍可能 active；解释为何 Pod 不一定立刻消失
```

> worker 日志中的 `Unable to read config path .../manifests` 是正常现象：worker 没有静态 Pod 目录，不影响实验。

#### master 端观察

```bash
kubectl get nodes -w
# 等约 40–60 秒（宽限期）观察 worker 变 NotReady；Ctrl+C

kubectl get nodes
# 你的实际结果：worker NotReady

kubectl describe node worker
# 重点看 Conditions / Taints / Events / Lease
```

#### 你的实际关键输出解读

```text
Conditions:
  Ready                Unknown   Reason: NodeStatusUnknown
  Message: Kubelet stopped posting node status.
  MemoryPressure/DiskPressure/PIDPressure: Unknown
  NetworkUnavailable: False / FlannelIsUp

Taints:
  node.kubernetes.io/unreachable:NoExecute
  node.kubernetes.io/unreachable:NoSchedule

Events:
  Normal NodeNotReady ... Node worker status is now: NodeNotReady
```

| 字段 | 含义 |
|---|---|
| `Ready: Unknown` | master 收不到 kubelet 心跳，不知道节点死活；不是明确报告不健康（`False`） |
| `Reason: NodeStatusUnknown` | 节点状态未知 |
| `Message: Kubelet stopped posting node status.` | 直接说明 kubelet 停止上报 |
| `unreachable:NoSchedule` | 不往该节点调度新 Pod |
| `unreachable:NoExecute` | 触发驱逐/容忍超时处理（DaemonSet 通常有容忍） |
| `Lease.RenewTime` 停止更新 | 心跳租约停止续期 |
| `Non-terminated Pods` 仍有记录 | 停 kubelet ≠ 容器立即全停；containerd 可能还在跑 |

#### worker 端排障日志

```bash
journalctl -u kubelet -n 80 --no-pager
# 生产 NotReady 时在这里找根因：apiserver 连接、证书、CNI、磁盘/内存、端口
```

#### 恢复

```bash
# worker 终端
systemctl start kubelet
systemctl is-active kubelet
# 应输出 active

# master 终端
kubectl get nodes -w
# 等 worker 回 Ready；Ctrl+C

kubectl describe node worker | grep -A8 "Conditions:"
# 你的实际恢复结果：
# Ready=True, Reason=KubeletReady, Message=kubelet is posting ready status
# Memory/Disk/PIDPressure=False

kubectl describe node worker | grep -A2 "Taints"
# 你的实际结果：Taints: <none>
# unreachable 污点已自动移除

kubectl get node worker -o jsonpath='{.spec.taints}'
# 确认无残留污点

kubectl get pods -A -o wide
# 确认 demo-web 等 Pod 正常，节点分布合理
```

### 3. NotReady vs Ready 对比表

| 状态 | Ready | Reason/Message | Taints | 含义 |
|---|---|---|---|---|
| 停 kubelet 后 | `Unknown` | `NodeStatusUnknown` / `Kubelet stopped posting node status.` | 自动加 `unreachable:NoSchedule/NoExecute` | master 收不到心跳 |
| 恢复后 | `True` | `KubeletReady` / `kubelet is posting ready status` | `<none>` | 心跳恢复，可调度 |

### 4. 文字流程图

```text
systemctl stop kubelet
→ 停止上报心跳
→ master 宽限期后标 NotReady
→ Ready=Unknown + NodeStatusUnknown + unreachable 污点
→ 节点上容器可能仍在跑
→ systemctl start kubelet
→ 心跳恢复
→ Ready=True（KubeletReady）
→ unreachable 污点自动移除
```

### 5. Node NotReady 排障四步（★）

```text
1. 看状态：kubectl get nodes → NotReady
2. 看详情：kubectl describe node worker → Conditions / Taints / Events / Lease
3. 看节点服务：worker 上 systemctl status kubelet containerd → journalctl -u kubelet
4. 看网络/资源：节点到 master 6443、安全组/防火墙、证书、磁盘/内存
→ 修复：systemctl start kubelet → 等待 Ready → 确认污点移除
```

### 6. 对应阿里云 ECS 实例异常

| K8s 节点排障 | 阿里云 ECS 排障 |
|---|---|
| `get nodes` NotReady | 控制台/云监控看实例状态、实例事件 |
| `describe node` Conditions/Events | 云监控 CPU/内存/磁盘、系统事件 |
| `systemctl status kubelet` | SSH/远程连接 ECS 查服务 |
| `journalctl -u kubelet` | 系统日志 `/var/log/messages`、kubelet 日志 |
| 节点到 master 6443 不通 | 安全组入/出方向、VPC 路由、防火墙、SLB/入口 |
| 启动 kubelet | 重启服务/重启实例/修安全组 |

### 7. 时间与历史重启说明

- 你的输出时间出现 12/29 与 1/1 跳动：VM 挂起/时钟偏移，不是集群故障。
- Flannel/kube-proxy/etcd/apiserver 等 RESTARTS 10–14 次、最近 3d20h 前：对应之前虚拟机中断历史，不是本次停 kubelet 新增。

### 8. 速查表

```bash
systemctl stop kubelet                 # 模拟失联
systemctl is-active kubelet            # inactive = 已停
systemctl status containerd --no-pager # 运行时可能仍 active
systemctl start kubelet                # 恢复
kubectl get nodes -w
kubectl describe node worker | grep -A8 "Conditions:"
kubectl describe node worker | grep -A2 "Taints"
kubectl get node worker -o jsonpath='{.spec.taints}'
kubectl get pods -A -o wide
```

**掌握程度**：Node NotReady 四步 `★`；`Ready=Unknown` vs `False` `★`；自动污点及自动移除 `★`；停 kubelet 不等于容器全停 `★`；`is-active` vs `enabled` `★`。

---

## 五、模块 D：云支持工单沙盘（3 张卡）

**九步 SOP 模板**：

```text
现象 → 影响范围 → 身份权限 → 地域资源 → 网络链路
→ 日志监控 → 根因 → 方案/规避 → FAQ 沉淀
```

### 卡 1：ECS/节点 8080 外网不通

```text
现象：访问公网IP:8080 超时
范围：单实例/多实例、单地域
身份权限：子账号是否只读，能否看安全组
地域资源：ECS/安全组是否同地域；有无公网 IP/EIP/SLB
网络五关：
  ① 公网入口：ECS 有无公网 IP/EIP，或 SLB 后端/健康检查
  ② 安全组入方向：是否允许 TCP 8080，来源 CIDR 是否包含客户端 IP
  ③ 路由/网关：VPC 路由表、NAT/对等连接/VPN
  ④ 系统防火墙：firewalld/iptables
  ⑤ 进程监听：ss -lntp 是否监听 0.0.0.0:8080（不是 127.0.0.1）
日志监控：云监控/应用日志
根因示例：安全组未放行 8080 + 进程只监听 127.0.0.1
方案：最小放行来源 IP + 改监听地址；再测端口；临时规则用完删
FAQ：8080 不通五关检查表
```

### 卡 2：子用户看不到 VPC / 创建安全组未授权

```text
现象：VPC 列表空，或创建安全组提示未授权
身份权限：当前是否 trainee-ops；是否在 ops-readonly；只读策略是否含 VPC/RAM/ECS
地域：成都（西南1）还是杭州（华东1）切错
前置资源：安全组依赖 VPC/交换机；缺前置会卡前端校验
根因示例：只读允许 Describe*/List*，后端拒绝 ecs:CreateSecurityGroup（NoPermission）
方案：切对地域；确认资源是否真为空；写操作需最小授权或换账号
FAQ：能看不能建 vs 看不到列表 分别排查
```

### 卡 3：Pod 拉 ACR 镜像 ImagePullBackOff

| Events 关键词 | 问题层 | 先查什么 |
|---|---|---|
| `connection refused` | 网络/端口 | ACR 地址/端口可达、代理、安全组出方向 |
| `i/o timeout` / `no such host` | 网络/DNS | 节点 DNS、VPC 路由、跨地域、安全组出方向 |
| `401 Unauthorized` / `pull access denied` | 认证 | `imagePullSecrets` 是否配置/过期 |
| `403 Forbidden` | 授权/仓库策略 | 仓库/RAM 权限、tag、加速源策略（Day2 加速源 403 实例） |
| `manifest unknown` / `not found` | 镜像不存在 | 镜像名/tag 拼写 |

---

## 六、K8s ↔ 阿里云对应总表

| 云上概念/工单 | 本地 K8s 对应 | 排障关键词 |
|---|---|---|
| ECS 实例异常/宕机 | Node NotReady | `get/describe node`、`systemctl`、`journalctl` |
| 实例下线维护/迁移 | `cordon/drain/uncordon` | DaemonSet 忽略、裸 Pod/emptyDir 风险 |
| 安全组端口不通 | 节点防火墙/端口 | 6443/10250/NodePort、入方向来源 |
| VPC/交换机/路由 | 节点子网/CNI/节点到 apiserver 路由 | 跨网段、下一跳、地域 |
| RAM 只读/NoPermission | K8s RBAC 403 | 身份→策略→Action→范围→前置资源 |
| ACR 拉镜像失败 | `ImagePullBackOff` | 网络/凭证/仓库策略三方向 |

---

## 七、Day 5 全量速查表

```text
===== 资源归属 =====
kubectl get deploy,rs,pod -n middleware
只有 pod/ 行 → 裸 Pod，无控制器，删了不自愈，drain 默认拒绝

===== 节点维护 =====
kubectl cordon worker
kubectl drain worker --ignore-daemonsets --dry-run=server
kubectl drain worker --ignore-daemonsets
kubectl uncordon worker
裸Pod：不可盲 --force；emptyDir：确认无状态再 --delete-emptydir-data
双节点：master 有 control-plane 污点，drain 后普通 Pod 可能 Pending，正常

===== Node NotReady =====
worker: systemctl stop kubelet → is-active 看 inactive
master: get nodes → NotReady
describe node worker：
  Ready=Unknown / Reason=NodeStatusUnknown /
  Message=Kubelet stopped posting node status.
  Taints 自动加 unreachable:NoSchedule/NoExecute
worker: systemctl status containerd → 可能仍 active；容器不一定全停
worker: journalctl -u kubelet -n 80 --no-pager
恢复：systemctl start kubelet →
  Ready=True / KubeletReady / kubelet is posting ready status
  Taints 自动变 <none>

===== 云工单五关 =====
公网入口(EIP/SLB) → 安全组入方向(协议/端口/来源CIDR)
→ 路由/网关 → 系统防火墙 → 进程监听 0.0.0.0:8080

===== 拉镜像三方向 =====
网络/DNS/安全组 → connection refused / timeout / no such host
认证 → 401 / imagePullSecrets
授权/仓库策略 → 403 / manifest unknown
```

---

## 八、掌握程度与面试高频（Day 5）

| 知识点 | 掌握程度 | 面试高频 |
|---|---|---|
| 裸 Pod vs Deployment Pod 区别 | **必须脱口而出** | **高** |
| cordon / drain / uncordon 区别 | **必须脱口而出** | **高** |
| `--ignore-daemonsets`；裸 Pod/emptyDir 注意 | **必须脱口而出** | **高** |
| 双节点 master 污点导致 Pending 正常 | **必须脱口而出** | 中高 |
| Node NotReady 四步排查 | **必须脱口而出** | **高** |
| `Ready=Unknown` vs `False`；`NodeStatusUnknown` | **必须脱口而出** | **高** |
| `unreachable` 污点自动加/自动移除 | **必须脱口而出** | 高 |
| 停 kubelet ≠ 容器立刻全停 | **必须脱口而出** | 高 |
| `is-active` vs `enabled` 区分 | **必须会看** | 中高 |
| ECS 8080 五关排查 | **必须脱口而出** | **高** |
| 拉镜像 401/403/timeout 三方向 | **必须脱口而出** | **高** |
| 工单 SOP 九步 | 理解+能套用 | **高** |

### 面试高频问题

1. 节点维护怎么安全迁移 Pod？cordon 和 drain 区别？
2. drain 为什么要 `--ignore-daemonsets`？裸 Pod/emptyDir 怎么处理？
3. 双节点集群 drain worker 后，普通 Pod 为什么可能 Pending？
4. Node NotReady 怎么查？master 侧和 worker 侧各敲什么？
5. `Ready=Unknown` 和 `Ready=False` 有什么区别？`Kubelet stopped posting node status` 说明什么？
6. 节点失联后自动加了什么污点？恢复后怎么验证已移除？
7. 停 kubelet 后节点上的 Pod 一定全挂吗？为什么？
8. 云上 ECS 实例异常与 Node NotReady 排障怎么对应？
9. 客户报 8080 不通/看不到 VPC/拉镜像失败，怎么按 SOP 排查？

### 面试口径示例

> “节点维护我先 `cordon` 禁止新调度，再 `drain --ignore-daemonsets --dry-run=server` 看会驱逐谁；裸 Pod 默认被拒，生产不能盲 `--force`，要先备份或转 Deployment。节点 NotReady 时 `describe node` 会看到 `Ready=Unknown`、Reason `NodeStatusUnknown`、Message `Kubelet stopped posting node status`，同时 master 自动加 `unreachable:NoSchedule/NoExecute` 污点；我会去节点查 `systemctl status kubelet containerd` 和 `journalctl -u kubelet`。恢复 kubelet 后节点回到 `Ready=True（KubeletReady）`，污点自动移除。停 kubelet 时 containerd 还在，Pod 不一定立刻全停。云上 ECS 实例异常对应这套链路：查实例状态/云监控、系统日志、安全组和路由，再给最小修复和 FAQ。”

---

## 九、今日摸鱼练习与参考答案

1. 写出 `cordon → dry-run drain → drain → uncordon` 命令及作用。  
   → `kubectl cordon worker`；`kubectl drain worker --ignore-daemonsets --dry-run=server`；`kubectl drain worker --ignore-daemonsets`；`kubectl uncordon worker`。cordon 只禁新调度，drain 驱逐普通 Pod，uncordon 恢复。
2. `drain` 提示 DaemonSet、裸 Pod、emptyDir 分别怎么处理？  
   → DaemonSet 加 `--ignore-daemonsets`；裸 Pod 默认拒绝，先备份/确认是否无状态，生产不可盲 `--force`；emptyDir 确认无状态后 `--delete-emptydir-data`。
3. Node NotReady，master 侧 2 条、worker 侧 2 条命令。  
   → master：`kubectl get nodes`、`kubectl describe node worker`；worker：`systemctl status kubelet containerd`、`journalctl -u kubelet -n 80 --no-pager`。
4. 停 kubelet 后容器会立刻全停吗？为什么？  
   → 不一定；kubelet 负责管理/上报，containerd 仍在运行已有容器，只是节点状态不再更新、新调度停止。
5. `Ready=Unknown` 和 `Ready=False` 区别？  
   → Unknown 是 master 收不到心跳（失联）；False 是 kubelet 还在上报但明确报不健康。
6. 节点失联后自动加了什么污点？恢复后怎么验证移除？  
   → `node.kubernetes.io/unreachable:NoSchedule` 和 `:NoExecute`；恢复后 `kubectl describe node worker | grep -A2 Taints` 应为 `<none>`，`-o jsonpath='{.spec.taints}'` 无残留。
7. 客户 ECS 8080 不通，写 5 关。  
   → 公网入口（EIP/SLB 后端）→ 安全组入方向 8080+来源 → 路由/网关 → 系统防火墙 → 进程监听 `0.0.0.0:8080`。
8. Pod 拉 ACR 报 `401`、`403`、`connection refused` 分别先查什么？  
   → 401 查 `imagePullSecrets`/凭证过期；403 查仓库/RAM 权限、tag、加速源策略；connection refused 查网络可达/ACR 地址端口/代理/安全组出方向。
9. 九步工单 SOP 简写“子用户创建安全组未授权”。  
   → 现象/范围→确认身份 `trainee-ops` 和用户组 `ops-readonly`→只读策略允许 `Describe*`→缺 `ecs:CreateSecurityGroup` 后端 `NoPermission`→前置 VPC/交换机已满足→最小授权或换账号→FAQ 记录“能看不能建”。

---

## 十、收尾与 Day 6 预告

### 提交前检查

```bash
cd ~/k8s-learning-notes
git status
# 确认只添加了 day05.md，无敏感文件

grep -nE "185248|2049550|LTAI|AccessKey|BEGIN OPENSSH|password|token" day05.md
# 命中则脱敏或删除后再提交

git checkout -b docs/day05
git add day05.md
git commit -m "docs: add day05 notes"
git push -u origin docs/day05
# 网页开 PR → Merge → 本地 main pull
```

### Day 6 预告：Day29 RBAC 权限控制实战

1. ServiceAccount：Pod 的身份工牌。
2. Role / ClusterRole、RoleBinding / ClusterRoleBinding。
3. `kubectl auth can-i --as=system:serviceaccount:...` 验证权限。
4. 造一个 K8s `403 Forbidden`，和阿里云 RAM `NoPermission` 并轨对比。
5. 练习：最小权限只允许读 Pod / 全局只读 ConfigMap，以及 403 排查顺序。
