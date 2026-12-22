y 2 完整学习笔记（2026-12-22）

**主题**：GitHub 分支/PR 完整工作流 + K8s R1 受控故障实验（Pending / ImagePullBackOff / CrashLoopBackOff）
**环境校准**：master + worker 双节点集群（Rocky Linux 9.3，K8s v1.28.2，Flannel CNI，master `192.168.192.130`，worker `192.168.192.131`）；国内环境需使用镜像加速源（如 `docker.m.daocloud.io`）或本地缓存镜像。
**当日插曲与排障**：VMware 异常关机残留 `.lck` 锁文件导致 master 无法启动 → 结束残留进程并删除 `E:\k8s\RL9\master` 下 `*.lck` 后恢复 → 与 Day 1 看到的 `etcd-master` / `redis-test` 历史 `Exit 255 / Reason Unknown` 对应，属宿主机/虚拟机中断后 kubelet 重建容器，非应用报错。
**学习节奏**：2026-12-19 起；工作日 2–2.5h，周末 3–4h，节假日 4–6h；春节 2/6–2/21 低强度维护；主面试窗口 2027/3/16–4/30。

---

## 一、GitHub 分支、PR 与同步工作流

### 1. 核心类比：分支与暂存区不是普通文件夹

- **工作区**：桌上的稿子，`ls` 能看到。
- **暂存区**：`.git/index` 索引文件，相当于“本次要提交的清单”，`ls` 看不到；`git add` 不会把文件从工作区搬走。
- **分支**：本质是“指向某次提交的指针/书签”，存在 `.git/refs/heads/` 里，不是目录，`ls` 看不到。
- **本地仓库**：`.git/objects` 里的历史快照。
- **远程仓库（origin）**：GitHub 云端副本。
- **PR（Pull Request）**：合并申请单，用于审查、CI 门禁、审计记录，保护 `main` 主干。
- **Merge**：把分支变更正式合入远程 `main`。
- **pull**：合并后把远程 `main` 同步回本地；不是用来替代合并。

**文字流程图**：

```text
main → git checkout -b docs/day01-notes → 修改 day01.md
→ git add → 暂存区(.git/index) → git commit -m "..." → 本地提交
→ git push -u origin docs/day01-notes → 远程分支
→ GitHub 网页 Create PR → Merge pull request → 远程 main 更新
→ 本地 git checkout main → git pull origin main → 本地工作区出现 day01.md
→ git branch -d docs/day01-notes → 清理已合并本地分支
```

### 2. 关键概念对比表

#### 四区域对比

| 区域 | 位置 | 是否普通目录 | 查看方式 | 作用 |
|---|---|---|---|---|
| 工作区 | 仓库目录 | 是 | `ls` / `cat` | 实际编辑文件 |
| 暂存区 | `.git/index` | 否 | `git status` / `git diff --cached` | 挑选下次提交内容 |
| 本地仓库 | `.git/objects` | 否 | `git log` / `git show` | 历史快照 |
| 远程仓库 | GitHub | 否 | 网页 / `git remote -v` | 云端备份与协作 |

#### push / PR Merge / pull 区别

| 动作 | 作用 | 解决什么问题 | 不是干什么 |
|---|---|---|---|
| `git push` 分支 | 草稿分支上传 GitHub | 远程可见、可提 PR | 不等于进入 main |
| PR + Merge | 审查、门禁后并入 `origin/main` | 保护主干、留审计、触发 CI/CD | 不是单纯为了“方便 pull” |
| `git pull origin main` | 同步远程已合并结果到本地 | 本地工作区跟上线 | 不负责合并 |

#### `commit -m` 说明的作用

| 作用 | 说明 |
|---|---|
| 历史记录 | `git log` 看清每次改动目的 |
| 排障/回滚 | 知道该回滚哪个提交 |
| PR/Code Review | 理解变更意图 |
| CI/CD 分类 | 如 `docs:` / `fix:` / `feat:` 约定式提交，便于流水线判断和生成变更记录 |
| 元数据 | 是提交对象的一部分，不是代码运行内容 |

### 3. 带注释命令

