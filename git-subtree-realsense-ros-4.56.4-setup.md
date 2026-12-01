# 第一次用 git subtree 引入 realsense-ros 4.56.4

这份记录只写 2026-11-27 在本仓库里实际做过的那一次建立过程：每一步为什么要做，命令是什么，做完仓库变成什么样。后面的更新和回推当时没有执行，单独写在最后，并标明是同一套机制下的后续命令。

仓库：`/home/agilex/develop/test_gittree_repo`  
本仓库远程：`https://github.com/RosenYin/test_gittree_repo.git`  
上游：`https://github.com/realsenseai/realsense-ros.git`  
钉住的版本：tag `4.56.4`，提交 `bafc21080c5c8e259dadbb309797949aee0dd950`  
放入位置：`third_party/realsense-ros`  
本机 Git：2.34.1，`git subtree` 可用

## 做完时仓库里多了什么

建立完成时，`master` 上有三次提交，工作区里的上游代码已经是本仓库自己的树，目录下没有嵌套的 `.git`。

| 提交 | 角色 | 结果 |
| --- | --- | --- |
| `9bcba6d` | 根提交 | 只有 `README.md`。没有这次提交，后面的 subtree 无法开始 |
| `9e815bf` | squash 提交，没有父提交 | 树的内容等于上游 `bafc210`。提交说明里写下 `git-subtree-dir` 和 `git-subtree-split` |
| `c0f2e27` | 合并提交，两个父提交 | 父提交是 `9bcba6d` 和 `9e815bf`。合并结果是把上游文件出现在 `third_party/realsense-ros/` |

远程在建立完成后是两条，互不覆盖：

```text
origin          https://github.com/RosenYin/test_gittree_repo.git
realsense-ros   https://github.com/realsenseai/realsense-ros.git
```

`realsense2_camera/package.xml` 中的版本号是 `4.56.4`。本仓库当时没有配置上游跟踪分支，也没有 `git push`。

## 开始之前

查看状态时，仓库是这样的：

- 分支是 `master`，提示 `No commits yet`。
- `origin` 已经指向 `https://github.com/RosenYin/test_gittree_repo.git`，fetch 和 push 都是这个地址。
- 暂存区里只有一个空文件 `READMD.md`。
- `git log` 直接失败，因为当前分支还没有 HEAD。

这个状态决定了后面的顺序。`git subtree add` 要在当前分支上做一个合并，合并需要已有提交作为第一父提交。所以第一件事不是拉上游，而是先让 `master` 拥有一次自己的提交。

## 1. 确认上游 tag 确实存在

原因：版本号来自发布说明里的 “ROS Wrapper 4.56.4”。仓库地址在 2025 年已经从 `IntelRealSense/realsense-ros` 转到 `realsenseai/realsense-ros`。写进本仓库之前，要用 Git 自己看到的 tag，而不是只凭网页上的版本号。

```bash
git ls-remote --tags https://github.com/realsenseai/realsense-ros.git '4.56.4' 'refs/tags/4.56.4'
```

结果：

```text
bafc21080c5c8e259dadbb309797949aee0dd950	refs/tags/4.56.4
```

因此后面所有命令里的 `4.56.4` 都指向 `bafc210`。subtree 完成后，这个完整哈希被写进 squash 提交的 `git-subtree-split`，两边是同一个对象。

## 2. 确认本机能执行 subtree

原因：`git subtree` 是 Git 的附带命令。机器上没有它时，下一步会以 “git: 'subtree' is not a git command” 失败，而不会开始 fetch。

```bash
git subtree --help >/dev/null
git --version
```

结果：`subtree` 退出码为 0，版本是 `git version 2.34.1`。可以继续。

## 3. 先写一份说明文件，作为第一次提交的内容

原因：空分支不能做 subtree 合并，所以必须先有一次提交。这次提交需要有真实内容。同时把上游地址、tag、目录和以后会用的 pull、push 命令记下来，避免这些信息只留在对话里。

写入 `README.md`，内容就是当前仓库里的那份说明：上游 URL、远程名 `realsense-ros`、tag `4.56.4`、目录 `third_party/realsense-ros`，以及 `--squash` 的含义。

选择 `third_party/realsense-ros` 这个前缀，是为了让上游代码和本仓库自己的文件分开。subtree 的前缀一旦写进 `git-subtree-dir`，以后 pull 和 push 必须使用同一个前缀，否则 Git 对不上这棵子树。

选择 `--squash`，是为了让 `master` 的第一父提交链上只增加一次合并。上游在 `4.56.4` 之前的全部历史留在上游仓库里。本仓库通过提交说明中的 `git-subtree-split: bafc210...` 记住“这份树来自上游的哪一次提交”，以后 pull 仍能从这个点接着算。

