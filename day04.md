y 4 完整学习笔记（2026-12-26 周六 · 含 Git 恢复机制补充）

**主题**：阿里云 VPC / 交换机 / 路由表 / 安全组 + ECS/ACR 网络排障认知 + Git 本地恢复/快照机制补充  
**环境**：阿里云西南1（成都）；只读子用户 `trainee-ops`（RAM 用户，虚拟 MFA）；免费资源 `lab-cd-vpc-day04`（`10.0.0.0/16`）+ `lab-vsw-a`（`10.0.0.0/24`）；未创建任何收费资源（无 ECS/NAT/EIP/SLB/ACK）。  
**目标岗位口径**：云技术支持 / 云原生运维（12–15k，成都）  
**学习节奏**：2026-12-19 起；工作日 2–2.5h，周末 3–4h，节假日 4–6h；春节 2/6–2/21 低强度；主面试窗口 2027/3/16–4/30。  
**安全提醒**：笔记/截图含 VPC ID、交换机 ID、路由表 ID、账号信息，提交 GitHub 或公开分享前必须打码脱敏。

---

## 一、今日完成与验收清单

| 项 | 状态 | 说明 |
|---|---|---|
| 主账号创建免费 VPC + 交换机（成都） | ✅ | `lab-cd-vpc-day04` `10.0.0.0/16`；`lab-vsw-a` `10.0.0.0/24` |
| 查看系统路由表 | ✅ | `10.0.0.0/24`、`100.64.0.0/10`，下一跳均为 `-` |
| 确认自定义路由为空 | ✅ | 单 VPC 无 NAT/对等连接/VPN 时正常 |
| 只读子用户查看 VPC/交换机/路由表 | ✅ | 可查看列表与详情 |
| 只读子用户尝试创建安全组 | ✅ 被拒 | 提示“当前操作未被授权”，规则连带失败 |
| 复盘 Day 3 “安全组网络选不了” | ✅ | 缺前置 VPC/交换机 + 前端必填校验；有 VPC 后提交才触发后端 RAM 鉴权 |
| 明确今日理论用途与未做 ECS 实例原因 | ✅ | 费用红线；用免费网络底座 + 本地 K8s 节点故障替代 |
| Git 误删文件实验与机制澄清 | ✅ | `rm` 只删工作区；`pull` 不补文件；`restore .` 纯本地恢复 |
| 收费资源 | ✅ 未创建 | 没点 ECS/NAT/EIP/SLB/ACK 下单 |
| 整理 `day04.md` 并提交 GitHub | ⏳ 待做 | 先脱敏账号/资源 ID |

---

## 二、先解决困惑：今天这些理论有什么用？为什么没做“实例失败”？

### 1. “实例失败”有三类，今天没有做云 ECS 实例故障

| 类型 | 具体指什么 | 今天做了吗 | 原因 |
|---|---|---|---|
| 云 ECS 实例失败 | ECS 连不上、宕机、端口不通、安全组/路由问题、磁盘满、OOM | ❌ 没做 | 创建 ECS 会产生费用；遵守“不花钱”红线 |
| K8s 节点/Pod 失败 | Node NotReady、Pod Pending/ImagePullBackOff/CrashLoopBackOff | Pod 已在 Day1–2 做；节点失败未系统做 | Day 5 补本地双节点集群实操 |
| 云支持工单里的“实例失败” | 客户报“服务器连不上/拉不了镜像/没权限/看不到资源” | ❌ 仅理论沙盘 | Day 5 用工单场景演练落地 |

### 2. 今日理论 = 把 K8s 故障翻译成云支持工单语言

| 今日云概念 | 对应 K8s | 工单里怎么出现 |
|---|---|---|
| VPC | 集群私有网络底座 | 跨 VPC/跨网段不通、看不到资源 |
| 交换机 vSwitch | Node 所在子网/可用区 | 节点 IP/子网/可用区规划 |
| 路由表 | 内核路由/集群路由 | 下一跳缺失、跨网段不通 |
| 安全组 | 节点防火墙 / NetworkPolicy 补充 | 端口被拦、SSH/NodePort/服务端口不通 |
| RAM 只读/NoPermission | K8s RBAC 403 | 控制台/API 看不了或创建被拒 |
| ACR 权限/凭证 | `imagePullSecrets`、仓库权限 | `ImagePullBackOff` 的 `401/403/connection refused` |

**一句话**：今天不是学“点控制台”，是学**客户报障时如何判断问题出在身份权限、地域、网络底座（VPC/子网/路由）还是安全组/实例防火墙**。

---

## 三、模块 A：云网络四件套（生活类比 + 对比）

### 1. 类比：云上网络 = 封闭小区