```bash
cd ~/k8s-learning-notes
# 进入 Git 仓库目录；不在仓库内执行 git 会报 not a git repository

git status
# 看当前分支、是否与 origin/main 同步、工作区是否干净

git branch
# 查看本地分支，* 表示当前所在分支

git checkout -b docs/day01-notes
# 创建并切换到新分支，不影响 main

vim day01.md
# 编辑/创建笔记文件；私钥、Token、密码绝不入库

git status
# 应看到 Untracked files: day01.md

git add day01.md
# 把文件登记进暂存区，工作区文件仍在

git commit -m "docs: add day01 notes"
# 生成本地提交快照，-m 后是提交说明

git push -u origin docs/day01-notes
# 推送新分支到 GitHub 并绑定上游，后续可直接 git push

# GitHub 网页：Compare & pull request → Create pull request → Merge pull request

git checkout main
# 切回主分支；合并前 pull 不会拿到 day01.md

git pull origin main
# 拉取远程已合并的 main 内容到本地

ls -la
# 确认 day01.md 和隐藏的 .git 都在

git log --oneline -3
# 查看最近提交和合并记录

git branch -d docs/day01-notes
# 删除已合并的本地分支；若警告 not yet merged to HEAD，说明 PR 未 merge 或 main 未 pull
```

### 4. 今日排错记录

| 现象 | 根因 | 处理 |
|---|---|---|
| `fatal: not a git repository` | 终端重启后回到 `/root`，不在仓库目录 | `cd ~/k8s-learning-notes` 后执行 git 命令 |
| PR 未合并时 `git pull origin main` 显示 `Already up to date` | 远程 main 没变，`day01.md` 只在远程分支 | 去 GitHub 网页 Merge PR 后再 `git pull` |
| `git branch -d` 警告 `not yet merged to HEAD` | 本地 main 尚未 pull 合并结果 | 合并 PR → 切 main → pull 后再删分支 |
| 分支/暂存区 `ls` 看不到 | 它们是指针/索引，不是普通文件夹 | 用 `git branch`、`git status` 查看 |

### 5. 速查表

```bash
git checkout -b 分支名
# 创建并切换分支

git push -u origin 分支名
# 推送新分支并绑定上游

git checkout main
git pull origin main
# 合并后同步本地 main

git branch -d 分支名
# 删除已合并本地分支

git status
# 看分支、同步状态、工作区变化

git log --oneline -3
# 看最近提交与合并
```

---

## 二、环境与工具修复

### 1. VMware `.lck` 锁盘问题

**现象**：`另一个程序已锁定文件的一部分，进程无法访问`，打不开 `master-000001.vmdk`。

**根因**：上次异常关机/挂起，VMware 保护磁盘的 `.lck` 锁文件未清理。

**处理流程**：

```text
任务管理器查 vmware-vmx.exe（有则结束，vmnat/vmnetdhcp 等不用关）
→ 进入 E:\k8s\RL9\master，开启显示隐藏项目
→ 删除 *.lck 文件/文件夹（不要删 .vmdk/.vmx）
→ 若仍报错用资源监视器 resmon 查句柄或重启 Windows
→ 启动 VM，弹“获取所有权”则点获取
```

**预防**：优先 `shutdown -h now` 或 VMware 正常关机，避免强制断电。

### 2. kubectl 资源名 Tab 补全失效

**现象**：`kubectl` 子命令能补全，但 Pod/Node 名补不了。
**根因**：缺 `bash-completion` 或 `kubectl completion bash` 未加载。

```bash
dnf install -y bash-completion
# Rocky Linux 安装 bash-completion 框架

source /usr/share/bash-completion/bash_completion
# 当前 shell 加载框架

source <(kubectl completion bash)
# 加载 kubectl bash 补全脚本

echo 'source /usr/share/bash-completion/bash_completion' >> ~/.bashrc
echo 'source <(kubectl completion bash)' >> ~/.bashrc
# 持久化到新终端

source ~/.bashrc
# 立即生效

type _init_completion
# 验证框架已加载，应显示 function

complete -p kubectl
# 验证 kubectl 已注册补全

alias k=kubectl
complete -o default -F __start_kubectl k
# 若使用别名 k，需单独注册补全
```

