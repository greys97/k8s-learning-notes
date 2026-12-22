y 1 学习笔记（2026-12-19 周六）

**主题**：GitHub 零基础恢复（SSH + 首次 push） + K8s 命令场景恢复 R1（Pod 排障）
**环境校准**：实际为 **master + worker 双节点集群**（Rocky Linux 9.3，K8s v1.28.2，master `192.168.192.130`，worker `192.168.192.131`，Flannel 跨节点），此前记录的“单节点/IP 192.168.197.100”以实际为准。
**学习节奏确认**：2026-12-19 起；工作日 2–2.5h，周末 3–4h，节假日 4–6h；春节 2/6–2/21 低强度；主面试窗口 2027/3/16–4/30。

---

## 一、GitHub 零基础与 SSH 认证

### 1. 类比：印章与门禁卡

- **私钥**：你手里的印章本体，只留本机，绝不外传。
- **公钥**：印章盖出来的印迹，可以登记给 GitHub / 服务器。
- **SSH 认证**：GitHub 发随机挑战 → 本地用私钥签名 → GitHub 用登记的公钥验签 → 通过。
- **Git 四区域**：工作区（改稿）→ 暂存区（挑页装袋）→ 本地仓库（封存贴标签）→ 远程仓库（寄到云端保险柜）。

### 2. 核心概念对比表

#### 公钥 vs 私钥

| 维度 | 私钥 `id_ed25519` | 公钥 `id_ed25519.pub` |
|---|---|---|
| 位置 | 本机 `~/.ssh/` | 同目录生成，复制到 GitHub/服务器 |
| 是否能查看 | 能看，`BEGIN OPENSSH PRIVATE KEY` | 能看，`ssh-ed25519 AAAA...` |
| 给谁 | **只留自己设备，绝不上传** | 贴到 GitHub 或目标平台 |
| 作用 | 对挑战签名，证明“我是我” | 让对方验证签名 |
| 权限 | `600` | 通常 `644` |
| 泄露后果 | 别人可冒充你 push/登录 | 无直接风险，但不要乱改 |

#### 三个“邮箱/名字”别混

| 配置项 | 作用 | 是否随便写 |
|---|---|---|
| `ssh-keygen -C "邮箱"` | 公钥末尾注释，方便人识别 | 能，写机器名也行，不参与认证 |
| `git config --global user.email` | commit 作者标识，GitHub 用它关联贡献 | 建议与 GitHub 一致 |
| GitHub 登录邮箱/账号 | 登录平台身份 | 不能随便改 |

#### SSH Key vs 其他凭证

| 场景 | 是否用 SSH Key | 实际凭证 |
|---|---|---|
| GitHub/GitLab/Gitee | 能 | 登记公钥 |
| 自己的 Linux 服务器 | 能 | 公钥写入 `authorized_keys` |
| 阿里云 RAM / API | 不能 | AccessKey / STS Token |
| ACR 镜像仓库登录 | 不能直接当 SSH | 账号密码 / 临时 Token |
| K8s Pod 访问 API Server | 不能 | ServiceAccount Token / 客户端证书 |

### 3. 文字流程图

**SSH 认证流程**：
本地执行 `ssh -T git@github.com` → SSH 客户端找默认私钥 `~/.ssh/id_ed25519` → 对 GitHub 挑战签名 → GitHub 用登记公钥验签 → 返回 `Hi greys97!`

**Git 同步流程**：
工作区改文件 → `git add` → 暂存区 → `git commit` → 本地仓库 → `git push` → GitHub 远程仓库

### 4. 带注释命令

