y 3 完整学习笔记（2026-12-25 周五）

**主题**：Git 巩固提交 `day02.md` + 阿里云 RAM 零基础实操（用户组/只读策略/子用户/MFA/权限验收）
**环境**：阿里云主账号（仅管理）→ RAM 控制台；子用户 `trainee-ops` 通过虚拟 MFA 登录；当前地域华东1（杭州）；已有 ACR 个人版；不创建收费资源。
**目标岗位口径**：云技术支持 / 云原生运维（K8s 12k–15k 方向），重点补齐“云上身份权限 + 工单排障证据链 + 最小权限规范”。
**学习节奏**：2026-12-19 起；工作日 2–2.5h，周末 3–4h，节假日 4–6h；春节 2/6–2/21 低强度；主面试窗口 2027/3/16–4/30。
**安全提醒**：截图中出现主/子账号 ID、身份信息、用户名、请求 ID，正式笔记/公开分享需打码脱敏。

---

## 一、今日完成与验收清单

| 项 | 状态 | 说明 |
|---|---|---|
| 确认 Day2 故障 Pod 已清理 | ✅ | `default` 命名空间无残留故障 Pod |
| Git 提交 `day02.md`：分支 → PR → Merge → 本地 main pull | ✅ | GitHub `main` 已有 `day02.md`；理解分支/暂存区非目录、PR 与 pull 区别 |
| 查看阿里云 RAM 权限策略 JSON | ✅ | 理解 Effect/Action/Resource/Condition |
| 创建用户组 `ops-readonly`（只读运维组） | ✅ | 统一给一类身份授权 |
| 绑定 4 个只读系统策略 | ✅ | ECS / VPC / RAM / ContainerRegistry 只读 |
| 创建 RAM 子用户 `trainee-ops`（仅控制台访问、不建 AK）并加入组 | ✅ | 避免程序凭证泄露 |
| 子用户强制 MFA 并通过虚拟 MFA 登录 | ✅ | 账号安全基线 |
| 子用户权限验证：能看列表、写操作被拒 | ✅ | 创建 RAM 用户返回 `NoPermission` / `ram:CreateUser` |
| 排查并理解“安全组表单卡住”“购买页能进”等误区 | ✅ | 区分前端渲染、前置资源依赖与后端鉴权 |
| 主账号开 MFA、确认无主账号 AK | ⏳ 待确认 | 建议主账号保持无 AK |
| 整理 `day03.md` 并提交 GitHub（脱敏） | ⏳ 建议后续做 | 不要提交账号 ID/AK/密码 |

**已绑定的 4 个只读系统策略**：

```text
AliyunECSReadOnlyAccess
AliyunVPCReadOnlyAccess
AliyunRAMReadOnlyAccess
AliyunContainerRegistryReadOnlyAccess
```

> 重要纠偏：ACR 只读系统策略名为 `AliyunContainerRegistryReadOnlyAccess`，不是 `AliyunACRReadOnlyAccess`。这是云产品服务前缀命名规范。

---

## 二、Git 巩固：提交 `day02.md` 与工作流复盘

### 1. 类比：分支与暂存区不是普通文件夹

- **工作区**：桌上稿子，`ls` 可见。
- **暂存区**：`.git/index` 索引文件，`git add` 只是登记“本次要提交的快照”，**不会把文件从工作区搬走**，`ls` 看不到。
- **分支**：指向某次提交的指针/书签，存在 `.git/refs/heads/`，不是目录，`ls` 看不到。
- **本地仓库**：`.git/objects` 历史快照。
- **远程仓库（origin）**：GitHub 云端副本。
- **PR（Pull Request）**：合并申请单，用于审查、CI 门禁、审计，保护 `main` 主干。
- **Merge**：把分支变更正式并入远程 `main`。
- **pull**：合并后把远程 `main` 同步回本地，不是替代合并。

**文字流程图**：

```text
main → checkout -b docs/day02-notes → 编辑 day02.md
→ git add → 暂存区(.git/index) → git commit -m "..." → 本地提交
→ git push -u origin docs/day02-notes → 远程分支
→ GitHub 网页 Create PR → Merge pull request → 远程 main 更新
→ 本地 git checkout main → git pull origin main → 本地出现 day02.md
→ git branch -d docs/day02-notes → 清理已合并本地分支
```

### 2. 带注释命令