### 3. Vim 写 YAML 缩进问题与 `~/.vimrc` 重建

**问题**：Vim 自动缩进导致顶层 `apiVersion/kind/metadata` 被自动加空格，子字段对齐错乱。
**原则**：YAML 靠缩进表达层级，禁止 Tab，通常 2 空格。

一键重建 `~/.vimrc`（避免在 vim 里误删）：

```bash
cat > ~/.vimrc <<'EOF'
" 显示行号，排障定位方便
set number

" 用空格代替 Tab，YAML 严禁 Tab
set expandtab

" Tab 与自动缩进均为 2 空格
set tabstop=2
set shiftwidth=2
set softtabstop=2

" 关闭自动缩进，避免顶层字段自动带空格
set noautoindent
set nosmartindent
set nocindent

" 对 YAML 文件强制 2 空格缩进且关闭自动缩进
autocmd FileType yaml setlocal ts=2 sts=2 sw=2 expandtab noautoindent nocindent
EOF
# 用 heredoc 覆盖写入 ~/.vimrc
```

当前会话临时关闭自动缩进：

```vim
:set noautoindent
:set nosmartindent
```

插入模式缩进调整：`Ctrl+d` 左移，`Ctrl+t` 右移。  
更稳方案：实验 YAML 用 `cat <<'EOF'` 直接生成，写完先 `kubectl apply --dry-run=client -f xxx.yaml` 校验。

---

## 三、K8s R1 受控故障实验与排障链

### 1. 核心原则与文字流程

**原则**：先看状态 → 看详情 → 看日志 → 记录 → 清理；不要一上来 delete/restart。

```text
Pod 异常 → kubectl get pods -A -o wide 看 STATUS/NODE
→ kubectl describe pod -n ns Pod名 看 Events/Last State/Exit Code/QoS
→ kubectl logs -n ns Pod名（--previous）看应用日志
→ Events 过期则 kubectl get events -A --sort-by=.lastTimestamp
→ 判断阶段：调度(Pending) / 拉镜像(ImagePull) / 启动后退出(CrashLoop)
→ 修复或清理
```

### 2. 重要命令细节：少 `-A` 的误会

```bash
kubectl get pods
# 默认只查当前 namespace（default）；default 没有 Pod 会显示 No resources found

kubectl get pods -n middleware
# 查指定命名空间

kubectl get pods -A -o wide
# 查所有命名空间与节点/IP，巡检和找不到 Pod 时使用
```

### 3. R1 三阶段对比表（面试必背）

| 状态 | 卡在哪一阶段 | 第一条命令 | 核心看什么 | 典型原因 |
|---|---|---|---|---|
| `Pending` | 调度 / 存储 / 容器创建前 | `get pods -o wide` → `describe pod` | `Events: FailedScheduling`、PVC、资源、nodeSelector/taint | 资源不足、标签/污点不匹配、PVC 未绑定 |
| `ImagePullBackOff` | 调度成功，拉镜像失败 | `describe pod` 看 Events | `connection refused` / `401/403` / `manifest unknown` | 网络/DNS、认证权限/仓库策略、镜像名/tag 错 |
| `CrashLoopBackOff` | 镜像已拉，容器启动后反复退出 | `describe pod` 看 Last State/Exit Code → `logs --previous` | Exit Code、上次日志、BackOff Event | 命令/配置错、依赖失败、探针过激、OOM/被杀、环境中断 |

### 4. 实验 1：`ImagePullBackOff` —— 网络拒绝 vs 403

#### 实验 1A：镜像名漏冒号 + Docker Hub 直连被拒

