# 🧭 On-Call Runbook Documentation Site

A lightweight, production-style **DevOps runbook documentation website** built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) and hosted on **GitHub Pages**.

## 🌐 Live Site
🔗 **[View the site here](https://pragya-singh01.github.io/oncall-runbooks/)**

## 📄 About the Project
This project organizes **on-call runbooks** — quick reference guides for resolving common production incidents.  
It mimics how real DevOps teams maintain operational knowledge so engineers can act fast during outages.

### 🧩 Example Runbooks
- **Restart a Service** – Steps to restart and verify a failed service.
- **Disk Space Issue** – Troubleshooting and cleanup for high disk usage.

## 🛠️ Tech Stack
- **MkDocs + Material Theme** — static site generator for beautiful documentation  
- **Markdown** — simple text formatting for runbooks  
- **Git & GitHub** — version control and hosting  
- **GitHub Pages** — free live site deployment

## 🚀 Deployment
Built locally with:
```bash
mkdocs build
mkdocs gh-deploy