```bash
git --version
# 检查 Git 是否安装

git config --global user.name "greys97"
# 设置提交者名字，写入 commit 记录

git config --global user.email "497302822@qq.com"
# 设置提交者邮箱，与 GitHub 账号一致，便于贡献关联

git config --list
# 查看当前全局配置是否生效

ssh-keygen -t ed25519 -C "497302822@qq.com"
# -t ed25519：使用现代推荐签名算法
# -C：公钥末尾注释，不参与认证，写机器名也可以

cat ~/.ssh/id_ed25519.pub
# 查看公钥，复制整行到 GitHub Settings → SSH and GPG keys

ls -l ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub
# 检查权限：私钥应为 600，公钥可为 644

chmod 700 ~/.ssh
# .ssh 目录权限应为 700

chmod 600 ~/.ssh/id_ed25519
# 私钥权限必须严格，否则 SSH 可能忽略该密钥

ssh -T git@github.com
# 测试 SSH 认证；首次输入 yes 写入 known_hosts
# 成功输出：Hi greys97! You've successfully authenticated...

git clone git@github.com:greys97/k8s-learning-notes.git
# 用完整 SSH 地址克隆；SSH 地址必须带 .git 后缀，否则报 repository does not exist

cd k8s-learning-notes
# 进入仓库目录

git remote -v
# 查看远程地址，确认是 SSH 而不是 HTTPS

echo "# K8s 学习笔记" > README.md
# 修改工作区文件，制造一次本地变更

git status
# 查看工作区/暂存区状态，确认哪些文件变化

git add README.md
# 把指定文件加入暂存区

git commit -m "docs: init README"
# 生成本地版本快照，-m 后是提交说明

git push origin main
# 推送到远程 origin 的 main 分支

git push -u origin HEAD
# 若本地分支名不确定，推当前分支到远程同名分支并绑定上游
```

### 5. 今日踩坑与排障

| 现象 | 根因 | 解法 |
|---|---|---|
| `ssh -T` 报 `Permission denied (publickey)` | GitHub 没认出公钥 / 私钥未加载 / 权限过宽 | 检查公钥已完整添加到 GitHub；`ssh-add -l`；`chmod 600`；`ssh -vT` 看是否 `Offering public key` |
| `git clone` 报 `repository does not exist` | SSH 地址少了 `.git` 后缀 | 使用 `git@github.com:greys97/k8s-learning-notes.git` |
| 建仓后首次 push 分支不匹配 | 本地分支名与远程不一致 | `git branch` 确认；用 `git push -u origin HEAD` |

---

## 二、K8s 命令场景恢复 R1：Pod 排障

### 1. 类比与原则

- `kubectl get`：仪表盘，先看**状态**。
- `kubectl describe`：故障码 + Events，看**为什么卡住**。
- `kubectl logs`：应用自己说了什么，看**日志**。
- `--previous`：看上一次崩溃前的“黑匣子”。

**核心原则**：先看状态 → 再看详情 → 再看日志 → 最后才动资源（不要一上来 delete/restart）。

**文字流程图**：
Pod 异常 → `get pods -o wide` 看 STATUS/NODE → `describe pod -n ns` 看 Events/Last State/Conditions → `logs` / `logs --previous` 看应用日志 → Events 过期则 `get events -A --sort-by=.lastTimestamp` → 判断调度/镜像/应用/资源/环境问题 → 再决定修复动作。

### 2. 异常状态对比表

| 状态/现象 | 本质 | 先看什么 | 常见原因 |
|---|---|---|---|
| `Pending` | 未调度或容器未创建 | `describe pod` 的 Events `FailedScheduling` | 资源不足、nodeSelector/affinity/taint、PVC 未绑定 |
| `ImagePullBackOff` / `ErrImagePull` | 镜像拉取失败 | `describe pod` Events | 镜像名/tag 错、私有仓库 `imagePullSecrets`、网络/DNS |
| `CrashLoopBackOff` | 容器启动后反复退出 | `describe pod` 的 Last State/Exit Code + `logs --previous` | 启动命令/配置错、依赖未就绪、探针过激、端口冲突 |
| Running 但 `RESTARTS > 0` | 历史发生过退出/重启 | `Last State` + `logs --previous` + 时间线 | 应用崩溃、OOM、宿主机重启/容器运行时中断 |
| `describe` 里 `Events: <none>` | 事件已过期或近期无事件 | `kubectl get events -A --sort-by=.lastTimestamp` | Event 默认约保留 1 小时 |