```bash
cd ~/k8s-learning-notes
# 进入仓库；不在仓库内执行 git 会报 not a git repository

git checkout main
# 从 main 开始，避免带着旧分支状态

git pull origin main
# 先同步远程 main，避免基于过期主干开分支

git checkout -b docs/day02-notes
# 创建并切换功能分支，不影响 main

vim day02.md
# 保存 Day2 笔记；绝不写私钥、AK/SK、密码、Token、kubeconfig 明文

git status
# 查看 Untracked files 和当前分支

git add day02.md
# 登记进暂存区，文件仍在工作区

git commit -m "docs: add day02 notes"
# 生成本地提交快照；-m 说明是提交元数据，用于回溯/审计/回滚/CI 分类

git push -u origin docs/day02-notes
# 推送新分支并绑定上游

# GitHub 网页：Compare & pull request → Create pull request → Merge pull request

git checkout main
# 切回 main

git pull origin main
# 拉取远程已合并结果，本地 main 出现 day02.md

git branch -d docs/day02-notes
# 删除已合并本地分支；若警告 not yet merged to HEAD，说明 PR 未 merge 或 main 未 pull
```

### 3. 核心概念对比表

| 动作/概念 | 作用 | 不是干什么 | 掌握程度 |
|---|---|---|---|
| `git push` 分支 | 上传草稿分支到 GitHub | 不等于进入 `main` | 必须会 |
| PR + Merge | 审查、门禁后并入 `origin/main` | 不是“为了方便 pull” | **必须脱口而出** |
| `git pull origin main` | 同步远程已合并结果到本地 | 不负责合并 | **必须脱口而出** |
| `commit -m` 说明 | 提交元数据：历史、回滚、PR、CI 分类 | 不参与代码运行 | 理解原理+能举例 |
| `branch` / `index` | 提交指针 / 暂存索引 | 不是普通目录，`ls` 看不到 | **必须脱口而出** |

**面试口径**：
> “日常改笔记/配置我会开功能分支，`add + commit + push` 后提 PR，合并进 `main` 再本地 `pull` 同步。分支本质是提交指针，暂存区是 `.git/index`，都不是普通目录。PR 是保护主干和审计的门禁，pull 只是合并后的同步。”

---

## 三、阿里云 RAM 核心模型与零基础实操

### 1. 生活类比：云平台是一栋写字楼

- **主账号**：大楼产权人，最高权限，只用于账号、账单、安全管理，平时不干活。
- **RAM 用户**：员工工牌，长期身份。
- **用户组**：部门，把一类员工统一管理授权。
- **RAM 角色 / STS**：临时工牌/外包证，按需授权、到期回收。
- **权限策略 Policy**：门禁规则清单，写清“谁能对哪类资源做什么动作”。
- **MFA**：二次验证，类似银行 U 盾/动态口令。
- **AccessKey（AK/SK）**：程序用的“账号+密码”，调用云 API；泄露会被冒充操作云资源。

### 2. 核心身份对象对比表

| 对象 | 作用 | 使用场景 | 风险/规范 | 掌握程度 |
|---|---|---|---|---|
| 主账号 | 最高权限 | 实名、账单、RAM 管理 | 日常不用；不创建主账号 AK；开 MFA | **必须脱口而出** |
| RAM 用户 | 长期人员身份 | 运维/开发控制台或程序访问 | 按岗授权；程序用最小权限 AK/STS；强制 MFA | **必须脱口而出** |
| 用户组 | 一类身份集合 | `ops-readonly` 统一绑只读策略 | 组授权，避免逐个配置 | **必须脱口而出** |
| RAM 角色 | 临时/受信身份 | 跨服务、CI、角色扮演 | 配合 STS 短期凭证 | 理解原理 |
| STS Token | 临时凭证 | 临时任务/角色扮演 | 短期有效，降低泄露风险 | 理解原理 |
| Policy | 权限规则 JSON | 只读/读写/自定义策略 | Effect/Action/Resource/Condition | **必须脱口而出** |
| MFA | 登录二次验证 | 主账号/子用户登录保护 | 强制安全基线；备用设备/恢复码 | 必须知道 |

### 3. 本次 RAM 建模流程（文字流程图）

```text
主账号登录 RAM
→ 查看系统权限策略（理解 JSON）
→ 创建用户组 ops-readonly
→ 绑定 ECS/VPC/RAM/ContainerRegistry 只读策略
→ 创建 RAM 子用户 trainee-ops（仅控制台访问，不建 AK）
→ 加入 ops-readonly 用户组
→ 子用户登录，按安全策略绑定虚拟 MFA
→ 验证：能查看列表；写操作被后端拒绝
```

