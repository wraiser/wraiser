# 👋 Hi, I'm wraiser

**Indie SaaS Developer × AI Automation × Infrastructure Engineer**

---

## 🧑‍💻 About Me

- 🛠 **Specialty**: B2B SaaS development (Next.js / SQLite / Stripe), AI & scraping automation, AWS × Terraform × CI/CD
- 🌐 **Working hours**: JST (UTC+9). Comfortable with async work via Slack / Linear / GitHub PRs.
- 🚀 I build products end to end: planning, implementation, billing, deployment, and operation.
- 📄 **Portfolio (Japanese)**: [wraiser.github.io/portfolio](https://wraiser.github.io/portfolio/)
- 🐦 **X (Japanese)**: [@wraiser_ai](https://x.com/wraiser_ai) — AI automation services & build notes

---

## 🛠 Tech Stack

### Infrastructure & Cloud

![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat&logo=amazon-aws&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=github-actions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

### App Development

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=next.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white)

### AI & Automation

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=flat&logo=anthropic&logoColor=white)
![Google Apps Script](https://img.shields.io/badge/Google_Apps_Script-4285F4?style=flat&logo=google&logoColor=white)

---

## 🚀 Featured Projects

### [Atsumeeru — Document Collection SaaS for Labor & Social Security Attorney Offices](https://atsumeeru.jp)

> **A live B2B SaaS that turns client document requests, submissions, reminders, and progress tracking into one workflow.**

- Public product: **https://atsumeeru.jp** (live, running on Fly.io Tokyo)
- Multi-tenant authentication, 14-day trial, client management with CSV import/export, reusable request templates
- Login-free public submission pages (mobile-friendly, file + text + checkbox, extension and size validation)
- Manual and scheduled reminders (3 days before, due date, overdue), submission notifications, outbox retry
- Stripe subscriptions (Checkout, customer portal, webhook sync), Resend email delivery, daily cron cleanup
- Verified with a 14-scenario Puppeteer E2E suite: signup → request → public submission → reminders → billing → role checks → export → cancellation cleanup
- Public code: **https://github.com/wraiser/atsumeeru** (secrets and customer data removed)

[Live Product](https://atsumeeru.jp) · [Case Study](https://wraiser.github.io/portfolio/cases/atsumeeru/) · [Public Source](https://github.com/wraiser/atsumeeru)

`Next.js` `React` `TypeScript` `SQLite` `Stripe` `Resend` `Fly.io` `Puppeteer`

### [AI Automation & Scraping Services](https://atsumeeru.jp/automation)

> **Freelance automation services built from the same engineering stack used in Atsumeeru.**

- Public-data collection and CSV cleanup (scraping)
- Form auto-fill / submission and email notification pipelines
- Google Sheets / Google Apps Script automation
- Small web tools, admin panels, and landing pages
- Built a 100-office prospect list and automated 73 form submissions for Atsumeeru's own outreach, with CSV/JSONL logs

[Service Page](https://atsumeeru.jp/automation) · [Coconala (AI Automation)](https://coconala.com/services/4594149) · [Coconala (GAS & Sheets)](https://coconala.com/services/4594435) · [Coconala (Scraping)](https://coconala.com/services/4594457) · [Coconala (Quick Consult)](https://coconala.com/services/4594391) · [Lancers](https://www.lancers.jp/menu/detail/1363203)

**Digital product**: [Monthly Document Collection Kit for Labor & Social Security Attorney Offices](https://coconala.com/contents_market/pictures/cmxs8cptc03i58g0il7f80q47) (PDF, JPY 2,000)

**Digital product**: [100 Labor & Social Security Attorney Offices List](https://coconala.com/contents_market/pictures/cmxs9g9od03mj8y0imroyelje) (CSV: office name, prefecture, address, phone, URL, contact form, public email; JPY 3,000)

`Node.js` `Puppeteer` `Python` `Google Apps Script` `AI` `CSV` `Email`

### [Shift Management Tool — Client Case Study](https://wraiser.github.io/shift-management-portfolio/)

> **A browser-based shift management tool delivered for part-time staff operations, presented as a privacy-safe interactive case study.**

- Manage up to 40 staff members across four job roles
- Enter monthly shifts and apply reusable work patterns in bulk
- Compare required and scheduled headcount by role and hourly time slot
- Export three types of CSV reports and create JSON backups
- Runs offline as a single HTML file and stores data locally in the browser
- Public demo uses fictional names and shifts; no client or employee data is included

[Live Case Study](https://wraiser.github.io/shift-management-portfolio/) · [Source](https://github.com/wraiser/shift-management-portfolio)

`HTML` `CSS` `JavaScript` `localStorage` `CSV` `JSON`

### [terraform-aws-starter-modules](https://github.com/wraiser/terraform-aws-starter-modules)

> **Production-ready Terraform modules for AWS (VPC, ALB, ECS Fargate) with full CI validation.**

A minimal, production-ready Terraform module set covering the most common AWS infrastructure patterns. Designed as a clean starting point for small-to-mid-sized workloads.

- **VPC module**: multi-AZ public/private subnets, IGW, conditional NAT Gateways
- **ALB module**: internet-facing Application Load Balancer with Fargate-ready target groups
- **ECS Fargate module**: cluster with Container Insights, IAM execution role, CloudWatch logs
- **End-to-end example** wiring all three modules together
- **GitHub Actions CI**: matrix running `fmt`, `validate` across every module + example

`Terraform >= 1.5` `AWS Provider >= 6.0` `Multi-AZ by default` `Least-privilege IAM`

### [terraform-github-actions](https://github.com/wraiser/terraform-github-actions)

> **Reusable GitHub Actions for Terraform on AWS.**

Three composable actions that cover the day-one CI needs of any Terraform repository:

- `terraform-checks` — `fmt -check`, `init -backend=false`, `validate`
- `terraform-plan-on-pr` — `terraform plan` via OIDC, posts result as PR comment
- `terraform-security` — `tflint` + Checkov scan, uploads SARIF to Code Scanning

Pairs naturally with `terraform-aws-starter-modules`. Self-tested in CI.

---

## 💼 Open for Freelance Work

Available for SaaS / web app development, AI & scraping automation, AWS infrastructure, Terraform, and CI/CD projects.

- **Portfolio**: [wraiser.github.io/portfolio](https://wraiser.github.io/portfolio/)
- **Find me on**: [Lancers](https://www.lancers.jp/menu/detail/1363203) / [Coconala](https://coconala.com/services/4594149) / [CrowdWorks](https://crowdworks.jp/public/employees/3921632) / [Upwork](https://www.upwork.com/)
- **Portfolio**: [wraiser.github.io/portfolio](https://wraiser.github.io/portfolio/) / **Atsumeeru case study**: [wraiser.github.io/portfolio/cases/atsumeeru](https://wraiser.github.io/portfolio/cases/atsumeeru/)

---

## 📊 GitHub Stats

![wraiser's GitHub stats](https://github-readme-stats.vercel.app/api?username=wraiser&show_icons=true&theme=tokyonight&hide_border=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=wraiser&layout=compact&theme=tokyonight&hide_border=true)
