# 鼎鼎学习离线版发布 / Dingding Learning releases

仅发布编译运行包和更新清单，不是项目源码仓库。禁止上传源码树、凭据、账号文件、学习记录、诊断或备份。

## 一次性安装 GitHub 更新器

[下载 Dingding-GitHub-Migration.zip](https://github.com/songjiancarnation-dev/dingding-learning-releases/releases/download/dd-20261129050310/Dingding-GitHub-Migration.zip)

大小：6,893,035 字节。SHA256：`06609d6669e442ac74842028cd28ea9095f149a3ee5ce5fcd0451a5265b8a3ab`

1. 导出备份，关闭鼎鼎网页和原启动窗口。不要卸载或删除旧文件。
2. 将 ZIP 内整个 `Dingding-GitHub-Migration` 文件夹解压到原离线包根目录，与 `runtime` 并列。不要在压缩包内运行。
3. 双击 `Install-GitHub-Update.cmd`；它使用原 Node runtime，先递归备份 `%LOCALAPPDATA%\DingdingLearning\data`，校验并暂存更新器。
4. 运行原 `Start-Dingding.cmd` 激活迁移版 `20261129050310`。
5. 在“本机与更新”中联网检查、下载新版，再关闭并用原启动器重启。之后不需要每次下载迁移工具。

## 官方更新源

`https://github.com/songjiancarnation-dev/dingding-learning-releases/releases/latest/download/update.json`

HTTPS、固定仓库和官方资源分发路径逐跳校验，保留字节数、SHA256、ZIP 路径、资源清单校验及失败回退。无需 token、Cookie 或 Sites 服务凭据，不修改代理配置。

## 验收边界

Linux Node26 已实际执行：旧版→安装迁移工具→原启动器激活→真实本地检查/下载 API→匿名 GitHub manifest/ZIP HTTP200→原启动器激活 20261129050311→再次联网升级 20261129050312；损坏包拒绝、启动失败回退及记录/备份字节不变已验。20 词打字、默认 12×12 迷宫和 132 个音频资源保留。

成功联网测试使用测试机已有的 HTTPS 代理配置；该机直连出现连接超时。未验证 Windows 原生双击、用户所在地网络直连或用户 Windows 的最终安装结果，不承诺所有网络均可访问 GitHub。

维护者后续必须把新构建的同版本 `update.json` 和 `dingding-版本.zip` 发布到对应 Release 并设为 Latest；仅更新在线站点不会自动完成 GitHub 上传。