### 4. Policy JSON 四要素

```json
{
  "Version": "1",                  // 策略语言版本
  "Statement": [
    {
      "Effect": "Allow",           // Allow 允许；Deny 拒绝，Deny 优先
      "Action": [                  // 云 API 动作，必须带服务前缀
        "ecs:DescribeInstances",   // 查看 ECS 实例列表
        "vpc:DescribeVpcs"         // 查看 VPC 列表
      ],
      "Resource": "*",             // 资源范围；* 全部，生产应尽量精确
      "Condition": {}              // 条件限制，如 MFA/IP/标签
    }
  ]
}
```

| 要素 | 含义 | 类比 |
|---|---|---|
| `Effect` | Allow / Deny，Deny 优先 | 门禁放行/明确禁止 |
| `Action` | 具体云 API 动作（如 `ram:CreateUser`） | 能做什么动作 |
| `Resource` | 作用资源范围（`*` / 资源组 / ARN） | 对哪扇门 |
| `Condition` | MFA、IP、标签等条件 | 附加限制 |

**资源范围**：本次绑定为“账号级别”，全账号生效；生产最小权限会按资源组/指定资源/标签进一步收窄。

### 5. 强制 MFA 的原因与规范

- 阿里云按账号安全设置/账号 UID 逐步强制 MFA（官方公告 2024-08-26 起对高权限/满足策略的 RAM 用户上线）；
- 即使子用户只是只读，只要账号级全局安全策略要求，登录也会强制 MFA；
- 这是**安全基线，不是配置错误或权限故障**；
- 生产建议：虚拟 MFA + 安全手机互为备用，保存恢复码；主账号同样开启 MFA。

---

## 四、权限验证与云工单排障证据链（Day 3 核心）

### 1. 云 API 请求鉴权流程（文字流程图）

```text
用户/程序发起请求（控制台 / API）
→ 阿里云认证身份（主账号 / RAM 用户 / 角色 / STS）
→ 查找绑定的 Policy（用户组/直接授权/角色）
→ 检查 Effect / Action / Resource / Condition
→ 允许则执行；否则返回 NoPermission / 403 Forbidden
```

对应 K8s RBAC：

```text
Pod/用户带凭证请求 API Server
→ 认证身份
→ RoleBinding/ClusterRoleBinding 找到权限
→ 检查 verb / resource / namespace
→ 允许则执行；否则 403 Forbidden
```

### 2. 今天遇到的权限现象与根因对比（重要）

| 现象 | 是否等于没权限 | 真正原因 | 正确验证方式 |
|---|---|---|---|
| 右上角显示 RAM 用户，ECS 实例列表 0 条 | ❌ | 当前地域确实未创建 ECS | 空列表 ≠ 无权限；看地域和资源是否存在 |
| ECS 购买页/自定义购买能打开，规格价格可见 | ❌ | 前端初始化调用 `DescribeInstanceTypes/DescribeVpcs` 等只读 API | 页面能开 ≠ 有写权限；提交写操作才后端鉴权 |
| 创建安全组页能进入，但网络下拉无可用 VPC/交换机 | ❌ | 安全组必须挂在 VPC 下；无前置资源 + 前端必填校验，请求未到后端 | 不是 RAM 拒绝；补齐前置资源或换无前置依赖的写操作验证 |
| 底部“确定创建”按钮灰 | ❌（不一定是权限） | 前端必填项未填（网络未选） | 先看红字必填提示 |
| 提交创建 RAM 用户 → 弹窗 `没有权限 / NoPermission` | ✅ | 后端鉴权：缺少 `ram:CreateUser` Action | 看错误码 + 鉴权操作 + 鉴权主体 + 请求 ID |
| RAM 手动“权限诊断”页面提示“请求数据无效” | ❌ | 诊断页对输入格式要求严格（Action 必须 `service:Action`，Resource 需 ARN/`*`） | 不一定死磕，直接用报错弹窗里的“诊断”或看策略 JSON |

### 3. 实抓报错弹窗解剖（标准云工单证据）

截图报错内容要点：