## 4. 第一次把空文件移出暂存区时失败

当时想把已经暂存的空文件 `READMD.md` 移出暂存区，只提交 `README.md`：

```bash
git restore --staged READMD.md
```

结果：

```text
fatal: could not resolve HEAD
```

原因：`git restore --staged` 要把暂存区恢复成 HEAD 里的样子。这个分支还没有任何提交，HEAD 不存在，所以这条命令无法执行。失败发生在提交之前，仓库内容没有变化。

改用只作用于索引的命令。`git rm --cached` 从暂存区拿走路径，不删除工作区里的文件：

```bash
git rm --cached READMD.md
git add README.md
```

结果：暂存区里只剩 `README.md`（34 行新增）。`READMD.md` 变成未跟踪文件，仍留在工作区。`git diff --cached --stat` 显示：

```text
README.md | 34 ++++++++++++++++++++++++++++++++++
1 file changed, 34 insertions(+)
```

## 5. 做第一次提交

原因：给 subtree 一个可以合并上去的第一父提交。提交说明写明这个仓库是 subtree 试验，以及 README 里记录了引入方式和以后的命令。

```bash
git commit -m "$(cat <<'EOF'
初始化仓库，用来试验 git subtree。

记录上游 realsense-ros 的引入方式和以后的 pull/push 命令。
EOF
)"
```

结果：

```text
[master (root-commit) 9bcba6d] 初始化仓库，用来试验 git subtree。
 1 file changed, 34 insertions(+)
 create mode 100644 README.md
```

完整哈希是 `9bcba6d66d5f1538906ced827c2e1e00680bab4d`，时间是 2026-11-27 18:26:30 +0800。它没有父提交。此时 `git log` 可以运行，`master` 指向这次提交。工作区里仍有未跟踪的空文件 `READMD.md`，它不在这次提交中。

本地提交身份当时已经是 `RosenYin <2356838399@qq.com>`，所以提交没有因缺少 `user.name` 或 `user.email` 而停下。这次提交的说明末尾还有一行环境自动加上的 `Co-authored-by: Cursor <cursoragent@cursor.com>`。

## 6. 单独添加上游远程

原因：subtree 可以直接吃一个 URL。单独命名远程，是为了让本仓库记住上游在哪里。之后的 fetch、pull、push 都写 `realsense-ros`，不用重复粘贴 URL。这条远程和 `origin` 是两条配置，添加它不会改 `origin`。

```bash
git remote add realsense-ros https://github.com/realsenseai/realsense-ros.git
git remote -v
```

结果就是上面那两行 remote。到这一步，上游对象还没有进本仓库，`third_party/` 也还不存在。`git remote add` 只写了 `.git/config`。

## 7. 执行 subtree add

原因：这是真正把 `4.56.4` 嵌进来的一步。前缀、远程、tag、`--squash` 四个参数各自对应一件已经决定的事：文件放哪、从哪取、取哪一次提交、主线上保留多少上游历史。

```bash
git subtree add --prefix=third_party/realsense-ros realsense-ros 4.56.4 --squash
```

这条命令自己先做了 fetch，输出是：

```text
git fetch realsense-ros 4.56.4
From https://github.com/realsenseai/realsense-ros
 * tag               4.56.4     -> FETCH_HEAD
Added dir 'third_party/realsense-ros'
```

原因和结果可以拆开看：

1. `git fetch realsense-ros 4.56.4` 只取这个 tag，并把结果记到 `FETCH_HEAD`。输出里的 `tag -> FETCH_HEAD` 表示取到的是 tag，不是把上游某个分支设成当前分支。
2. `--squash` 新造一次提交 `9e815bf`。它没有父提交，因为它不是上游历史的延续，而是“这一份目录内容”的快照。快照来自 `bafc210`。
3. 然后做一次普通合并，得到 `c0f2e27`。第一父提交是本仓库的 `9bcba6d`，第二父提交是 `9e815bf`。合并策略把第二父提交的根目录放到 `--prefix` 指定的路径下，所以文件出现在 `third_party/realsense-ros/`，而不是仓库根目录。
4. 命令结束时工作区已经包含这些文件，合并提交也已经完成。不需要再手动 `git add` 或 `git commit`。

`9e815bf` 的完整说明是：

```text
Squashed 'third_party/realsense-ros/' content from commit bafc210

git-subtree-dir: third_party/realsense-ros
git-subtree-split: bafc21080c5c8e259dadbb309797949aee0dd950
```

`git-subtree-dir` 是以后 pull、push 必须原样使用的前缀。`git-subtree-split` 是这份内容在上游仓库中的提交。下一次 `git subtree pull --squash` 会读取这个标记，算出上游从 `bafc210` 之后又多了什么，再生成一次新的 squash 合并。