- **VPC**：你专属的封闭小区，有围墙和私网地址段（`10.0.0.0/16`）；不同 VPC 默认隔离。
- **交换机 vSwitch**：小区里按楼栋/片区划的子网，绑定某个可用区（`10.0.0.0/24`）。
- **路由表**：小区路牌，决定流量是本地直达、去 NAT 网关、去对等连接/VPN 还是去公网入口。
- **安全组**：每台实例门口的保安门禁白名单，入方向/出方向分别控制，**有状态**。
- **ECS**：小区里的房子（服务器）。
- **ACR**：镜像仓库，房子拉镜像包裹要去仓库。

### 2. 四件套对比表与 K8s 映射

| 云组件 | 作用 | 作用范围 | 对应 K8s 概念 | 掌握程度 |
|---|---|---|---|---|
| VPC | 私有网络隔离与地址空间 | 地域级 | 集群网络底座 | 理解原理+能讲 |
| 交换机 vSwitch | VPC 内子网，绑定可用区 | 可用区级 | Node 所在子网 | **必须脱口而出** |
| 路由表 | 决定流量下一跳 | 关联交换机/网关 | 内核路由表 / 集群路由 | **必须脱口而出** |
| 安全组 | 实例级有状态虚拟防火墙 | ECS/ENI 实例级 | 节点防火墙 / 补充 NetworkPolicy | **必须脱口而出** |
| ECS | 云服务器 | 实例 | K8s Node | 理解原理 |
| ACR | 镜像仓库 | 服务（有地域） | 私有镜像源 | **必须脱口而出** |

### 3. 安全组 vs K8s NetworkPolicy

| 维度 | 阿里云安全组 | K8s NetworkPolicy |
|---|---|---|
| 作用对象 | ECS/网卡实例级 | Pod 级（需 CNI 支持） |
| 状态性 | **有状态**：允许入方向后回包自动放行，不用额外开出方向 | 看 CNI 实现，通常需双向考虑 |
| 规则方向 | 入方向 / 出方向 | ingress / egress |
| 匹配 | IP/CIDR、端口、协议、安全组引用 | podSelector/namespaceSelector/ipBlock + 端口 |
| 常见排障 | 端口不通先查入方向规则 | Service 不通看 policy + selector/endpoints |

> 面试高频：**安全组是有状态的**；外部主动访问实例必须开入方向；实例主动发出的连接，回包通常自动允许。

### 4. 文字流程图：外部访问 ECS 的路径

```text
客户端 → 公网 IP / SLB / EIP
→ VPC 边界
→ 交换机所在可用区
→ 安全组入方向检查（协议/端口/来源 CIDR/优先级）
→ 路由表确认目标在 VPC/交换机
→ ECS 网卡 → 操作系统监听端口
→ 返回流量（安全组有状态自动放行）
```

**反向排障流程**：

```text
端口不通
→ 1) 实例状态/公网入口/SLB 后端是否正常
→ 2) 安全组入方向是否放行 协议+端口+来源 CIDR
→ 3) 路由表/网关/EIP/SLB 后端是否正常
→ 4) 系统防火墙 firewalld/iptables
→ 5) 服务进程是否监听 0.0.0.0:端口
→ 6) 地域/VPC/交换机/可用区是否匹配
```

---

## 四、模块 B：阿里云免费实操记录（成都）

### 1. 已创建资源（脱敏后记录）

| 资源 | 名称/网段 | 状态 | 说明 |
|---|---|---|---|
| VPC | `lab-cd-vpc-day04`，`10.0.0.0/16` | ✅ 可用 | 西南1（成都） |
| 交换机 | `lab-vsw-a`，`10.0.0.0/24` | ✅ 可用 | 可用 IPv4 252 个 |
| 路由表 | 系统路由表，类型：系统，绑定对象类型：交换机 | ✅ 可用 | 自动生成 |
| 自定义路由 | 空 | ✅ 正常 | 单 VPC 无 NAT/对等连接/VPN |
| 收费资源 | ECS/NAT/EIP/SLB/ACK 均未创建 | ✅ 安全 | 不产生费用 |

### 2. 系统路由表与“下一跳为空”纠正

查看路由表时容易误以为“没有本地路由”，实际：

| 目标网段 | 下一跳 | 类型/来源 | 含义 |
|---|---|---|---|
| `10.0.0.0/24` | `-`（空） | 系统路由条目 / 来自系统创建；描述 `Created with VSwitch(...) by system` | 交换机本地直连网段；流量在 VPC/交换机内部直达，不需要网关，所以下一跳为空 |
| `100.64.0.0/10` | `-` | 系统路由条目 / 来自系统创建 | 阿里云系统保留/内部服务地址段，系统自动创建，不要动 |