```text
提示：没有权限 / 当前操作未被授权。请联系账号管理员授权。
错误码：NoPermission
请求 ID：01A2AC2D-...   （每次请求唯一，提工单/找支持必带）
鉴权操作：ram:CreateUser （最关键：触发鉴权的具体 Action）
鉴权主体：RAM 用户 / 身份信息 / 所属账号
策略类型：基于身份策略（账号级）
权限判定：权限不足
```

**为什么能看用户列表却不能创建？**

| 操作 | 后端 Action | 只读策略是否允许 | 结果 |
|---|---|---|---|
| 打开用户列表 / 看已有用户 `123sss` | `ram:ListUsers` / `Get*` | ✅ `AliyunRAMReadOnlyAccess` 允许 | 能看 |
| 打开创建用户表单 | 前端渲染，不触发写 API | 只读可进页 | 能看表单 |
| 提交创建用户 | `ram:CreateUser` | ❌ 只读策略无此 Action | `NoPermission` 被拒 |

**排障四件套（面试必背）**：
1. 错误码（`NoPermission` / `Forbidden.RAM`）
2. 鉴权操作（如 `ram:CreateUser`）
3. 鉴权主体（主账号 / RAM 用户 / 角色 / STS）
4. 请求 ID（提工单/查日志用）

### 4. 云 API / 控制台 403 排查顺序（文字流程图）

```text
看到无权限/403
→ 记录错误码 + 鉴权操作 + 鉴权主体 + 请求 ID
→ 确认当前身份（主账号/RAM用户/角色/STS）与登录地域
→ 查用户所属用户组 / 直接绑定策略
→ 查 Policy 的 Action 是否覆盖该 API（注意服务前缀）
→ 查 Resource 范围 / 资源组 / 地域 / 前置资源依赖
→ 查 Condition（MFA/IP/标签）、权限边界、SCP
→ 用报错弹窗“诊断”或 RAM 权限诊断确认缺哪个 Action
```

**常见误区清单**：
- 只看按钮可见/灰，不测后端；
- 把空列表当没权限；
- 把前端必填校验（缺 VPC/交换机）当 RAM 拒绝；
- 策略名搜不到（如 `AliyunACRReadOnlyAccess` 不存在）；
- 权限绑在用户组但用户没加组；
- 不确认地域（ECS/VPC/ACR 按地域，RAM 账号级全局）。

---

## 五、跨模块联动：把 Day 1–3 串成一条线

### 1. RAM vs K8s RBAC 对比表

| 维度 | 阿里云 RAM | K8s RBAC | 联动/面试要点 |
|---|---|---|---|
| 身份 | 主账号 / RAM 用户 / 角色 / STS | User / ServiceAccount | 人和程序身份分开 |
| 权限清单 | Policy JSON（Effect/Action/Resource/Condition） | Role / ClusterRole（rules） | 都是“允许哪些动作” |
| 绑定 | 用户/用户组/角色绑定 Policy | RoleBinding / ClusterRoleBinding | 权限不直接长在身份上，靠绑定 |
| 动作粒度 | `ecs:DescribeInstances`、`ram:CreateUser` | verbs `get/list/create/delete` + resources | 云 API 更细 |
| 范围 | 账号级 / 资源组 / 资源 ARN | Namespace / Cluster | RAM 可更细 |
| 临时凭证 | STS Token | SA Token（Projected） | 都优先短期凭证 |
| 拒绝表现 | `NoPermission` / 403 | `kubectl` 403 Forbidden | 排查逻辑一致 |
| 验证工具 | 报错弹窗“诊断” / RAM 权限诊断 | `kubectl auth can-i` | 都支持模拟/诊断 |
| 默认权限 | 新建 RAM 用户默认无权限（需授权） | 新建 SA 默认无权限（需绑定） | 最小权限原则 |

### 2. 云凭证体系对比（安全红线）

| 凭证 | 用途 | 给谁 | 能否进 Git | 泄露后果 | 对应 K8s/CI |
|---|---|---|---|---|---|
| SSH 私钥 `id_ed25519` | 登录 Linux/GitHub | 自己设备 | **绝不能** | 冒充登录/push | 集群证书/私钥 |
| SSH 公钥 `.pub` | 登记 GitHub/服务器 | 可公开 | 可以 | 无直接风险 | 公共部分 |
| 阿里云 AK/SK | 程序调云 API | 程序/CI，最小权限 | **绝不能** | 操作云资源 | SA Token / kubeconfig |
| STS Token | 临时云 API 凭证 | 临时任务/角色扮演 | 不能明文提交 | 短期风险 | Projected SA Token |
| K8s SA Token | Pod 访问 API Server | Pod | 不能明文提交 | 操作集群 API | — |
| kubeconfig | kubectl 访问集群 | 管理员/运维 | **绝不能** | 集群管理员权限 | — |
| ACR 登录凭证 | 推/拉镜像 | 节点/CI | 不能明文入库 | 推恶意镜像/拉数据 | `imagePullSecrets` |

