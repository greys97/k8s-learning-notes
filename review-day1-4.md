y 1 到 Day 4.5** 的核心内容压缩成一份**随时能拿出来背、通勤/上班间隙能刷的“记忆手册”**。  
格式固定：**先保命口诀 → 核心卡 → 对比表 → 排障流程 → 命令速查 → 面试口径 → 自测闪卡**。  
标注：`★必背`＝必须脱口而出；`▲理解`＝理解原理能讲；`○知道`＝知道存在即可。

---

# ������ Day 1–4.5 随身记忆手册（K8s/云原生 + 云技术支持方向）

**当前真实环境**：本地 master+worker 双节点（K8s v1.28.2，Flannel，`192.168.192.130/131`）；阿里云成都 VPC `lab-cd-vpc-day04`（`10.0.0.0/16`）、交换机 `lab-vsw-a`（`10.0.0.0/24`）；RAM 只读组 `ops-readonly` + 子用户 `trainee-ops`。  
**使用法**：每天早上 5 分钟念“10 句口诀”；中午 5 分钟看 1 张对比表；晚上 5 分钟合上笔记自测 3 题。

---

## 一、10 句保命口诀（★必须脱口而出）

1. **Git commit 存本地完整快照，push 才上传 GitHub；restore 纯本地恢复，不联网。**
2. **分支是提交指针，暂存区是 `.git/index`，`ls` 都看不到。**
3. **PR/Merge 是保护主干和门禁，pull 只是合并后同步本地。**
4. **`rm` 只删工作区，不删历史；`git restore .` 从暂存区/HEAD 补回全部被跟踪文件。**
5. **Pod 排障顺序：先 `get` 看状态 → `describe` 看 Events/Last State → `logs --previous` 看日志 → 最后才删/重启。**
6. **Pending 看调度，ImagePull 看拉镜像三方向，CrashLoop 看退出码+上次日志。**
7. **`get pods` 默认只看 default；巡检和找 Pod 用 `-A`。**
8. **云 `NoPermission` 与 K8s `403 Forbidden` 同类：认证过了，授权不够。**
9. **云权限四件套：错误码 + 鉴权操作(Action) + 鉴权主体 + 请求 ID。**
10. **ECS 端口不通从外到内五关：公网入口 → 安全组入方向 → 路由 → 系统防火墙 → 进程监听。**

---

## 二、核心卡 1：Git / GitHub / 凭证（Day 1–4）

### 1. 四区域（★）
| 区域 | 在哪 | 怎么看 | 人话 |
|---|---|---|---|
| 工作区 | 仓库目录 | `ls` | 桌上稿子 |
| 暂存区 | `.git/index` | `git status`（绿色） | 文件袋清单 |
| 本地仓库 | `.git/objects` + HEAD | `git log` | 本地档案柜 |
| 远程仓库 | GitHub `origin/main` | 网页 / `git remote -v` | 云端总档案室 |

**流程**：改文件 → `git add` → `git commit`（本地快照）→ `git push`（联网上传）。

### 2. 分支 / PR / pull（★）
- 分支＝指向提交的**指针**，不是文件夹；`checkout -b` 不动 main。
- PR＝合并申请；Merge 后才进远程 `main`。
- `git pull origin main`＝拉远程新提交并合并；远程没新提交会显示 `Already up to date`。
- 合并后本地要 `checkout main` + `pull`，否则本地还看不到新文件。

### 3. 删了怎么恢复？（★）
- `rm` 只改工作区；HEAD 和远程没变，所以 `pull` 不补文件。
- `git restore .`：默认用暂存区（干净时≈HEAD）覆盖工作区**当前目录全部被跟踪文件**，纯本地、不联网；删几个补几个。
- 未跟踪新文件 `rm` 后救不回。
- 若 `rm + add -u + commit + push`：GitHub 当前分支文件会消失，但历史还在，可用 `git checkout <旧commit> -- 文件` 或 `git revert` 找回。
- 强制对齐远程（危险）：`git fetch origin` + `git reset --hard origin/main`。

