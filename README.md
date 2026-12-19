# macos-release

个人镜像仓库：用 GitHub Actions 把别人的 artifact 抓回来发到自己的 release。

手动触发 `mirror-artifact` 工作流，填来源仓库、artifact ID、tag 即可。
产物按 1900M 分卷（release 单文件上限 2G），本地 `cat artifact.zip.part_* > artifact.zip` 拼回。
