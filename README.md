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

## Notice for users in the European Union (EU)

The maintainer offers this community release free of charge for education, research and personal experimentation. This describes the maintainer’s non-commercial distribution. Your rights to use, modify and redistribute the software are governed by the applicable licenses.

Back up important files before running experimental workflows. Use copies of your data and review any permissions you grant. Where a feature runs commands, automates a browser or modifies a system, test it in an isolated environment first. Verify AI-generated output before acting on it. If you enable an external service, review which files, prompts or other data it receives.

The software and any pre-built binaries are provided “as is” to the extent permitted by applicable law. Your mandatory rights under EU law remain unaffected.