### 4. 凭证对比（★面试高频）
| 凭证 | 用途 | 给谁 | 能否进 Git |
|---|---|---|---|
| SSH 私钥 `id_ed25519` | 登录 Linux/GitHub | 仅本机 | **绝不能** |
| SSH 公钥 `.pub` | 登记 GitHub/服务器 | 可公开 | 可以 |
| 阿里云 AK/SK | 程序调云 API | 程序/CI | **绝不能** |
| STS Token | 临时云凭证 | 临时任务 | 不能明文 |
| K8s SA Token | Pod 访问 API | Pod | 不能明文 |
| kubeconfig | kubectl 管理集群 | 运维 | **绝不能** |
| ACR 登录凭证 | 拉/推镜像 | 节点/CI | 不能明文 |

**补充**：`ssh-keygen -C` 只是注释；`git config user.email` 是 commit 作者标识；SSH 认证＝本地私钥签名 + 远端公钥验签。

---

## 三、核心卡 2：K8s 排障 R1（Day 1–2）

### 1. 三状态对比（★必背）
| 状态 | 卡在哪 | 第一动作 | 核心看什么 | 典型原因 |
|---|---|---|---|---|
| `Pending` | 调度/建容器前 | `get -o wide` → `describe` | `FailedScheduling` | 资源不足、nodeSelector/affinity/taint、PVC 未绑定 |
| `ImagePullBackOff` | 调度成功，拉镜像失败 | `describe` 看 Events | pull 报错关键词 | 网络/DNS、认证/权限、tag 不存在 |
| `CrashLoopBackOff` | 容器启动过又退出 | `describe` Last State/Exit Code → `logs --previous` | 退出码+上次日志 | 命令/配置错、依赖失败、探针过激、OOM/被杀 |

### 2. 拉镜像三方向（★）
| Events 关键词 | 问题层 | 先查 |
|---|---|---|
| `connection refused` / `i/o timeout` / `no such host` | 网络/DNS/端口 | 节点 DNS、路由、安全组出方向、ACR 可达性/地域 |
| `401 Unauthorized` / `pull access denied` | 认证 | `imagePullSecrets`、凭证过期 |
| `403 Forbidden` / `manifest unknown` / `not found` | 授权/仓库策略/tag | 仓库/RAM 权限、tag 拼写、加速源策略（Day2 加速源对不存在 tag 返回 403） |

### 3. CrashLoop 退出码（▲）
| Exit Code | 含义 | 先查 |
|---|---|---|
| 1 | 应用/命令错误退出 | `logs --previous` |
| 126 | 命令不可执行 | 权限/shebang |
| 127 | 命令找不到 | command/args、镜像内二进制 |
| 137 | 128+9 SIGKILL | 先疑 OOMKilled、看内存 limit |
| 143 | SIGTERM | 被终止/驱逐/更新 |
| 255/Unknown | 环境/运行时中断 | 日志正常时考虑节点重启/运行时异常（对应你 redis/etcd） |

**Day2 实验记忆**：`crash-demo` 用 `sh -c "echo start-failed; exit 1"` → Exit 1 + `logs --previous` 输出 `start-failed`。

### 4. 其他必记点
- `get pods` 默认只查 `default`；查全部用 `-A`。
- Pod `Running` 但 `READY 0/1`＝容器没就绪。
- `QoS Class: BestEffort`＝未设 requests/limits，最易被驱逐。
- `etcd-master` 的 `Controlled By: Node/master`＝静态 Pod，由 kubelet 管理（★）。
- Event 默认约 1 小时过期；`describe` 里 Events `<none>` 用 `kubectl get events -A --sort-by=.lastTimestamp` 补看。
- YAML：禁用 Tab，2 空格缩进；先 `kubectl apply --dry-run=client -f` 校验。
- 故障实验后必须删 Pod，避免占资源/刷日志。

---

## 四、核心卡 3：阿里云 RAM 与权限（Day 3）