### 3. 今日实操复盘（真实集群）

**集群事实**：
- `master`（Ready，control-plane）、`worker`（Ready），K8s v1.28.2。
- `kube-flannel` 在 master/worker 各一个 Pod；`redis-test`、`rabbitmq-test` 调度在 `worker`。
- 结论：不是单节点，是双节点集群，CNI 跨节点通信可用。面试口径改为“master+worker 双节点 Flannel 集群”。

**踩坑 1：NotFound**
```bash
kubectl describe pod middleware
# 错：把 namespace 当成了 Pod 名

kubectl describe pod -n middleware reids-test
# 错：拼写错误 reids-test

kubectl describe pod -n middleware redis-test
# 对：namespace 用 -n，Pod 名在最后，长名字用 Tab 补全
```
**原则**：NotFound 先核对 **资源名 + namespace + 拼写**，不是集群坏了。

**踩坑 2：`kubectl` 子命令能补全，但 Pod/Node 名补不了**
根因：缺 `bash-completion` 或 `kubectl completion bash` 未加载到 `~/.bashrc`。
```bash
dnf install -y bash-completion
# Rocky Linux 9 安装 bash-completion 框架

source /usr/share/bash-completion/bash_completion
# 当前 shell 加载框架

source <(kubectl completion bash)
# 生成并加载 kubectl bash 补全脚本

echo 'source /usr/share/bash-completion/bash_completion' >> ~/.bashrc
echo 'source <(kubectl completion bash)' >> ~/.bashrc
# 持久化，新终端自动生效

source ~/.bashrc
# 立即生效

type _init_completion
# 验证框架已加载，应显示 function

complete -p kubectl
# 验证 kubectl 已注册补全函数

alias k=kubectl
complete -o default -F __start_kubectl k
# 若使用别名 k，需要给 k 也注册补全函数
```

**实操 1：`redis-test`**
```bash
kubectl describe pod -n middleware redis-test
# Restart Count: 3
# Last State: Terminated / Reason: Unknown / Exit Code: 255
# Started: 10/29, Finished: 11/19
# QoS Class: BestEffort（未设置 requests/limits）
# Events: <none>（事件已过期）

kubectl logs -n middleware redis-test
# 当前日志：正常启动，Ready to accept connections tcp

kubectl logs -n middleware redis-test --previous
# 上一次日志：同样正常启动，没有 ERROR；说明历史退出不是应用代码报错
```
**判断**：Exit Code 255 + Reason Unknown + 日志只有正常启动 → 更像**节点/容器运行时中断、虚拟机挂起或重启**，不是 Redis 应用崩溃。
**安全加分点**：日志末尾 `WARNING: Redis does not require authentication...` → 无密码、无网络限制。生产应加 `requirepass`、限制 Service/NetworkPolicy。

**实操 2：`etcd-master`**
```bash
kubectl describe pod -n kube-system etcd-master
# Controlled By: Node/master → 静态 Pod，由 kubelet 读 /etc/kubernetes/manifests/etcd.yaml 管理
# Last State: Terminated / Reason: Unknown / Exit Code: 255
# Started: 10/29, Finished: 12/19 12:13:01
# Requests: cpu 100m, memory 100Mi；QoS: Burstable
# Events: <none>
```
**判断**：与 Redis 同一时间窗口退出，etcd 自身无应用错误日志迹象，倾向宿主机重启/恢复导致 kubelet 重建静态 Pod。**面试高频**：`Controlled By: Node/master` 是静态 Pod 的标志。

**实操 3：事件过期**
```bash
kubectl get events -A --sort-by=.lastTimestamp | tail -30
# No resources found：默认 Event TTL 约 1 小时，11 月/12 月初事件已过期，属正常
```

### 4. 带注释命令汇总

