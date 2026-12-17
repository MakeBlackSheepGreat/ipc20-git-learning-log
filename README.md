# IPC20 Git 学习日志练习仓库

这是 IPC20 信息入班作业 T5 的个人公开练习仓库，只包含 Git/GitHub 基础操作练习。

## 三条练习目标

1. 在工作区修改文件，用 git add 暂存，用 git commit 在本地生成提交快照。
2. 把本地 main 推送到 GitHub 个人测试仓库，并用第二个克隆真实执行 clone、commit、push 与 pull。
3. 在分叉历史中复现 non-fast-forward 拒绝与合并冲突，解决后推送并核对远端提交。

## 来自 peer-clone 的更新

第二克隆 peer-clone 于本练习中从 GitHub 克隆本仓库，追加这段文字、提交并推送到 origin/main。主仓库随后用 git pull --ff-only 快进到同一提交。

## 非快进与 rebase 冲突演练

下面两行先保持基线，随后由两个克隆分别修改相邻行：

- A 行（peer-clone 已修改）：在第二克隆中修改并推送到远端，保留这次改动。
- B 行（主仓库已修改）：在主仓库中提交这次改动，并保留下来。