### 1. 身份/权限模型（★）
- 主账号：最高权限，只做账号/账单/安全管理；不建 AK；开 MFA。
- RAM 用户：长期员工身份；控制台访问/不建 AK。
- 用户组：部门；统一绑策略（`ops-readonly`）。
- Policy：门禁清单 JSON。
- RAM 角色/STS：临时身份/临时凭证。
- MFA：二次验证（强制是安全基线，不是故障）。

### 2. Policy 四要素（★）
`Effect`（Allow/Deny，Deny 优先）｜`Action`（`服务:动作`，如 `ram:CreateUser`）｜`Resource`（`*`/资源组/ARN）｜`Condition`（MFA/IP/标签）。

### 3. 只读 vs 写（★）
- 允许：`Describe*` / `List*` / `Get*` → 能看列表、能进创建页。
- 拒绝：`Create*` / `Run*` / `Delete*` / `Modify*` → 后端 `NoPermission`。

### 4. 你实操抓到的证据（★）
- 用户组绑了 4 个只读：`AliyunECSReadOnlyAccess`、`AliyunVPCReadOnlyAccess`、`AliyunRAMReadOnlyAccess`、`AliyunContainerRegistryReadOnlyAccess`（注意 ACR 不是 `AliyunACRReadOnlyAccess`）。
- 创建用户报错：`NoPermission`；鉴权操作 `ram:CreateUser`；鉴权主体 RAM 用户；权限判定不足；**请求 ID** 提工单用。
- 安全组“网络选不了”：缺前置 VPC/交换机 + 前端必填校验；有 VPC 后提交才被后端 RAM 拒。
- 403 排查顺序：身份 → 用户组/直接策略 → Action（带前缀）→ Resource/地域/前置资源 → Condition/边界 → 弹窗“诊断”。

---

## 五、核心卡 4：云网络、安全组与排障词（Day 4–4.5）

### 1. 人话地图（★）
| 词 | 人话 | 类比 | 对应 K8s |
|---|---|---|---|
| VPC | 私有网络 | 封闭小区 | 集群网络底座 |
| vSwitch | 子网，绑可用区 | 小区楼栋 | Node 子网 |
| 路由表 | 路牌 | 小区路牌 | 节点路由 |
| 安全组 | 实例级有状态防火墙 | 门口保安 | 节点防火墙/补充 NetworkPolicy |
| ECS | 云服务器 | 房子 | Node |
| EIP | 可移动公网 IP | 外线门牌 | 对外暴露入口 |
| SLB/CLB | 云负载均衡 | 大厦前台 | Service LoadBalancer（集群外） |
| ACR | 镜像仓库 | 快递柜 | 私有镜像源 |
| CIDR | 网段写法 | 门牌范围 | Pod/Service 网段 |

### 2. CIDR（★）
- `/24`≈256 个地址；`/16`≈65536；`/32`=单个 IP；`0.0.0.0/0`=所有 IP（高危全放行）。
- 安全组 SSH 应限 `你的公网IP/32`，禁止 `0.0.0.0/0:22`。

### 3. 系统路由（★）
- `10.0.0.0/24` 下一跳 `-`＝本地直连（VPC 内部直达，不是没路由）。
- `100.64.0.0/10`＝阿里云系统保留段，不动。
- 自定义路由空＝单 VPC 无 NAT/对等连接/VPN，正常。
- 跨 VPC 默认隔离，需对等连接/云企业网/VPN + 路由。

### 4. 安全组（★）
- 有状态：允许入方向连接后，回包自动放行，不用额外开出方向。
- 入方向看：协议、端口、来源 CIDR、优先级。
- 生产红线：禁止全端口 `0.0.0.0/0`；SSH 限源 IP。

### 5. ECS 8080 不通五关（★）
公网入口（EIP/SLB）→ 安全组入方向（8080+来源）→ 路由/网关 → 系统防火墙 → 进程监听 `0.0.0.0:8080`（`ss -lntp`）。