```bash
kubectl get nodes
# 查看节点状态与角色

kubectl get pods -A -o wide
# -A：所有命名空间；-o wide：显示节点/IP，先判断调度还是应用问题

kubectl describe pod -n 命名空间 Pod名
# 重点看 Status、Conditions、Last State、Restart Count、QoS、Events

kubectl logs -n 命名空间 Pod名
# 看当前容器日志

kubectl logs -n 命名空间 Pod名 --previous
# Restart Count > 0 时看上一个崩溃容器日志

kubectl logs -n 命名空间 Pod名 -c 容器名 --previous
# 多容器 Pod 需 -c 指定容器

kubectl get events -A --sort-by=.lastTimestamp | tail -30
# describe 里 Events 过期时，补看最近集群事件

kubectl get pod -n 命名空间 Pod名 -o jsonpath='{.status.qosClass}'
# 查看 QoS Class；BestEffort 表示未设 requests/limits，最易被驱逐
```

---

## 三、今日速查表（可直接复制复习）

```bash
# ===== GitHub / SSH =====
git config --global user.name "greys97"
git config --global user.email "497302822@qq.com"
# 设置 commit 作者身份

ssh-keygen -t ed25519 -C "注释"
# 生成 SSH 密钥对；-C 只是注释

cat ~/.ssh/id_ed25519.pub
# 查看公钥，贴到 GitHub

chmod 700 ~/.ssh && chmod 600 ~/.ssh/id_ed25519
# 修正权限，避免 SSH 忽略私钥

ssh -T git@github.com
# 验证认证；成功显示 Hi greys97!

git clone git@github.com:greys97/k8s-learning-notes.git
# SSH 克隆必须带 .git 后缀

git status
git add README.md
git commit -m "docs: init README"
git push origin main
# 四区域同步核心流程

git push -u origin HEAD
# 分支名不确定时推当前分支并绑定上游

git remote -v
# 检查远程地址是 SSH 还是 HTTPS

# ===== K8s R1 Pod 排障 =====
kubectl get pods -A -o wide
# 先看状态和节点

kubectl describe pod -n 命名空间 Pod名
# 看 Events / Last State / Restart Count / QoS

kubectl logs -n 命名空间 Pod名 --previous
# 看上一次崩溃日志

kubectl get events -A --sort-by=.lastTimestamp | tail -30
# Events 过期时补看

# ===== Tab 补全 =====
dnf install -y bash-completion
source /usr/share/bash-completion/bash_completion
source <(kubectl completion bash)
# 写入 ~/.bashrc 持久化；别名 k 需单独注册补全
```

---

## 四、掌握程度与面试高频（Day 1 汇总）

| 知识点 | 掌握程度 | 面试高频 |
|---|---|---|
| 公钥给平台，私钥留本地，权限 600/700 | **必须脱口而出** | 中 |
| `-C` 只是注释；`git config user.email` 是 commit 作者 | **必须脱口而出** | 中 |
| SSH 认证 = 私钥签名 + 公钥验签 | **必须脱口而出** | 中 |
| 工作区→暂存区→本地仓库→远程仓库 | **必须脱口而出** | 高 |
| `clone → status → add → commit → push` | **必须脱口而出+能独立操作** | 高 |
| SSH clone 地址要带 `.git` | 必须记住 | 中 |
| SSH Key ≠ 云 AK/SK / ACR Token / SA Token | **必须能区分** | 高（云支持岗） |
| Pod 异常先 `get → describe → logs --previous` | **必须脱口而出** | 高 |
| Pending / ImagePull / CrashLoop 分叉 | 理解原理+能口述 | 高 |
| `Restart Count > 0` 看 Last State + Exit Code | **必须脱口而出** | 高 |
| Exit 255/Unknown + 日志正常 → 倾向节点/运行时中断 | 理解原理 | 中 |
| Event 默认约 1h 过期，用 `get events` 补 | 理解原理 | 中 |
| `etcd-master` 是静态 Pod，`Controlled By: Node/master` | **必须脱口而出** | 高 |
| `QoS Class: BestEffort` 无 requests/limits，易被驱逐 | **必须脱口而出** | 高 |
| Redis 无认证无网络限制是安全风险 | 理解原理 | 中高 |
| `bash-completion` + `kubectl completion bash` 才补资源名 | 能独立配置 | 低 |