```bash
cat > ~/k8s-labs/day02/bad-image.yaml <<'EOF'
apiVersion: v1                 # Pod 属于核心 API 组
kind: Pod                      # 资源类型是 Pod
metadata:
  name: bad-image              # Pod 名称
  namespace: default           # 放在 default 命名空间
spec:
  containers:
  - name: app                  # 容器名
    image: nginx:not-exist-tag # 实际手误写成了 nginx-tag，被解析为 nginx-tag:latest
EOF
# 生成故障 Pod YAML

kubectl apply -f ~/k8s-labs/day02/bad-image.yaml
# 创建 Pod

kubectl get pod bad-image -n default -o wide
# 先看状态：ErrImagePull / ImagePullBackOff

kubectl describe pod bad-image -n default
# 看 Events
```

**实际抓到的关键 Events**：

```text
Successfully assigned default/bad-image to worker
Failed to pull image "nginx-tag":
  docker.io/library/nginx-tag:latest ... dial tcp 174.36.196.242:443: connect: connection refused
Error: ErrImagePull
Back-off pulling image
Error: ImagePullBackOff
```

**结论**：同时踩了两个点——镜像名漏冒号被补成 `:latest`；国内环境直连 Docker Hub 被拒。

```bash
kubectl delete pod bad-image -n default
# 清理实验 Pod
```

#### 实验 1B：使用加速源 + 不存在的 tag 返回 403

```bash
cat > ~/k8s-labs/day02/bad-image-tag.yaml <<'EOF'
apiVersion: v1                 # 核心 API
kind: Pod                      # 资源类型
metadata:
  name: bad-image-tag          # Pod 名称
  namespace: default           # default 命名空间
spec:
  containers:
  - name: app                  # 容器名
    image: docker.m.daocloud.io/library/nginx:not-exist-tag
    # 可达加速源 + 不存在 tag，观察应用层返回
EOF

kubectl apply -f ~/k8s-labs/day02/bad-image-tag.yaml
# 创建

kubectl get pod bad-image-tag -n default -o wide
# 看状态

kubectl describe pod bad-image-tag -n default
# 看 Events
```

**实际抓到的关键 Events**：

```text
Successfully assigned default/bad-image-tag to worker
Pulling image "docker.m.daocloud.io/library/nginx:not-exist-tag"
Failed to pull image ... HEAD request to https://docker.m.daocloud.io/v2/library/nginx/manifests/not-exist-tag: 403 Forbidden
Error: ErrImagePull
Back-off pulling image
Error: ImagePullBackOff
```

**结论**：DNS/TCP 已通，HTTP 请求到达仓库但被 403 拒绝；加速源对不存在 tag/匿名拉取策略可能返回 403，不一定是 404。

```bash
kubectl delete pod bad-image-tag -n default
# 清理
```

#### ImagePullBackOff 三类原因对比

| 类型 | Events 关键词 | 先查什么 |
|---|---|---|
| 网络/DNS/仓库不可达 | `connection refused`、`i/o timeout`、`no such host` | 节点到仓库网络、DNS、代理、加速源 |
| 认证/权限/仓库限制 | `401 Unauthorized`、`403 Forbidden`、`pull access denied` | `imagePullSecrets`、仓库权限、镜像源策略 |
| 镜像名/tag 不存在 | `manifest unknown`、`not found`、`404`（也可能返回 403） | 镜像字段拼写、tag、仓库路径 |

---

### 5. 实验 2：`CrashLoopBackOff`

#### YAML 与命令（使用本地已有镜像排除网络干扰）

```bash
cat > ~/k8s-labs/day02/crash-demo.yaml <<'EOF'
apiVersion: v1                 # 核心 API
kind: Pod                      # 资源类型
metadata:
  name: crash-demo             # Pod 名称
  namespace: default           # default 命名空间
spec:
  containers:
  - name: app                  # 容器名
    image: docker.m.daocloud.io/library/redis:alpine
    # 使用 worker 本地已缓存镜像，避免再次卡拉镜像
    imagePullPolicy: IfNotPresent
    # 本地有镜像就不拉取
    command: ["sh", "-c", "echo start-failed; exit 1"]
    # sh -c 执行字符串命令；echo 输出日志；exit 1 主动以错误码 1 退出
EOF
# 生成启动即退出的故障 Pod

kubectl apply -f ~/k8s-labs/day02/crash-demo.yaml
# 创建 Pod

kubectl get pods -w
# 实时观察状态在 Error ↔ CrashLoopBackOff 间切换，RESTARTS 增加

kubectl describe pod crash-demo -n default
# 看 Node、Image、Command、State/Last State、Exit Code、Restart Count、QoS、Events

kubectl logs crash-demo -n default --previous
# 看上一次已终止容器的标准输出
```