**纠正表述**：阿里云控制台系统路由条目**不会写“本地”两个字**；它用 **“下一跳：`-`（空）+ 描述：Created with VSwitch…by system”** 表示本地直连。  
**类比 Linux 路由**：

```text
10.0.0.0/24 dev eth0 proto kernel scope link
# 没有 via → 本地直连，等价于阿里云“下一跳 -”

0.0.0.0/0 via 192.168.1.1 dev eth0
# 有 via 网关 → 等价于下一跳为 NAT/对等连接/VPN/实例
```

**三种路由条目对比**：

| 类型 | 来源 | 下一跳表现 | 你的实验 |
|---|---|---|---|
| 系统路由条目（本地） | 创建 VPC/交换机自动生成 | `-`（空）或本地直连含义 | 有 `10.0.0.0/24`、`100.64.0.0/10` |
| 自定义路由条目 | 用户手动加 | 显示 NAT/对等连接/VPN/ECS 实例 | 空（单 VPC 正常） |
| 动态路由条目 | BGP/路由传播 | 由专线/VPN/云企业网学习 | 空，正常 |

**文字流程图**：

```text
VPC 10.0.0.0/16
└─ 交换机 lab-vsw-a 10.0.0.0/24
   └─ 绑定系统路由表
      ├─ 10.0.0.0/24   下一跳 -（本地直连）
      └─ 100.64.0.0/10 下一跳 -（系统保留）
```

### 3. 安全组创建被拒（Day 3 + Day 4 闭环）

| 阶段 | 现象 | 结论 |
|---|---|---|
| Day 3 无 VPC/交换机时进入创建安全组 | 网络下拉只有“专有网络”，交换机为 0，选不了；确定按钮灰 | **前置资源缺失 + 前端必填校验**，请求未到后端；不是 RAM 拒绝 |
| Day 4 已有 VPC/交换机，用 `trainee-ops` 提交 | 页面提示“安全组创建失败：当前操作未被授权”，添加规则连带失败 | **后端鉴权拒绝**：只读策略缺少 `ecs:CreateSecurityGroup` 等写 Action |

**文字流程图**：

```text
只读子用户进入安全组创建页（Describe* 查询允许）
→ 选择已有 VPC/交换机（前置资源满足）
→ 点创建
→ 后端校验 ecs:CreateSecurityGroup
→ 只读策略无该 Action → 返回未授权
→ 安全组创建失败 + 规则添加失败
```

### 4. 安全组规则示例（带注释）

```json
{
  "Direction": "ingress",            // 入方向：外部访问实例
  "Policy": "Accept",                // 允许
  "Priority": 1,                     // 优先级数字越小越优先
  "IpProtocol": "tcp",               // 协议 TCP
  "PortRange": "22/22",              // 只放行 SSH 22 端口
  "SourceCidrIp": "你的公网IP/32",   // 只允许自己的 IP；不要 0.0.0.0/0
  "Description": "allow ssh from my ip"
}
```

```json
{
  "Direction": "egress",             // 出方向：实例访问外部
  "Policy": "Accept",
  "IpProtocol": "all",
  "PortRange": "-1/-1",              // 全部端口
  "DestCidrIp": "0.0.0.0/0",         // 默认出方向通常全放；生产可按需收紧
  "Description": "default egress"
}
```

**最小权限原则**：能只给 22 就不开 0-65535；来源能 `/32` 就不写 `0.0.0.0/0`；测试完删除临时规则；**SSH 不要对公网全开放**。

---

## 五、模块 C：ECS/ACR 网络排障与云支持工单 SOP

### 1. ECS 端口不通排查表（云支持工单高频）

| 顺序 | 检查层 | 看什么 | 常见根因 |
|---|---|---|---|
| 1 | 入口 | 公网 IP/EIP/SLB 后端/健康检查 | 没公网入口、SLB 后端端口错 |
| 2 | 安全组入方向 | 协议、端口、来源 CIDR、优先级 | 未放行端口、来源不含客户端 IP |
| 3 | 路由/网关 | 路由表、NAT、对等连接/VPN | 跨网段无路由/下一跳错 |
| 4 | 系统防火墙 | firewalld/iptables | 系统层拦截 |
| 5 | 进程监听 | `ss -lntp` / 应用日志 | 只监听 127.0.0.1、进程未起 |
| 6 | 地域/子网 | 地域、VPC、交换机、可用区 | 资源不在同地域/网段 |
| 7 | 权限/地域视角 | 子账号看不到资源 | RAM 策略/地域切错 |

### 2. K8s 拉 ACR 镜像失败三方向（衔接 Day 2）

**文字流程图**：