### 6. 报错分词（★）
- `connection refused`：网络到了，端口没人听/被拒。
- `i/o timeout`：包没回音；查 DNS/路由/安全组/跨地域。
- `no such host`：DNS 解析失败。
- `401`：认证错/缺/过期。
- `403`/`NoPermission`/`Forbidden`：认证过，授权不足。

---

## 六、最易混对比表（面试直接背）

### 1. RAM vs K8s RBAC
| 维度 | 阿里云 RAM | K8s RBAC |
|---|---|---|
| 身份 | 主账号/RAM用户/角色/STS | User/ServiceAccount |
| 权限清单 | Policy JSON | Role/ClusterRole |
| 绑定 | 用户/组/角色绑 Policy | RoleBinding/ClusterRoleBinding |
| 动作 | `ecs:DescribeInstances` / `ram:CreateUser` | `get/list/create/delete` + resource |
| 范围 | 账号级/资源组/ARN | Namespace/Cluster |
| 拒绝 | `NoPermission` | `403 Forbidden` |
| 诊断 | 报错弹窗诊断/权限诊断 | `kubectl auth can-i` |

### 2. 安全组 vs K8s NetworkPolicy
| 维度 | 安全组 | NetworkPolicy |
|---|---|---|
| 对象 | ECS/网卡实例级 | Pod 级（需 CNI 支持） |
| 状态 | 有状态 | 看 CNI，通常需双向考虑 |
| 方向 | 入/出方向 | ingress/egress |
| 排障 | 端口不通先看入方向 | Service 不通看 policy+selector/endpoints |

### 3. Git 几个命令别混
| 命令 | 作用 | 联网 |
|---|---|---|
| `git add` | 工作区→暂存区 | 否 |
| `git commit` | 暂存区→本地仓库完整快照 | 否 |
| `git push` | 本地→GitHub | 是 |
| `git pull` | GitHub新提交→本地合并 | 是 |
| `git restore .` | 暂存区/HEAD→工作区（当前目录全部被跟踪文件） | 否 |
| `git reset --hard origin/main` | 强制本地三棵树对齐远程（危险） | 需先 fetch |

---

## 七、排障流程文字版（答题模板）

### 1. Pod 异常模板
```text
get pods -A -o wide 看状态/节点
→ describe pod 看 Events/Last State/Exit Code/QoS
→ logs（--previous）看应用
→ Events 过期 get events --sort-by=.lastTimestamp
→ 分 Pending / ImagePull / CrashLoop 定位
→ 修复后清理
```

### 2. 云工单 SOP 九步
```text
现象 → 影响范围 → 身份权限 → 地域资源 → 网络链路
→ 日志监控 → 根因 → 方案/规避 → FAQ 沉淀
```

### 3. 云上端口不通模板
```text
身份/地域 → 公网入口(EIP/SLB) → 安全组入方向 → 路由/网关
→ 系统防火墙 → 进程监听 → 最小修复+验证
```

---

## 八、命令速查卡（带注释，可打印）

```bash
# ===== Git =====
git status                          # 看当前分支/工作区变化
git checkout -b docs/day05          # 建分支并切换
git add 文件 && git commit -m "docs: xxx"   # 本地快照
git push -u origin docs/day05       # 推新分支
git checkout main && git pull origin main   # 合并后同步
git restore .                       # 纯本地恢复工作区全部被跟踪文件
git restore --staged .              # 撤销暂存
git add -u && git commit -m "chore: rm" && git push origin main  # 把删除同步远程

# ===== K8s 排障 =====
kubectl get nodes -o wide
kubectl get pods -A -o wide         # -A 所有命名空间
kubectl get pods -n middleware      # 指定命名空间
kubectl describe pod Pod名 -n ns    # Events / Last State / Exit Code
kubectl logs Pod名 -n ns --previous # CrashLoop 看上次崩溃日志
kubectl get events -A --sort-by=.lastTimestamp | tail -30
kubectl apply -f xxx.yaml --dry-run=client   # 校验 YAML
kubectl delete pod Pod名 -n ns      # 实验清理

# ===== 本地节点故障（Day5 预告） =====
kubectl cordon worker
kubectl drain worker --ignore-daemonsets
kubectl uncordon worker
systemctl stop kubelet              # worker 上模拟 NotReady（先别动）
```

