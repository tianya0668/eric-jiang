# GitHub的工作空间

本目录是本地 Git 仓库的根目录，用于存放需要版本管理的项目。

## 目录约定

- 每个独立项目放在一个子目录下，避免把不相关的内容混在同一个仓库里
- 大文件（数据集、安装包、视频素材）不要直接提交，改用 Git LFS 或外部存储

## 常用命令

```bash
git status              # 查看改动
git add -A              # 暂存全部改动
git commit -m "说明"    # 提交
git log --oneline       # 查看历史
```

## 环境

- Git：2.55.0.windows.3
- GitHub Desktop：3.7.1
- GitHub CLI：2.106.0