**面试高频问题**：
1. `ssh -T` 报 `Permission denied (publickey)` 怎么查？
2. `-C` 注释和 `git config user.email` 有什么区别？
3. SSH Key 能不能用于阿里云 API / ACR？为什么？
4. Pod 一直 Pending / ImagePullBackOff / CrashLoopBackOff 分别怎么查？
5. `describe` 里 Events 为空怎么办？
6. `etcd-master` 的 `Controlled By: Node/master` 说明什么？
7. `QoS Class: BestEffort` 意味着什么风险？
8. 你的集群是单节点还是多节点？CNI 是什么？业务 Pod 调度到哪？

**面试口径示例**：
> “我搭的是 master + worker 双节点 K8s v1.28.2 集群，CNI 用 Flannel。排障时先 `get pods -o wide` 看状态和节点，再 `describe` 看 Events、Last State 和 QoS，CrashLoop 用 `logs --previous`；如果 Events 过期，用 `get events --sort-by=.lastTimestamp` 补看。像 redis-test 历史重启是 Exit 255/Unknown、日志正常启动，我判断是节点/运行时中断而非应用报错；同时它 QoS 是 BestEffort，生产应补 requests/limits，并给 Redis 加认证和 NetworkPolicy。”

---

## 五、今日摸鱼练习答案对照

1. `ssh -T` 报 `Permission denied (publickey)` 前 3 个检查点：  
   ① 公钥是否完整加到 GitHub；② `ssh-add -l` 是否加载私钥、权限是否 600/700；③ `ssh -vT` 看有没有 `Offering public key`，remote 是否 SSH。
2. GitHub 新建仓库到 push 核心 5 步：  
   `git clone git@github.com:用户/仓库.git` → 改文件 → `git status` → `git add` → `git commit -m` → `git push origin main`（核心 clone/add/commit/push；status 是检查）。
3. Pod `Pending`：  
   第一条 `kubectl get pods -n ns -o wide`；第二条 `kubectl describe pod Pod名 -n ns`，重点看 `FailedScheduling`。
4. `ImagePullBackOff` 先查两类：  
   镜像名/tag 是否存在或拼写；私有仓库 `imagePullSecrets` 与网络/DNS。
5. `CrashLoopBackOff` 的 `describe` 重点看：  
   `Last State`（Reason/Exit Code）和 `Events`；日志用 `logs --previous`。

---

## 六、Day 1 交付物状态

| 项 | 状态 |
|---|---|
| GitHub SSH 认证 `ssh -T` | ✅ 成功 |
| 仓库 `greys97/k8s-learning-notes` 创建 | ✅ |
| SSH clone（带 `.git`） | ✅ |
| `commit + push` README 更新 | ✅ GitHub 页面已确认 |
| K8s `get → describe → logs --previous` 实跑 | ✅ |
| `redis-test` / `etcd-master` 历史重启判断 | ✅ 完成 |
| `bash-completion` + kubectl Tab 补全 | ⏳ 待你执行验证 |
| 本笔记复制到本地/GitHub | ⏳ 建议今天 push 到 `k8s-learning-notes` |

---

## 七、明日预告（Day 2 · 2026-12-20 周日）

1. **GitHub**：分支 `branch`、切换 `checkout`、合并 `merge`、PR 概念；把今天笔记作为 `day01.md` 提交。
2. **K8s R1 收尾**：受控故障实验
   - `ImagePullBackOff`：故意写不存在 tag；
   - `CrashLoopBackOff`：busybox 立即 `exit 1`；
   - 观察 `describe` / `logs --previous` 并清理。
3. **摸鱼练习答案对照 + 新练习**。

你可以先把这份笔记保存为 `day01.md`，在 `k8s-learning-notes` 里 `add/commit/push` 一次，既复习 Git，又让作品集开始积累。做完补全验证后回我“补全 OK + day01 已 push”，我们就开 Day 2。