#### 实际观察结果

```text
kubectl get pods -w:
crash-demo 0/1 Error 1 (12s ago)
crash-demo 0/1 CrashLoopBackOff 1
crash-demo 0/1 Error 2

describe:
Node: worker/192.168.192.131
Image: docker.m.daocloud.io/library/redis:alpine
Command: sh -c echo start-failed; exit 1
State: Terminated / Reason: Error / Exit Code: 1
Last State: Terminated / Reason: Error / Exit Code: 1
Ready: False
Restart Count: 2
QoS Class: BestEffort
Events:
  Scheduled
  Pulled Container image ... already present on machine
  Created container app
  Started container app
  Warning BackOff Back-off restarting failed container app

kubectl logs crash-demo -n default --previous:
start-failed
```

#### 过程理解（文字流程图）

```text
apply → 调度到 worker → 镜像本地已有（不拉取）
→ 创建容器 → 执行 echo start-failed; exit 1
→ 主进程退出（Exit Code 1）→ kubelet 记录 Last State/Error
→ 默认 restartPolicy: Always → 自动重启 → 又退出
→ 指数退避 BackOff → 状态 CrashLoopBackOff，RESTARTS 增加
```

**类比**：容器主进程是心脏；`exit 1` 是自己停跳；`restartPolicy: Always` 是自动除颤；`BackOff` 是除颤间隔越来越长。

#### CrashLoopBackOff 两大原因对比

| 类型 | 表现 | 典型原因 | 怎么区分 |
|---|---|---|---|
| 进程自己退出 | Exit Code 1 / 2 / 126 / 127；`logs --previous` 有应用报错 | 启动命令错、配置/环境变量缺失、依赖连不上、应用 panic、端口冲突 | 看 `logs --previous` 和 Exit Code |
| 被外部杀掉 | Exit Code 137（常见 OOMKilled/SIGKILL）、255/Unknown | 内存超 limit、liveness 探针失败、节点/运行时中断 | 看 `describe` 的 Last State、Reason、OOMKilled、Events |

#### Exit Code 常见含义

| Exit Code | 常见含义 | 先查什么 |
|---|---|---|
| `0` | 正常退出 | 若默认 Always 却反复退出，说明命令本不该结束 |
| `1` | 应用/命令错误退出 | `logs --previous` 看应用报错 |
| `126` | 命令不可执行 | 权限、shebang、文件权限 |
| `127` | 命令找不到 | command/args 写错、镜像里无该二进制 |
| `137` | 128+9 SIGKILL | 先怀疑 OOMKilled，看内存 limit、Last State |
| `143` | 128+15 SIGTERM | 被终止，如驱逐/滚动更新/主动 kill |
| `255` / Unknown | 环境/运行时异常中断 | 日志正常时考虑节点重启、运行时中断，不直接归因应用 |

#### 与 Day 1 `redis-test` 对照

| 对比项 | Day1 `redis-test` | Day2 `crash-demo` |
|---|---|---|
| Restart Count | 3 | 实验后持续增加 |
| Last State | Terminated / Unknown / Exit 255 | Terminated / Error / Exit 1 |
| `logs --previous` | 正常启动日志，无 ERROR | 明确输出 `start-failed` |
| 判断 | 更像节点/运行时中断、环境重启 | 命令主动退出，根因明确 |

#### 清理实验

```bash
kubectl delete pod crash-demo -n default
# 删除故障 Pod，避免持续 BackOff 刷日志/占资源

kubectl delete pod bad-image bad-image-tag -n default --ignore-not-found
# 清理其他实验 Pod；不存在不报错

kubectl get pods -n default
# 确认无残留
```

---

## 四、Day 2 全量速查表