**安全红线**：
1. 主账号只做管理，日常用 RAM 用户/角色。
2. 主账号不创建 AK；程序必须用 AK 时，使用最小权限 RAM 用户/角色，优先 STS 临时凭证并定期轮换。
3. 私钥、AK/SK、Token、kubeconfig 不进 Git、不发群、不写笔记明文；`.gitignore` 排除凭证文件，禁止 `git add .` 盲加。

### 3. 与 CI/CD 和 Pod 排障的联动

之前链路：**GitHub Actions → 构建镜像 → 推 ACR → 更新 K8s Deployment**。  
云端每一环都涉及权限/凭证：

| 链路环节 | 可能断点 | Day 3 联动点 |
|---|---|---|
| GitHub 提交/PR | Secret 泄露、凭证入库 | 私钥/AK/SK/Token 不进 Git |
| Actions 推 ACR | Runner 是否有 ACR 推送权限、凭证是否过期、RAM 策略是否允许 | RAM 最小权限、AK/SK/STS |
| K8s 拉 ACR 镜像 | `ImagePullBackOff`（网络 refused / 403 / tag 错） | Day 2 Events 区分网络与 401/403；Day 3 云权限 |
| K8s 更新 Deployment | CI 调 K8s API 需要 kubeconfig/SA Token/RBAC | K8s RBAC vs RAM 都强调最小权限 |
| 工单反馈“看不到资源/没权限” | 身份/策略/地域/前置资源 | Day 3 四件套与排查顺序 |

**面试串联口径**：
> “我做过 GitHub Actions 推 ACR 再更新 K8s Deployment 的链路。到了云上，这条链路涉及三类凭证：Git 用 SSH Key，CI 调云 API 用 RAM 用户/角色的 AK/SK 或 STS，K8s 拉私有镜像用 imagePullSecrets。任何一类权限过宽或泄露都会出问题；排查时我会按身份→策略→资源范围→网络链路看。这和 K8s RBAC 的 RoleBinding、403 排障是同一套授权模型。”

### 4. 云产品认知地图（初版）

| 产品 | 一句话用途 | 与 K8s 类比 | 掌握程度 |
|---|---|---|---|
| RAM | 云上身份与权限 | K8s RBAC | **必须脱口而出** |
| VPC | 云上私有网络 | 集群网络底座 | 理解原理 |
| 安全组 | 云上虚拟防火墙 | 节点级 NetworkPolicy | 理解原理 |
| ECS | 云服务器 | K8s Node | 理解原理 |
| ACR | 容器镜像仓库 | 私有镜像源 | 必须会 |
| ACK | 托管 K8s | kubeadm 集群托管版 | 知道存在 |
| SLB/CLB | 负载均衡 | Service LoadBalancer | 理解原理 |
| 云监控/日志 | 指标与日志 | Prometheus/Loki | 知道存在 |

---

## 六、Day 3 全量速查表