```text
Pod 调度到 Node(ECS/虚拟机)
→ kubelet/containerd 读取 image 和 imagePullSecrets
→ 解析 ACR 域名(DNS)
→ 经 VPC 路由/安全组出方向到 ACR
→ ACR 认证（凭证/令牌/RAM）
→ 仓库检查镜像名/tag/权限
→ 下载镜像
→ 失败则 Pod ImagePullBackOff / ErrImagePull
```

| 方向 | 典型报错 | 先查什么 |
|---|---|---|
| 网络/DNS/路由/安全组 | `connection refused`、`i/o timeout`、`no such host` | 节点 DNS、VPC 路由、安全组出方向、ACR 地域/内网地址、代理 |
| 认证/凭证 | `401 Unauthorized`、`unauthorized`、`pull access denied` | `imagePullSecrets` 是否正确、凭证是否过期、RAM/ACR 权限 |
| 仓库策略/镜像名 | `403 Forbidden`、`manifest unknown`、`not found` | 仓库公开/私有、tag 拼写、加速源策略、账号权限 |

### 3. 云支持工单排障 SOP 九步

```text
1. 现象：谁、什么资源、什么报错、何时开始
2. 影响范围：单实例/单地域/全账号/仅某子用户
3. 身份与权限：主账号/RAM 用户、策略、是否 403/NoPermission
4. 地域与资源：地域、VPC、交换机、安全组、实例状态
5. 网络链路：DNS → 路由 → 安全组入/出 → 端口监听
6. 日志与监控：云监控、应用日志、事件
7. 根因：明确是哪一层拒绝/缺失
8. 方案/规避：最小修复、验证方式、回滚
9. 沉淀：FAQ/文档更新
```

### 4. 案例演练

#### 案例 A：ECS 端口不通

```text
现象：访问 ECS 8080 超时
→ 身份/地域确认
→ 安全组入方向是否允许 TCP 8080，来源是否包含客户端 IP
→ 是否有公网 IP/EIP/SLB；SLB 后端端口/健康检查
→ 系统层 ss -lntp 是否监听 0.0.0.0:8080；firewalld 是否拦截
→ 根因：安全组未放行/监听地址错
→ 修复：最小放行来源 IP + 改 0.0.0.0 监听；验证
```

#### 案例 B：子用户看不到 VPC

```text
先看当前身份 → 是否 trainee-ops
→ 是否加入 ops-readonly
→ 用户组是否有 AliyunVPCReadOnlyAccess
→ 地域是否切对（成都）
→ 资源是否在其他账号/地域
→ 权限诊断/报错四件套
```

#### 案例 C：K8s 节点拉 ACR 镜像失败

```text
describe pod 看 Events
→ connection refused/timeout：先查节点 DNS、ACR 可达性、VPC 路由、安全组出方向
→ 401/403：查 imagePullSecrets、凭证过期、RAM/仓库权限
→ manifest unknown：查镜像名/tag
→ 同地域/内网地址可减少公网依赖
```

---

## 六、模块 D：Git 核心机制补充（本次误删与恢复实验）

### 1. 生活类比：本地档案柜 vs 云端总档案室

- **工作区**：你桌面上的稿子，`ls` 能看到。
- **暂存区 `.git/index`**：文件袋，`git add` 挑“这次要提交哪些改动”。
- **本地仓库 `HEAD`**：你办公室里的档案柜，`git commit` 把快照封存进去，**纯本地、不联网**。
- **远程仓库 `origin/main`**：GitHub 云端总档案室，只有 `git push` 才上传，`git pull/fetch` 才下载。
- **commit 是完整快照，不是增量补丁**：最新 commit 里包含当时所有被跟踪文件（README、day01~04），不是只有“上次改过的 day04”。

### 2. 为什么 `rm -f day0*` 后 `git pull` 不恢复？

| 区域 | `rm` 后状态 | 与远程 `origin/main` 对比 |
|---|---|---|
| 工作区 | day01~04 被删，只剩 README | ❌ 不一样（本地少文件） |
| 暂存区 index | 删除未 `git add`，仍保留旧登记 | 基本未变 |
| 本地仓库 `HEAD` | 仍指向上次 commit，里面有 day01~04 | ✅ 和远程提交指针一致 |
| 远程 `origin/main` | GitHub 上还有 day01~04 | 基准 |

**文字流程图**：

```text
rm day0*
→ 只改工作区，status 显示 D（deleted，未暂存）
→ 本地 HEAD 没变，远程 origin/main 没变
→ git pull：比较 HEAD 与 origin/main → 没有新提交 → Already up to date
→ 不会自动拿远程/历史文件覆盖工作区
```

**结论**：`git pull` 是“拉远程新提交并合并”，不是网盘同步；本地误删已跟踪文件要用 `git restore`，不是 `pull`。