```bash
# ===== Git 分支 / PR =====
git checkout -b docs/day01-notes
# 创建并切换功能分支

git add day01.md
git commit -m "docs: add day01 notes"
git push -u origin docs/day01-notes
# 推新分支并绑定上游

# GitHub 网页：Create pull request → Merge pull request

git checkout main
git pull origin main
# 合并后同步本地 main

git branch -d docs/day01-notes
# 删除已合并本地分支

git status
git log --oneline -3
# 看同步状态与最近提交

# ===== kubectl 基础与补全 =====
kubectl get pods
# 默认只看 default

kubectl get pods -A -o wide
# 看所有命名空间与节点/IP

dnf install -y bash-completion
source /usr/share/bash-completion/bash_completion
source <(kubectl completion bash)
# 配置 kubectl Tab 补全并写入 ~/.bashrc

kubectl apply -f xxx.yaml --dry-run=client
# 校验 YAML 语法，不真正创建

# ===== K8s R1 故障排查 =====
kubectl get pod Pod名 -n default -o wide
# 看状态和节点

kubectl get pods -w
# 实时观察状态变化

kubectl describe pod Pod名 -n default
# 看 Events / Last State / Exit Code / QoS

kubectl logs Pod名 -n default --previous
# CrashLoopBackOff 看上一次崩溃日志

kubectl get events -A --sort-by=.lastTimestamp | tail -30
# describe 里 Events 过期时补看

kubectl delete pod Pod名 -n default
# 实验后清理
```

---

## 五、掌握程度与面试高频（Day 2 汇总）

| 知识点 | 掌握程度 | 面试高频 |
|---|---|---|
| 分支是指向提交的指针，暂存区是 `.git/index`，`ls` 看不到 | **必须脱口而出** | 中 |
| `add` 不移动工作区文件，只是登记快照 | **必须脱口而出** | 中 |
| `commit -m` 是提交元数据，用于回溯/回滚/CI | 理解原理+能举例 | 中 |
| PR/Merge 是主干门禁与审计，不是“方便 pull” | **必须脱口而出** | 中高 |
| `pull` 是合并后同步本地；合并前 pull 会 `Already up to date` | **必须脱口而出** | 中高 |
| `get pods` 默认只查 default，巡检用 `-A` | **必须脱口而出** | 中高 |
| `ImagePullBackOff` 区分网络拒绝/401与403权限策略/tag不存在 | **必须脱口而出** | **高** |
| `CrashLoopBackOff` 先 Last State/Exit Code 再 `logs --previous` | **必须脱口而出** | **高** |
| CrashLoop 既可能主动退出，也可能被外部杀掉 | **必须脱口而出** | **高** |
| Exit 1 / 127 / 137 / 255 常见含义 | 理解原理+能举场景 | 中高 |
| Pod Status Running 但 READY 0/1 不代表就绪 | **必须脱口而出** | 高 |
| BackOff 是退避重启，不是永久失败 | 理解原理 | 中 |
| YAML 禁用 Tab，先 `--dry-run=client` 校验 | **必须脱口而出** | 中高 |
| 故障实验后必须清理资源 | 操作规范 | 中 |
| 私钥/Token/密码不入 Git | **必须脱口而出** | 高 |

### 面试高频问题

1. 分支和暂存区为什么 `ls` 看不到？分别存在哪？
2. `git add` 后文件去哪了？`commit -m` 说明有什么用？
3. PR Merge 后本地为什么还要 `git pull`？合并前 pull 为什么会 `Already up to date`？
4. `kubectl get pods` 看不到业务 Pod，可能是什么原因？
5. `ImagePullBackOff` 怎么排查？`connection refused`、`403`、`manifest unknown` 分别说明什么？
6. `CrashLoopBackOff` 怎么定位？`logs` 和 `logs --previous` 区别？
7. Exit Code 1、137、255 分别可能代表什么？
8. Pod 状态 Running 但 READY 0/1 是什么意思？
9. 故障实验如何避免影响环境、如何清理？

### 面试口径示例