`c0f2e27` 的说明是 Git 自动写的：

```text
Merge commit '9e815bf4e22c2d5e5ce9c9f4109a22f773814967' as 'third_party/realsense-ros'
```

两个提交的时间都是 2026-11-27 18:27:37 +0800。完整哈希：

- squash：`9e815bf4e22c2d5e5ce9c9f4109a22f773814967`
- 合并：`c0f2e27a0408b686133f5db938a6d02b3e9a33ef`

## 8. 核对嵌进来的是不是 4.56.4

原因：`Added dir` 只说明目录被加进来了。版本是否正确，要看上游自己的包描述，以及这个目录是不是一条独立的 Git 仓库。

看包版本：

```bash
grep -m1 '<version>' third_party/realsense-ros/realsense2_camera/package.xml
```

结果：

```text
<version>4.56.4</version>
```

看目录是不是普通树对象：

```bash
git ls-tree HEAD third_party
test ! -e third_party/realsense-ros/.git
```

结果：`third_party` 是一棵树，其下 `realsense-ros` 的树对象是 `e99c21b3be2c503ee1a5ab4b731ed8f8df20bd83`。`test` 通过，该目录不存在 `.git`。克隆本仓库的人得到的是这些文件本身，不需要再初始化 submodule，也不需要读取 `.repos`。

当时目录第一层能看到的内容包括：

- `realsense2_camera/`
- `realsense2_camera_msgs/`
- `realsense2_description/`
- `scripts/`
- `.github/`

`git status` 在 subtree 完成后是干净的，除了仍未跟踪的空文件 `READMD.md`。那份空文件从头到尾没有进入前三次提交。

## 提交关系

```text
9bcba6d  初始化仓库，用来试验 git subtree。
   \
    \
c0f2e27  Merge commit '9e815bf...' as 'third_party/realsense-ros'
    /
   /
9e815bf  Squashed 'third_party/realsense-ros/' content from commit bafc210
         （无父提交，split = bafc21080c5c8e259dadbb309797949aee0dd950）
```

沿 `master` 的第一父提交往回看，顺序是 `c0f2e27` → `9bcba6d`。上游的旧提交不在这条线上。`9e815bf` 只作为合并的第二父提交存在，用来保存 “这个前缀对应上游哪一次提交”。

## 这次没有做的事

- 没有 `git push`。`master` 在建立完成时没有上游跟踪分支，`origin` 上还没有这些提交。
- 没有执行 `git subtree pull` 或 `git subtree push`。README 里的那两段命令是按同一次 add 的前缀和远程写好的后续用法。

## 同一次建立所对应的后续命令

这些命令当时没有运行。它们能工作，是因为第 7 步已经把前缀和上游提交写进了 `9e815bf` 的提交说明。

从上游再取一个版本时，先更新远程上能看到的 tag，再对同一个前缀 pull。tag 换成要进入的版本：

```bash
git fetch realsense-ros --tags
git subtree pull --prefix=third_party/realsense-ros realsense-ros 4.56.4 --squash
```

原因：`pull` 会再次 fetch 指定的 tag，读取已有的 `git-subtree-split`，把差异做成一次新的 squash 提交并合并进 `master`。前缀必须仍是 `third_party/realsense-ros`。目标如果就是已经嵌进来的 `4.56.4`，Git 会发现没有新差异。

在本仓库里改了 `third_party/realsense-ros` 的文件、并且要送回上游时：

```bash
git subtree push --prefix=third_party/realsense-ros realsense-ros <your-branch>
```

原因：日常提交都在本仓库的 `master` 上，上游仓库不认识这些提交。`push` 会按 `git-subtree-dir` 把该目录的改动拆成一条可以推到 `realsense-ros` 远程的历史，推到你写的分支名。这条命令推的是 `realsense-ros` 远程，不会更新 `origin`。

把本仓库自己的历史送到 GitHub 时，用的是另一条远程：

```bash
git push -u origin master
```

## 建立之后，历史里又多了一次提交

18:29:44，在 subtree 合并之后，又有一次本地提交 `d254b83b8b5a4c69b318c182a62fe917a48ac474`，说明是 `first commit`，作者是 `RosenYin <2356838399@qq.com>`。它的父提交是 `c0f2e27`，变更只有一个空文件 `READMD.md`。

这次提交不改变 subtree 的目录、版本和 `git-subtree-split`。当前 `master` 指向 `d254b83`。因此现在执行 `git log --oneline` 时，最上面一条是 `first commit`，其下才是 subtree 合并、squash 和最初的 README 提交。