### 3. `git restore .` 的恢复逻辑（重点澄清）

| 问题 | 准确答案 |
|---|---|
| 恢复源是谁？ | 默认是**暂存区 index**；暂存区干净时等于本地最新 commit `HEAD` |
| 跟 GitHub 有关吗？ | ❌ 无关，不联网、不访问远程 |
| `.` 范围是什么？ | **当前目录下所有被跟踪文件**，不是“上次变更的文件” |
| 为什么删 4 个恢复 4 个？ | 因为 `.` 覆盖全部被跟踪文件；删哪个补哪个，删 4 个补 4 个 |
| 只删 day04 会怎样？ | `git restore .` 只补回 day04，day01~03 本来就在不动 |
| 本地 HEAD 和 GitHub 不一致时？ | restore 恢复的是本地 HEAD，不会拿到 GitHub 新内容 |
| untracked 文件删了能恢复吗？ | ❌ 不能，Git 里没有快照 |

**文字流程图**：

```text
GitHub origin/main
      ↑ git push / git pull（需要联网）
本地仓库 HEAD（本地最新 commit，完整快照）
      ↓ git restore 默认从暂存区 index（通常=HEAD）
暂存区 index
      ↓ git restore .
工作区（当前目录所有被跟踪文件恢复到源版本）
```

### 4. 如果你把删除 `commit + push`，GitHub 会删吗？

**会。** 但要先登记删除，再提交、再推：

```text
rm day0*（只改工作区）
→ git add -u（把已跟踪文件的删除/修改登记进暂存区）
→ git commit -m "chore: remove day notes"（本地生成删除提交）
→ git push origin main（推送到 GitHub）
→ GitHub 当前 main 最新版本里文件消失
```

历史提交仍在，能找回：

```bash
git log --oneline
# 找删除前的 commit hash

git checkout <旧commit> -- day01.md
# 从旧提交恢复单个文件到工作区

git revert <删除提交hash>
# 生成反向提交，撤销删除，再 push
```

### 5. 本地命令 vs 联网命令对比（必背）

| 命令 | 操作对象 | 是否联网 | 说明 |
|---|---|---|---|
| `git add` | 工作区 → 暂存区 | ❌ | 纯本地 |
| `git commit` | 暂存区 → 本地仓库 | ❌ | **不上传 GitHub** |
| `git push` | 本地仓库 → GitHub | ✅ | 这一步才上传 |
| `git fetch` / `git pull` | GitHub → 本地引用/合并 | ✅ | 需要网络 |
| `git restore .` | 暂存区/HEAD → 工作区 | ❌ | 纯本地，断网也能恢复 |
| `git restore --source=origin/main .` | 远程跟踪分支 → 工作区 | 依赖已有 `origin/main` 引用（通常先 fetch） | 显式用远程引用 |
| `git reset --hard origin/main` | 强制三棵树对齐远程 | 需先 fetch；危险，会丢未提交改动 | 慎用 |

### 6. 带注释命令

```bash
cd ~/k8s-learning-notes
# 进入仓库目录

rm -f day01.md day02.md day03.md day04.md
# 只删除工作区文件；不影响本地 HEAD/暂存区/远程

git status
# 看到 D day01.md...（红色 D，未暂存）

git restore .
# 用暂存区（通常=HEAD）覆盖工作区所有被跟踪文件
# 纯本地操作，不联网；删 4 个就补 4 个

git restore day04.md
# 只恢复指定文件

git restore --staged .
# 只把暂存区恢复到 HEAD，不改工作区（撤销 git add）

git restore --source=HEAD~1 day04.md
# 用本地更早一次提交恢复指定文件（仍是本地操作）

git show --stat HEAD
# 看最近一次 commit 改了哪些文件（差异视角）

git diff --name-only HEAD~1 HEAD
# 列出最近一次提交变更的文件名

git add -u
# 把已跟踪文件的删除/修改登记进暂存区

git commit -m "chore: remove notes"
# 生成删除提交；纯本地

git push origin main
# 推送后 GitHub 当前 main 最新版文件被删

git fetch origin
git reset --hard origin/main
# 强制本地 HEAD/暂存区/工作区与远程 main 一致
# 会丢未提交改动，慎用；这才叫“和 GitHub 统一”
```

### 7. Git 速查表（Day 4 补充）

