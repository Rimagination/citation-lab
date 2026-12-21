<p align="center">
  <img src="https://raw.githubusercontent.com/Rimagination/scansci-portal/main/assets/covers/citation-integrity-lab-cover.webp" alt="Citation Lab" width="600">
</p>

<div align="center">

# Citation Lab · 引文核查工具

**简体中文** · [English](./README.en.md)

**[打开引文核查](https://citation.scansci.com/)**，把论文正文里的引用标记与参考文献配对，检查书目信息、引用语境和论断支持度。

</div>

## 先核查一个示例

网页会把输入交给服务端分析，元数据核查还要请求外部数据库。请先用内置示例试用，不要提交未经授权的稿件。

1. 将“模式”切换到“正文+参考文献”，点击“示例”，然后点击“开始”。
2. 在正文中点选高亮的 `[1]` 或作者年份标记，查看对应的文献记录和核查结果。
3. 对照标题、作者、年份和 DOI，检查正文的陈述是否超出了摘要中的证据。

## 两种用法

| 手头的材料 | 模式 | 核对重点 |
| --- | --- | --- |
| 待整理的文献表 | 仅参考文献 | 查看各来源的元数据和冲突，核对后复制或导出标准格式条目 |
| 正文及文末参考文献 | 正文+参考文献 | 对照引用锚点、文献条目和论断，找出需要回到原文核实的地方 |

例如，论文摘要只报告相关性，正文却声称存在因果关系。即使 DOI 正确，也应回到研究方法和原始结果核实这句话。

## 使用边界

后端可查询 Crossref、OpenAlex、DataCite 和 Semantic Scholar。检索未命中时，先检查题名拼写和 DOI。支持度由轻量规则比较论断与摘要，无需下载模型。涉及分组结果、效应大小或研究设计时，请核对全文。

<a id="1-本地运行"></a>

## 本地运行

在仓库根目录创建 Python 虚拟环境。按系统选择一条激活命令。

```bash
python -m venv .venv
```

- Windows PowerShell 使用 `.\.venv\Scripts\Activate.ps1`。
- macOS 或 Linux 使用 `source .venv/bin/activate`。

```bash
python -m pip install -r requirements.txt
uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

打开 [本地网页](http://localhost:8000) 或 [健康检查](http://localhost:8000/health)。服务正常时，后者返回 `{"ok":true}`。

<a id="2-api-概览"></a>

## API 与部署

| 本地后端接口 | 任务 |
| --- | --- |
| `POST /api/parse` | 解析正文、文献表和引用锚点 |
| `POST /api/verify/metadata` | 核查书目信息 |
| `POST /api/verify/support` | 比较论断和摘要 |
| `POST /api/analyze` | 执行整套核查流程 |

<a id="4-当前实现说明"></a>

[前端](frontend/app.js) 在本机和 `.onrender.com` 使用同源接口。其他域名默认调用 `www.scansci.com/api/citation/analyze`，自行部署时需检查路由。要扩展支持度算法，可从 [`backend/verification.py`](backend/verification.py) 的 `evaluate_support` 开始。

<a id="3-对外发布给别人链接直接用"></a>

### Render 示例

在 Render 新建 Web Service 并连接仓库，根目录设为 `.`。按 [render.yaml](render.yaml) 设置构建命令 `pip install -r requirements.txt` 和启动命令 `uvicorn backend.main:app --host 0.0.0.0 --port $PORT`。部署后用服务地址检查 `/health`，再运行内置示例。也可在 Railway、Fly.io 或自有服务器上部署。

## 作者名片

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="川柏同学的名片，含 GitHub 账号 Rimagination 和微信二维码。点击查看原图。"></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fcitation-lab&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fcitation-lab&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fcitation-lab&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub Star 变化曲线 · Rimagination/citation-lab">
    </picture>
  </a>
</p>

[查看交互版 Star History](https://www.star-history.com/?repos=Rimagination%2Fcitation-lab&type=date&legend=top-left)
