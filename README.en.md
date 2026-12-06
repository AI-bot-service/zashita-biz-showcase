# Zashita Biznesa (Business Defense)

[Русский](README.md) · **English**

**A web service for accountants and lawyers. Upload a demand from the Russian tax office (FNS) or a bank's AML request (Federal Law 115-FZ) and in about two minutes get the response deadline, the risks and a draft reply in Word with references to the Tax Code.**

![Status](https://img.shields.io/badge/status-in%20production-2E6A4F)
![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-4169E1?logo=postgresql&logoColor=white)
![Tests](https://img.shields.io/badge/tests-107-2ea44f)

[![Zashita Biznesa landing page](assets/landing.png)](https://zashita-biz.ru)

Live at **[zashita-biz.ru](https://zashita-biz.ru)** · a freelance order for a consulting firm ·
10 days from the first commit to a production server with payments

> This is a project showcase: the problem, screenshots, key decisions and numbers. The code is not
> published here, it belongs to the client. Screenshots were taken on a staging server with an
> anonymised sample.

---

## The problem

An accountant receives a tax office demand for documents or a bank request under 115-FZ. The reply
is due in 5–10 business days and mistakes are expensive. Miss the deadline and you get a fine under
Art. 126 of the Tax Code. Hand over too much and the audit spreads to your customers and other
periods. Word it carelessly and the bank flags the company as high-risk and freezes the account.

The consulting firm handled these documents by hand: a lawyer read the demand, looked up the law and
wrote the reply. They needed a portal where the client uploads the document and a model, driven by
the firm's own prompts, prepares the analysis and a draft reply. Clients pay per analysis, in packs.

## What it does

```
file ─► OCR ─► anonymisation ─► scenario analysis ─► deadline, risks, ─► editor ─► .docx
PDF, Word,  Yandex Vision  names, tax IDs,   firm's prompt and   dossier, questions  [..] gaps to
Excel, ZIP, for scans      accounts, on the  the service's       and a draft reply   fill in
HEIC photos and photos     server            legal base
```

- **Five scenarios** with separate prompts: VAT and supply-chain gaps, other tax demands, audit
  reports and protocols, bank requests under 115-FZ, letters from counterparties and agencies.
  A checkbox adds precious-metals industry rules. The tone is selectable, reserved or cooperative.
- **Almost any format**: PDF, scans and phone photos (several pages at once), legacy .doc, Excel,
  RTF, TXT, HTML, XML and ZIP archives.
- **The analysis** is split into sections: the essence of the claim, missing data, documents you
  should not hand over, hidden risks with an action for each, whether an amended return is needed,
  questions to the client, a defence dossier, letters to the counterparty and a point-by-point reply.
- **Deadline** in business days from the date of receipt with a progress scale, a risk category
  out of four and the list of legal norms the reply cites.
- **Reply editor** that highlights the bracketed gaps, jumps to the next one and exports to Word in
  the firm's template. Company details from the profile fill the header automatically.
- **Analysis balance.** The first one is free, packs are paid by card or SberPay through YooKassa
  with fiscal receipts, companies can request an invoice. A failed analysis is refunded.

## Screenshots

### Analysis of a demand

<img src="assets/analysis.png" width="820" alt="Analysis">

### Hidden risks

<img src="assets/risks.png" width="820" alt="Hidden risks">

### Draft reply in the editor

<img src="assets/editor.png" width="820" alt="Reply editor">

### On a phone

<table>
  <tr>
    <td align="center" width="50%"><img src="assets/mobile-home.png" width="300" alt="New analysis on a phone"></td>
    <td align="center" width="50%"><img src="assets/mobile-analysis.png" width="300" alt="Analysis on a phone"></td>
  </tr>
  <tr>
    <td align="center"><b>New analysis</b><br>a file or photos of pages</td>
    <td align="center"><b>Analysis</b><br>deadline and risk on top</td>
  </tr>
</table>

## Key decisions

**Only anonymised text reaches the model.** Before the model call the server finds personal names
with a neural NER model (slovnet + navec) and tax IDs, passports, bank accounts, cards, phones and
emails with regular expressions. Companies become "Company-1", banks "Bank-1". If anonymisation fails,
nothing is sent (fail closed). The real data is put back into the reply for the client.

**The model does not make things up.** When a fact is missing or the model is unsure about a norm,
it writes "no data" and turns it into a question for the client. The FNS letters it may cite are
limited to the service's legal base. A case set built on the client's samples checks deadlines,
numbering, banned wording and references to letters outside the list.

**The client owns the prompts.** Scenario texts, the legal base, the Word template, packs and prices
are edited in the admin panel. Every prompt edit is a new version and each analysis shows which
version produced it. No developer is needed to change the wording.

**Credits only after verification.** Payment goes through the embedded YooKassa widget, but the
balance grows only after the server itself fetches the payment status from YooKassa. Webhooks are
accepted only from YooKassa addresses, a repeated webhook cannot credit twice, and unpaid payments
are re-checked on a schedule.

**Client files do not pile up.** Original files are deleted after 90 days, texts and analyses stay
until the client deletes the demand. The server is in Russia, client data does not leave the country.

## Architecture

```mermaid
flowchart LR
    U["Browser<br/>Next.js 16"] --> T["Traefik<br/>HTTPS"]
    T --> F["frontend"]
    T --> B["backend<br/>FastAPI"]
    B --> DB[("PostgreSQL 18<br/>RLS")]
    B --> R[("Redis")]
    R --> W["worker<br/>Celery + beat"]
    W -- "file → text" --> C["convert<br/>LibreOffice, no network"]
    W -- "scans and photos" --> V["Yandex Vision OCR"]
    W -- "anonymised text" --> L["LLM via ProxyAPI"]
    W --> DB
    B -- "payments, receipts" --> Y["YooKassa"]
    B -- "login code" --> P["Yandex Cloud Postbox"]
```

- Analysis runs in the background, the client sees step-by-step progress with a timer.
- Client data is isolated in the database with PostgreSQL Row Level Security, the app role does not
  own the schema, migrations run under a separate role.
- The format converter lives in its own container with no network, no keys, no database access and
  a read-only file system, so a malicious file inside an archive has nothing to reach.
- Passwordless login with an email code or Yandex ID. All containers run as non-root, only Traefik
  is exposed.
- Every model call is logged with tokens and cost in rubles, the admin panel shows the cost per analysis.

## Numbers

| Metric | Value |
|---|---|
| Analysis time on the production server | ≈ 80 s |
| Cost per analysis (model + OCR) | ≈ 34 ₽ (≈ $0.40) |
| Analysis scenarios | 5 + precious-metals add-on |
| Input formats | 15+, including ZIP and HEIC photos |
| Backend tests | 107 |
| First commit to production server | 6 days |
| Payments and new formats on top | 4 more days |

## Stack

| Layer | Technologies |
|---|---|
| Backend | Python 3.14, FastAPI, Pydantic 2, SQLAlchemy 2 (async) + Alembic, Celery |
| AI | OpenAI models via ProxyAPI, prompts and versions in the DB, Yandex Vision OCR |
| Anonymisation | slovnet + navec (NER), regular expressions for IDs and accounts |
| Documents | python-docx, pypdfium2, openpyxl, LibreOffice, pillow-heif |
| Frontend | Next.js 16, React 19, strict TypeScript, Tailwind 4, custom design system |
| Payments and mail | YooKassa (widget, fiscal receipts), Yandex Cloud Postbox |
| Data | PostgreSQL 18 with RLS, Redis 8 |
| Infrastructure | Docker Compose, Traefik v3, non-root, VPS in Russia, nightly backup with a test restore |
| Quality | ruff, mypy, pytest (107 tests), tsc and eslint, gitleaks, a case set on the client's samples |

## Author

Alexey Russkikh — [@Rubitco1](https://t.me/Rubitco1). Architecture, backend, anonymisation, UI and
design, payments, migration to the client's server. The scenario prompts were written by the client,
the pipeline and checks around them are mine. Built with Claude Code.