```text
===== 概念 =====
commit = 完整快照，不是增量补丁
commit 本地存；push 才上传 GitHub
pull/fetch 需要联网；restore 纯本地不联网
暂存区干净时，restore 默认源 = 本地 HEAD 最新 commit
restore . 范围 = 当前目录所有被跟踪文件
untracked 文件 rm 后 restore 救不回

===== 恢复命令 =====
git restore .                         # 工作区 → 恢复为暂存区/HEAD
git restore 文件                      # 只恢复指定文件
git restore --staged .                # 暂存区 → 恢复为 HEAD
git restore --source=HEAD~1 文件      # 用更早提交恢复
git fetch + git reset --hard origin/main  # 强制对齐远程（危险）
git checkout <旧commit> -- 文件       # 从历史提交恢复单文件
git revert <删除提交hash>             # 反向提交撤销删除

===== 删除提交链路 =====
rm 文件 → git add -u → git commit → git push
# 这样 GitHub 最新版才会删；历史仍可找回
```

---

## 七、跨模块联动：Day 1–4 串成一条线

### 1. K8s 与云网络/权限联动表

| K8s 里学过的 | 云上对应 | 联动/面试要点 |
|---|---|---|
| Pod Pending/CrashLoop/ImagePull | ECS 实例失败/端口不通/拉镜像失败 | 先看状态 → 详情/Events → 日志 → 网络/权限分层 |
| Node / kubelet / CNI | ECS / 交换机 / VPC 路由 / 安全组 | 节点不通先查安全组、路由、系统防火墙、进程 |
| RBAC 403 | RAM NoPermission/未授权 | 身份→组/策略→Action→Resource/地域→前置资源 |
| NetworkPolicy | 安全组（有状态） | 端口不通先查入方向规则 |
| `imagePullSecrets` | ACR 凭证/RAM 权限 | 401/403 vs connection refused |
| Service/Ingress | EIP/SLB/公网入口 | 入口、后端端口、健康检查 |
| Git 四区域/快照 | CI/CD 与配置版本 | PR/commit 留审计；误删用 restore；AK/私钥不进 Git |

### 2. 固定四问模板（后续每个云产品都按这个学）

| 问题 | VPC/交换机/路由表 | 安全组 |
|---|---|---|
| 对应 K8s 什么？ | 集群网络底座/节点子网/路由 | 节点防火墙/补充 NetworkPolicy |
| 工单通常报什么错？ | 跨 VPC 不通、看不到交换机、路由缺失 | 端口连不上、SSH 超时、规则误删 |
| 第一步看什么？ | 地域、VPC、交换机可用区、路由条目 | 入方向协议/端口/来源 CIDR/优先级 |
| 最小权限/红线 | 规划网段、不乱删系统路由 | 禁止 0.0.0.0/0 全端口；SSH 限源 IP |

---

## 八、Day 4 全量速查表

```text
===== 阿里云网络四件套 =====
VPC(10.0.0.0/16)：地域级私有网络，跨 VPC 默认隔离
vSwitch(10.0.0.0/24)：可用区子网
路由表：系统/自定义/动态；下一跳 - 表示本地直连
安全组：实例级有状态防火墙；入/出方向分别配

===== 路由表判断 =====
系统路由 10.0.0.0/24 下一跳 - → 本地直连（不是没路由）
100.64.0.0/10 → 阿里云系统保留段
自定义路由空 → 单 VPC 无 NAT/对等连接/VPN，正常
跨 VPC 默认隔离 → 需对等连接/云企业网/VPN + 路由

===== 安全组 =====
入方向看：协议、端口、来源 CIDR、优先级
有状态：允许入方向后回包自动放；主动出站看 e 方向
红线：禁止 0.0.0.0/0 全端口；SSH 限可信 IP /32

===== 权限边界（Day3+4） =====
只读子用户可看/可进创建页；提交写操作后端拒绝
安全组依赖 VPC/交换机：缺前置资源会卡前端校验
创建失败“当前操作未被授权” = RAM 缺 Create Action
地域：ECS/VPC/ACR 按地域；RAM 账号级全局

===== 排障 =====
ECS 端口不通：入口→安全组入方向→路由/网关→系统防火墙→进程监听
ACR 拉镜像：网络/DNS/安全组 | 认证凭证/imagePullSecrets | 仓库策略/tag
工单 SOP：现象→范围→身份权限→地域资源→网络链路→日志监控→根因→方案/规避→FAQ

===== Git 恢复 =====
commit 本地；push 联网；restore 纯本地不联网
commit 是完整快照；restore . 范围=当前目录所有被跟踪文件
rm 只删工作区；pull 远程无新提交不补文件
restore . 默认从 index(≈HEAD) 恢复；删几个补几个
要同步 GitHub 最新：fetch + reset --hard origin/main（危险）
```

```bash
# 本地 K8s 侧复查命令
kubectl get nodes
# 看节点是否 Ready；对应云上 ECS 实例状态

kubectl describe pod Pod名 -n ns
# 看 Events：ImagePullBackOff / connection refused / 403

kubectl get svc,endpoints -n ns
# Service 不通先看 Endpoints 是否为空

kubectl exec -it Pod名 -n ns -- sh
# 进容器验证 DNS/端口/连通性

kubectl get events -A --sort-by=.lastTimestamp | tail -30
# describe 里 Events 过期时补看
```

