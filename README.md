# test_gittree_repo

用来试验 git subtree：把上游仓库的某个版本嵌进本仓库，克隆本仓库时不需要再初始化 submodule，上游仓库本身仍然独立。

## 当前引入

| 项 | 值 |
| --- | --- |
| 上游 | https://github.com/realsenseai/realsense-ros.git |
| 远程名 | `realsense-ros` |
| 版本 | tag `4.56.4`（`bafc21080c5c8e259dadbb309797949aee0dd950`） |
| 目录 | `third_party/realsense-ros` |
| 方式 | `git subtree add --squash` |

`--squash` 把该版本收成一次提交，不把上游全部历史铺进本仓库的主线。文件在本仓库里，之后 `clone` 这一份即可编译使用，不依赖 `git submodule update`。

## 以后从上游更新

先看上游有哪些 tag，再拉进同一个前缀。换版本时把 tag 换成目标版本：

```bash
git fetch realsense-ros --tags
git subtree pull --prefix=third_party/realsense-ros realsense-ros 4.56.4 --squash
```

## 把本仓库里的改动推回上游

subtree 不会自动推送。需要时再拆出去：

```bash
git subtree push --prefix=third_party/realsense-ros realsense-ros <your-branch>
```

本仓库的 `origin` 仍然只跟踪 `test_gittree_repo`，和 `realsense-ros` 这个上游远程互不影响。