> “日常改配置/文档我会开功能分支，`add + commit + push` 后提 PR，合并进 `main` 再本地 `pull` 同步。分支本质是提交指针，暂存区是 `.git/index`，都不是普通目录。K8s 排障我按阶段分：先 `get pods -A -o wide`；Pending 看 `FailedScheduling`；ImagePullBackOff 看 Events 区分网络拒绝、401/403 权限策略和镜像 tag；CrashLoopBackOff 说明容器启动过又退出，我看 Last State、Exit Code 和 `logs --previous`。Exit 1 多是命令/配置错，137 要考虑 OOMKilled，255/Unknown 且日志正常要考虑节点或运行时中断。实验完我会删掉故障 Pod。”

---

## 六、Day 2 摸鱼练习与参考答案

1. **写出创建分支、提交、推送、开 PR、合并后更新本地 main 的命令序列。**  
   `git checkout -b docs/xxx` → 改文件 → `git add` → `git commit -m` → `git push -u origin docs/xxx` → GitHub 网页 Create PR → Merge → `git checkout main` → `git pull origin main`。

2. **PR 合并后本地文件还是旧内容，第一条命令是什么？为什么？**  
   先确认并切回 `main`：`git checkout main`，再 `git pull origin main`；因为合并只更新远程 `origin/main`，本地还没同步。

3. **`ImagePullBackOff` 在 `describe` 里重点看哪类信息？先查哪两类原因？**  
   看 Events。先分网络/DNS/仓库不可达（connection refused/timeout）与认证/权限/仓库策略（401/403/pull access denied），再看镜像名/tag（manifest unknown/404，部分源可能返回 403）。

4. **`CrashLoopBackOff` 中 `logs` 和 `logs --previous` 区别？**  
   `logs` 看当前/最近容器；`--previous` 看上一个已终止容器。退避等待时当前容器可能无新日志，`--previous` 才能看到上次崩溃输出。

5. **为什么故障实验 Pod 用完必须删？不删有什么风险？**  
   避免持续 CrashLoop 刷日志/占资源、干扰后续实验与监控告警、保持环境干净。

6. **分支和暂存区为什么 `ls` 看不到？分别存在哪里？**  
   分支是 `.git/refs/heads/` 里的提交指针；暂存区是 `.git/index` 索引文件；都不是普通文件夹。

7. **`kubectl get pods` 显示 default 无资源但业务在跑，最可能是什么原因？怎么查？**  
   默认只查 default 命名空间；用 `-n middleware` 或 `-A` 查。

---

## 七、Day 2 交付物验收

| 项 | 状态 |
|---|---|
| GitHub 分支 → PR #1 → Merge → 本地 `main` pull 同步 `day01.md` | ✅ 截图确认 |
| 理解分支/暂存区非普通目录、`commit -m` 作用、PR 与 pull 区别 | ✅ 已厘清 |
| VMware `.lck` 锁盘恢复 | ✅ 已解决并复盘 |
| `bash-completion` + kubectl Tab 补全 | ✅ 已配置 |
| Vim YAML 缩进配置/heredoc 重建 `~/.vimrc` | ✅ 已处理 |
| `bad-image` 抓到 `connection refused` 与漏冒号 | ✅ |
| `bad-image-tag` 抓到 `403 Forbidden` | ✅ |
| `crash-demo` 抓到 `CrashLoopBackOff / Exit 1 / start-failed` | ✅ |
| 故障 Pod 清理 | ⏳ 执行 delete 并确认 default 无残留 |
| `day02.md` 提交到 GitHub | ⏳ 建议保存本笔记后走一次短分支/PR 提交 |

---

## 八、下一步预告（Day 3）

1. 将本笔记保存为 `day02.md`，用短分支/PR 提交到 `k8s-learning-notes`（练熟 Git 工作流）。
2. 阿里云入门第一课：**阿里云账号/控制台/RAM 入门 + 与 K8s RBAC 对比**（目标岗位核心语言）。
3. 摸鱼练习换新题：RAM Policy vs K8s Role/Binding、云产品排障入口匹配。
4. 继续 R1 扩展：`Pending` 受控实验（nodeSelector 不匹配触发 `FailedScheduling`）可放周末补。
