# 高中化学 AI学伴

沪科版（上海科学技术出版社）高中化学桌面学习台：五册教材精读、知识图谱、3D 分子、RAG 问答，以及高考口径的双模型出题、仲裁判分与双解。

产品页：打开仓库里的 [`docs/index.html`](docs/index.html)。

## 运行

```bash
cd app
npm install
npm run dev
```

教材 PDF / OCR 放在仓库根目录，不进 Git。安装包会带上五册可搜索 PDF 与 OCR。也可设置 `HIGHCHEM_ROOT`。

1. 打开「设置」，填入 [ZenMux](https://zenmux.ai/invite/GBQMC5) API Key。
2. 建立五册教材向量索引。
3. 在教材中按大纲跳页，或在知识图谱点选考点出题。

## 打包

需要本机已安装 Developer ID Application 证书。公证凭据只走环境变量，不要写入仓库。

```bash
export APPLE_ID='your-apple-id'
export APPLE_APP_SPECIFIC_PASSWORD='xxxx-xxxx-xxxx-xxxx'
export APPLE_TEAM_ID='5N66S29EK2'

cd app
npm run dist:mac     # 公证 DMG
npm run dist:linux   # Ubuntu .deb 与 RPM
npm run dist:win     # Windows 安装包
```

产物在 `app/release/`。安装包含五册可搜索 PDF。

[MITNC-1.0](LICENSE) · [Independent work by bennix only / 仅限 bennix 可独立授权的原创内容](LICENSING.md)

## Official distribution territory and assumption of risk

**Worldwide distribution excluding the European Economic Area (EEA).** The maintainer offers this non-commercial community release outside the EEA. The maintainer distributes this release free of charge, does not display advertisements in it, and does not collect or monetize users’ personal data in connection with its distribution. The EEA comprises the Member States of the European Union, Iceland, Liechtenstein and Norway. The maintainer does not offer official installers, system images, pre-built binaries, binary updates or support to persons located in the EEA. If you are located in the EEA, please do not download these materials from the maintainer’s official distribution channels.

**Source code and future releases.** The license accompanying each version governs that version. For any future version expressly released under separate terms excluding the EEA, persons located in the EEA must not download, clone or compile the covered source code to the extent provided by those terms and permitted by applicable law. This notice preserves rights already granted, including rights under applicable open-source and third-party licenses.

**Disclaimer and user responsibility.** To the fullest extent permitted by applicable law, the software and associated materials are provided “as is,” without warranty of any kind. Users assume the risks of their own acquisition, compilation, installation and use, and are responsible for complying with laws applicable to their conduct. Back up important data, isolate experimental workflows and verify automated output. To the fullest extent permitted by law, the maintainer disclaims liability for loss of data, damage to systems or other loss arising from such use. Mandatory statutory rights and liability that cannot lawfully be excluded remain unaffected.
