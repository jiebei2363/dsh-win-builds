# deepseek-harness win-x64 builds

Windows x64 构建的非官方下载镜像。版权与许可归上游项目所有，此处仅作分发，未修改任何字节。

## 0.2.1-rc.2 (pre-release)

| 项 | 值 |
|---|---|
| 文件 | `deepseek-harness-0.2.1-rc.2-win-x64.exe` |
| 大小 | 289,385,456 字节 (276 MiB) |
| SHA256 | `72e4a8579f11b5428dd0a1506532777924adba7ecaacc710a7e429085796537f` |
| 类型 | NSIS 自解压安装器 (PE32 GUI) |
| 平台 | Windows 10 / 11 x64 |

下载: [Releases → v0.2.1-rc.2](../../releases/tag/v0.2.1-rc.2)

## 校验

```powershell
certutil -hashfile deepseek-harness-0.2.1-rc.2-win-x64.exe SHA256
```

```bash
sha256sum deepseek-harness-0.2.1-rc.2-win-x64.exe
```

两条命令的输出都应与上表一致。不一致即文件损坏或被替换，请重新下载。

## 说明

- 仓库本身不含二进制文件；安装包全部以 Release 附件形式发布，避免 `git clone` 拉取数百 MB。
- `rc` 版本为预发布构建，行为可能与正式版不同，自行评估后再安装。
- 如需长期保存，请 fork 或自行镜像 Release 附件。