---

## 九、掌握程度与面试高频（Day 4 汇总）

| 知识点 | 掌握程度 | 面试高频 |
|---|---|---|
| VPC / vSwitch / 路由表 / 安全组各自作用 | **必须脱口而出** | **高** |
| 系统路由下一跳 `-` 表示本地直连，不是没路由 | **必须脱口而出** | 高 |
| `100.64.0.0/10` 是阿里云系统保留段 | 知道存在即可 | 中 |
| 自定义路由空在单 VPC 无网关时正常 | **必须脱口而出** | 高 |
| 安全组有状态；入/出方向分别控制 | **必须脱口而出** | **高** |
| 安全组入方向看 协议/端口/来源 CIDR/优先级 | **必须脱口而出** | **高** |
| 禁止 `0.0.0.0/0` 全端口，SSH 限源 IP | **必须脱口而出** | 高 |
| ECS 端口不通排查顺序 | **必须脱口而出** | **高** |
| 安全组 vs NetworkPolicy 区别 | 理解原理+能讲 | 高 |
| 控制台能进创建页 ≠ 有写权限；后端未授权 | **必须脱口而出** | **高** |
| 安全组依赖 VPC/交换机的前置关系 | **必须脱口而出** | 中高 |
| ACR 拉镜像失败三方向 | **必须脱口而出** | **高** |
| 工单 SOP 九步 | 理解+能套用 | **高** |
| 跨 VPC 默认隔离，需对等连接/云企业网/VPN | **必须脱口而出** | 高 |
| commit 本地、push 联网；commit 是完整快照 | **必须脱口而出** | 中高 |
| `git restore .` 纯本地、默认 index/HEAD、范围全跟踪文件 | **必须脱口而出** | 中高 |
| `rm` 只删工作区；`pull` 不补本地误删文件 | **必须脱口而出** | 中高 |
| 删除 `add -u + commit + push` 会删 GitHub 当前版，但历史可恢复 | 理解原理+会操作 | 中高 |

### 面试高频问题

1. VPC、交换机、路由表、安全组分别解决什么问题？
2. 阿里云系统路由下一跳为 `-` 是什么含义？为什么自定义路由为空？
3. 安全组和 K8s NetworkPolicy 有什么区别？为什么说安全组有状态？
4. ECS 端口不通，你怎么一步步查？
5. 为什么控制台能打开安全组创建页、也能选网络，但提交仍会失败？
6. 安全组创建页“网络选不了”和“提交未授权”分别是什么阶段的问题？
7. K8s 拉 ACR 镜像 `connection refused` / `401` / `403` / `manifest unknown` 怎么分方向排查？
8. 用户报“看不到 VPC/资源”，你怎么查身份、权限、地域和资源？
9. 云支持工单你会按什么结构整理？
10. `git commit` 和 `git push` 区别？`git restore .` 需要联网吗？恢复源是谁？
11. 为什么 `rm` 删了文件后 `git pull` 不恢复？如果 `commit + push` 会怎样？
12. commit 是完整快照还是变化量？为什么删 4 个文件 `restore .` 恢复 4 个？
13. 你没做过生产云 ECS 大规模实操，怎么说明你的排障能力？

### 面试口径示例

> “阿里云里 VPC 是地域级私有网络，交换机是可用区子网；创建后自动生成系统路由，交换机本地网段对应的系统路由下一跳为空，表示本地直连，不是没路由；自定义路由在单 VPC 无 NAT/对等连接时为空是正常的。安全组是实例级有状态防火墙，排查端口不通先看入方向协议/端口/来源，再看路由、系统防火墙和进程监听。权限上我用只读 RAM 子用户验证过：能进安全组创建页是因为前端调 `Describe*`，真正提交时后端因缺少 `ecs:CreateSecurityGroup` 返回未授权；之前选不了网络则是缺少 VPC/交换机前置资源的前端校验。我没有在生产大规模开 ECS 控制成本，而是用本地 master+worker 双节点 K8s 模拟 Pod/节点故障，用免费 VPC/交换机/安全组和只读 RAM 练云网络与权限边界；客户报实例不通时我会按身份权限→地域→VPC/交换机/路由→安全组→系统防火墙/进程→镜像三方向排查，并按工单 SOP 输出现象、范围、根因和最小修复。”