---

## 九、面试高频口径（背这 5 段）

1. **Git**：commit 是本地完整快照，push 才联网上传；`git restore .` 默认从暂存区/HEAD 恢复当前目录全部被跟踪文件，纯本地，删几个补几个；误删不能靠 pull。
2. **Pod 排障**：先 get 状态，再 describe 看 Events/Last State/Exit Code，CrashLoop 用 `logs --previous`；Pending 看调度，ImagePull 分网络/401/403/tag，Exit1 看应用，137 看 OOM，255/Unknown 日志正常看节点/运行时。
3. **权限**：云 `NoPermission` 和 K8s 403 同类；看错误码、鉴权操作（如 `ram:CreateUser`）、主体、请求 ID；按身份→策略 Action→Resource/地域→前置资源排查。
4. **云网络**：安全组有状态，端口不通按公网入口→安全组入方向→路由→防火墙→进程监听；`0.0.0.0/0:22` 高危应限 `/32`。
5. **诚实边界**：没在生产买大量 ECS/EIP/SLB；用本地双节点 K8s + 免费 VPC/交换机/安全组 + 只读 RAM 验证过权限与网络底座，清楚对应关系和工单 SOP。

---

## 十、自测闪卡（遮住答案，能答 80% 再开 Day 5）

1. 分支和暂存区存在哪？为什么 `ls` 看不到？
2. `commit` 和 `push` 区别？`restore .` 联网吗？
3. `rm day04.md` 后 `pull` 为什么没恢复？怎么恢复？
4. `get pods` 为什么可能显示空？怎么查全？
5. Pending / ImagePullBackOff / CrashLoopBackOff 各自第一步看什么？
6. `connection refused`、`401`、`403`、`manifest unknown` 分别先查什么？
7. Exit 1、127、137、255 分别可能是什么？
8. Pod Running 但 READY 0/1 是什么意思？BestEffort 风险？
9. `etcd-master` Controlled By Node/master 说明什么？
10. `NoPermission` 报错四件套是什么？
11. 主账号/RAM用户/用户组/Policy/STS 分别什么角色？
12. Policy 四要素？只读策略允许哪些动词？
13. `AliyunContainerRegistryReadOnlyAccess` 为什么不是 `AliyunACRReadOnlyAccess`？
14. 安全组创建页“网络选不了”和“提交未授权”分别是哪一层问题？
15. VPC、交换机、路由表、安全组、ECS、EIP、SLB、ACR 各一句人话。
16. CIDR `/24 /16 /32 /0` 含义？
17. 系统路由下一跳 `-` 是什么？`100.64.0.0/10` 是什么？
18. 安全组有状态是什么意思？
19. ECS 8080 外网不通从外到内 5 关？
20. 工单 SOP 九步？

---

## 十一、记忆节奏建议（在职 10 分钟/天）

| 时间 | 做什么 | 目标 |
|---|---|---|
| 早通勤/上班前 3min | 念 10 句口诀 | 条件反射 |
| 午休 5min | 看 1 张对比表（RAM vs RBAC / 安全组 vs NP / 三种 Pod 状态） | 面试对比题 |
| 下班/睡前 5min | 自测 3 张闪卡，答不出翻回对应卡 | 查漏 |
| 周末 30min | 把口诀+流程默写到纸上，再对答案 | 真正脱口而出 |

---

这份手册可直接复制保存为 `review-day1-4.md`（提交 GitHub 前记得脱敏账号/资源 ID）。  
你先用上面 20 张闪卡自测，把**答不上来的题号**发我；我针对薄弱点出 1 页“补漏卡”，确认没问题后再进入 Day 5 节点实操（`cordon/drain/NotReady`）。