```text
===== 阿里云 RAM 建模 =====
主账号(只管理/不建AK/开MFA)
→ 用户组 ops-readonly（部门）
→ 绑定 4 个只读系统策略：
   AliyunECSReadOnlyAccess
   AliyunVPCReadOnlyAccess
   AliyunRAMReadOnlyAccess
   AliyunContainerRegistryReadOnlyAccess  # 注意不是 AliyunACRReadOnlyAccess
→ RAM 用户 trainee-ops（仅控制台，不建 AK）
→ 加入用户组
→ 强制虚拟 MFA 登录
→ 验证：能 List/Get，写 Create 被拒

===== Policy JSON 四要素 =====
Effect：Allow / Deny（Deny 优先）
Action：云 API 动作（必须带服务前缀，如 ram:CreateUser）
Resource：资源范围（* / 资源组 / ARN）
Condition：条件（MFA / IP / 标签等）

===== 权限验证现象判断 =====
空列表 ≠ 无权限（可能地域无资源/未创建）
能进购买页/创建页 ≠ 有写权限（前端调 Describe* 只读）
按钮灰/红字必填 ≠ RAM 拒绝（可能是前端校验/缺前置资源，如安全组依赖 VPC/交换机）
提交后弹窗 NoPermission = 后端真实鉴权拒绝
安全组依赖：VPC → 交换机 → 安全组
地域：ECS/VPC/ACR 按地域；RAM 账号级全局

===== 云工单排障四件套 =====
错误码（NoPermission / Forbidden.RAM）
鉴权操作（ram:CreateUser）
鉴权主体（主账号/RAM用户/角色/STS）
请求 ID（提工单/查日志）

===== 403 / NoPermission 排查顺序 =====
身份 → 所属组/直接策略 → Action 是否覆盖（带前缀）
→ Resource/资源组/地域/前置资源 → Condition/边界/SCP
→ 弹窗“诊断”或 RAM 权限诊断

===== MFA 规范 =====
账号级安全策略可强制；虚拟 MFA + 安全手机互为备用；保存恢复码

===== 安全红线 =====
主账号不建 AK；AK/SK、SSH 私钥、SA Token、kubeconfig 不进 Git
截图文稿脱敏账号 ID/身份信息/用户名
```

```bash
# Git 仓库敏感信息自检
cd ~/k8s-learning-notes
git status
# 确认没有私钥/AK/Token/密码文件待提交

grep -RInE "LTAI|AccessKey|BEGIN OPENSSH PRIVATE KEY|password|token|185248" .
# 粗略扫描仓库是否误含敏感词/账号 ID；命中人工确认并删除后再提交
```

---

## 七、掌握程度与面试高频（Day 3 汇总）

| 知识点 | 掌握程度 | 面试高频 |
|---|---|---|
| 主账号只管理，日常用 RAM 用户/角色 | **必须脱口而出** | 高 |
| 用户组 + 只读策略授权，最小权限 | **必须脱口而出** | 高 |
| Policy JSON 四要素 Effect/Action/Resource/Condition | **必须脱口而出** | 高 |
| ACR 只读策略全称 `AliyunContainerRegistryReadOnlyAccess` | 必须记住 | 中高 |
| 账号级别 vs 资源组级别范围 | 理解原理 | 中高 |
| 云 API `NoPermission` 排查四件套 | **必须脱口而出** | **高** |
| 控制台能进创建页 ≠ 有写权限（前端 Describe* vs 后端 Create*） | **必须脱口而出** | **高** |
| 空列表 ≠ 无权限；地域/未创建/前置资源区别 | **必须脱口而出** | 高 |
| 安全组依赖 VPC/交换机，缺前置资源卡前端校验 | **必须脱口而出** | 中高 |
| RAM 与 K8s RBAC 类比 | 理解原理+能讲 | 高 |
| AK/SK 不进 Git，主账号 AK 风险 | **必须脱口而出** | **高** |
| MFA 强制原因与备用方案 | 理解原理+能讲 | 中高 |
| RAM 权限诊断输入格式（Action 带服务前缀、Resource ARN/`*`） | 知道即可，优先用弹窗诊断 | 中 |
| 权限诊断/访问分析工具 | 知道存在+会用 | 中高 |
| 截图/笔记脱敏与工单合规 | 必须养成习惯 | 中高 |

### 面试高频问题

1. 阿里云主账号、RAM 用户、RAM 角色、STS Token 分别适合什么场景？
2. 为什么主账号不建议创建 AccessKey？程序必须用 AK 怎么做最小权限？
3. Policy JSON 里 Effect / Action / Resource / Condition 各是什么？Deny 和 Allow 谁优先？
4. 新建 RAM 用户默认有什么权限？怎么授权更规范？
5. 子用户查看 ECS 报 403/NoPermission，写出排查顺序。
6. 为什么控制台能打开 ECS 购买页/安全组创建页，却不代表有写权限？
7. `NoPermission` 报错里“鉴权操作 `ram:CreateUser`”和“请求 ID”分别有什么用？
8. 安全组创建页网络下拉为空/交换机为 0，是什么原因？和权限有关系吗？
9. RAM 的“用户组 + 策略授权”对应 K8s RBAC 的什么？
10. 阿里云账号被强制 MFA，是配置错误还是安全基线？
11. SSH Key、AK/SK、STS Token、K8s SA Token、kubeconfig、ACR 凭证分别用在哪？哪些绝不能进 Git？
12. 你之前 GitHub Actions → ACR → K8s 链路里，云上权限可能断在哪几环？