**Git 面试口径**：
> “Git 的 commit 是完整项目快照，只写入本地 `.git`，不联网；`git push` 才上传到 GitHub。`git restore .` 默认用暂存区（干净时等于本地 HEAD）覆盖工作区当前目录所有被跟踪文件，纯本地操作，删几个补几个。本地误删文件后 `git pull` 不会恢复，因为远程和本地 HEAD 都没变；如果真要同步 GitHub 最新要用 `fetch + reset --hard origin/main`。若把删除 `add -u + commit + push`，GitHub 当前分支文件也会消失，但历史提交还在，可用 `checkout <旧commit> -- 文件` 或 `git revert` 找回。”

---

## 十、Day 4 摸鱼练习与参考答案

1. **用户 ECS 的 8080 端口外网不通，写出前 5 个排查点。**  
   → 入口（公网 IP/EIP/SLB 后端）、安全组入方向 8080+来源 CIDR、路由/网关、系统防火墙、进程监听 `0.0.0.0:8080`。
2. **安全组入方向 `0.0.0.0/0 TCP 22` 有什么风险？怎么改更安全？**  
   → 公网任意 IP 可爆破 SSH；改为固定公网 IP `/32`、跳板机/VPN 来源，按需临时开放。
3. **为什么说安全组有状态？允许入方向 80 后需要额外开出方向回包吗？**  
   → 连接跟踪；允许的入站连接回包自动放行，不需要额外开出方向。
4. **Pod 报 `ImagePullBackOff`，Events 是 `i/o timeout`，先查哪三层？**  
   → 节点 DNS/域名解析、VPC 路由/ACR 地域可达性、安全组出方向/网络 ACL。
5. **Pod 报 `403 Forbidden` 拉 ACR 镜像，可能哪三类原因？**  
   → 仓库/RAM 权限、`imagePullSecrets` 凭证错误或过期、镜像名/tag/加速源策略限制。
6. **子用户报“看不到 VPC”，写出排查顺序（至少 4 步）。**  
   → 当前身份/是否加入用户组 → 只读策略是否绑定生效 → Action/Resource → 地域是否切对 → 权限诊断。
7. **把工单 SOP 九步默写一遍。**  
   → 现象 → 影响范围 → 身份权限 → 地域资源 → 网络链路 → 日志监控 → 根因 → 方案/规避 → FAQ 沉淀。
8. **阿里云系统路由下一跳 `-` 说明什么？`100.64.0.0/10` 是什么？**  
   → `-` 表示本地直连；`100.64.0.0/10` 是阿里云系统保留/内部服务网段，系统自动创建，不要动。
9. **`rm` 删了 day01~04 后为什么 `git pull` 不恢复？恢复用什么命令？**  
   → `rm` 只改工作区，本地 HEAD 和远程没变，pull 无新提交可合并；用 `git restore .` 从本地暂存区/HEAD 恢复。它不联网，恢复的是完整快照中所有被跟踪文件。
10. **commit 是完整快照还是变化量？如果 `rm + add -u + commit + push` 会怎样？**  
    → 完整快照；删除提交推到 GitHub 后最新 main 文件消失，但历史提交仍在，可用 `git checkout <旧commit> -- 文件` 或 `git revert` 找回。

---

## 十一、待办与 Day 5 预告（实操补位）

### 今日待办
- [ ] 确认 `~/k8s-learning-notes` 文件已恢复、`git status` 干净。
- [ ] 将本笔记保存为 `day04.md`，**先脱敏 VPC/交换机/路由表 ID、账号 ID、身份信息**，走分支/PR 提交到 `greys97/k8s-learning-notes`。
- [ ] 保持 `git status` 和敏感词 `grep` 自检习惯，AK/私钥/Token/账号 ID 不提交。
- [ ] 可选：以后如需真实安全组规则观察，用主账号建免费安全组 + SSH 限源 IP 规则，再切 `trainee-ops` 只读查看；**绝不创建 ECS/NAT/EIP/SLB/ACK。**

### Day 5 课表方向：把今天理论落回“实例/节点失败”实操（全免费）
1. **本地 K8s 节点故障实操**：`kubectl cordon/drain`、停 kubelet/containerd 观察 Node NotReady、恢复；对应云上 ECS 实例异常。
2. **Pod/Service/ACR 链路复盘**：Endpoints 空、DNS、ImagePullBackOff 三方向再走一遍。
3. **云支持工单沙盘**：3 个场景（安全组未放 8080、子用户看不到 VPC、Pod 拉 ACR 403）写排查步骤 + 结论 + 最小修复。
4. **CI/CD 链路断点梳理**：GitHub Actions→ACR→K8s 各段凭证/权限/网络断点。
5. **摸鱼练习换新题**：节点 NotReady 排查顺序、安全组规则判断、工单信息补全。

回我 **“Day 4 收工，开 Day 5 实操版”** 即可进入下一课。