### 面试口径示例

> “我在阿里云上用 RAM 做最小权限：主账号只做账号和账单管理，日常用 RAM 用户；创建用户组 `ops-readonly`，绑定 ECS/VPC/RAM/ContainerRegistry 只读系统策略；再建 RAM 子用户只开控制台访问、不创建 AK，加入用户组并强制 MFA。验证时我发现控制台购买页/创建页能打开，是因为页面初始化调用的是 `Describe*` 只读接口；真正提交写操作时后端返回 `NoPermission`，鉴权操作 `ram:CreateUser`，我会根据错误码、鉴权操作、身份和请求 ID 排查，点诊断看缺少哪个 Action。安全组创建页卡在选网络，是因为安全组依赖 VPC/交换机，缺前置资源触发前端校验，不是账号故障。Policy 是 Effect/Action/Resource/Condition 清单，和 K8s RBAC 的 Role/Binding 类似。SSH Key、AK/SK、SA Token、kubeconfig 是不同凭证体系，私钥和 AK 都不进 Git。这套权限意识会直接用在 GitHub Actions 推 ACR 和 K8s 拉镜像的链路排障里。”

---

## 八、Day 3 摸鱼练习与参考答案

1. **主账号、RAM 用户、RAM 角色、STS Token 分别适合什么场景？**  
   主账号：账号/账单/安全管理；RAM 用户：长期员工身份；RAM 角色：跨服务/临时/受信授权；STS：短期临时凭证。

2. **Policy JSON 四要素？**  
   Effect、Action、Resource、Condition；Deny 优先于 Allow。

3. **为什么能看用户列表，却不能创建用户？**  
   只读策略允许 `ram:ListUsers/Get*`，不允许 `ram:CreateUser`；写操作被后端鉴权拒绝。

4. **`NoPermission` 报错中“鉴权操作 `ram:CreateUser`”说明什么？**  
   说明后端实际拦截的具体 API Action；缺失这个 Action 的 Allow 权限。

5. **云 API 无权限时优先记录哪 4 项？**  
   错误码、鉴权操作、鉴权主体、请求 ID。

6. **安全组创建页网络选不了，可能是什么原因？**  
   当前地域无可用 VPC/交换机（依赖前置资源），且子用户只读不能创建 VPC；前端必填校验拦截，非 RAM 拒绝。

7. **为什么不能只用“按钮灰不灰”判断权限？**  
   按钮可能是前端必填/资源校验；真正鉴权在后端 API。

8. **`AliyunACRReadOnlyAccess` 为什么搜不到？正确名？**  
   非官方系统策略名；ACR 对应 `AliyunContainerRegistryReadOnlyAccess`。

9. **RAM 用户组+只读策略对应 K8s RBAC 什么？**  
   类似 Role/ClusterRole + RoleBinding/ClusterRoleBinding。

10. **子用户被强制 MFA 是配置错吗？**  
    不是，是账号级安全基线要求；用虚拟 MFA 绑定并登录即可，生产应准备备用方式。

---

## 九、交付物与 Day 4 预告

### Day 3 待办

- 主账号确认已开启 MFA、无主账号 AccessKey。
- 将本笔记保存为 `day03.md`，**删除/打码账号 ID、身份信息、请求 ID、用户名等**后，用分支/PR 提交到 `greys97/k8s-learning-notes`。
- 保持 `git status` 与敏感词 `grep` 自检习惯。

### Day 4 预告（下一个学习块）

**主题**：VPC + 安全组 + ECS/ACR 网络排障认知（云平台五件套串线）  
内容：
1. VPC、交换机、路由表、安全组各自管什么（生活类比）；
2. 安全组入方向/出方向规则如何导致 ECS/节点不通；
3. ACR 拉镜像失败三方向：网络、认证、仓库策略（衔接 Day 2 的 `connection refused` 与 `403 Forbidden`）；
4. 云支持工单排查话术模板：现象 → 影响范围 → 身份/权限/地域 → 网络链路（VPC/路由/安全组）→ 日志/监控 → 根因/解决方案；
5. 摸鱼练习：安全组规则判断、云上不通排查顺序、工单信息补全；
6. 固定四问学每个云产品：对应 K8s 什么 / 工单报什么错 / 第一步看什么 / 最小权限与红线。
