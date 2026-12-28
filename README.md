# Nikola Kubera

**Technical Solutions Developer · London, UK**
AI agents · Data quality · Automation · Geospatial products

I turn real operational problems into small, tested tools. AI helps me draft code; I define the problem, the architecture and the acceptance checks, and every change goes through a branch, automated tests and a live check before it counts as done.

[![Live demo](https://img.shields.io/badge/Live%20demo-KUBERA%20GeoAI-2475a8?style=flat-square)](https://kubera-geoai.pages.dev)
[![Academy](https://img.shields.io/badge/Free%20courses-KUBERA%20Academy-2475a8?style=flat-square)](https://kubera-lab.github.io/kubera-claude-academy/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Dzambala-111827?style=flat-square&logo=huggingface)](https://huggingface.co/spaces/Dzambala/kubera-geoai)

---

## Projects

| Project | What it is | Status |
| :--- | :--- | :--- |
| **[KUBERA GeoAI](https://kubera-geoai.pages.dev)** | Property facts for UK estate agents from official open data: HM Land Registry sales, EPC, Environment Agency flood zones, planning, transport. Each fact shows its source and date; the assistant answers only from checked data. | Live pilot · Mitcham CR4 and Croydon · source private |
| **[KUBERA Claude Academy](https://github.com/kubera-lab/kubera-claude-academy)** | Free self-paced courses in AI, data, SQL and GIS with automatically checked exercises (EN/RU). | [Live](https://kubera-lab.github.io/kubera-claude-academy/) · open source (MIT) |
| **[KUBERA AI Academy](https://github.com/kubera-lab/kubera-ai-academy)** | AI courses with labs checked in the browser: SQL and JavaScript with hidden tests. | [Live](https://kubera-ai-academy.pages.dev) · public prototype |
| **[KUBERA Automations](https://github.com/kubera-lab/kubera-automations)** | Two n8n workflows on public APIs: a postcode flood check and a weekly report of registered sales, with tests and real execution evidence. | Open source (MIT) |
| **[KUBERA Property Agent](https://github.com/kubera-lab/kubera-property-agent)** | Read-only agent that checks a property record against official open data and shows every step and source. | Prototype · rules mode verified, first real local model run done (qwen2.5:3b) · open source (MIT) |
| **[Case studies](https://github.com/kubera-lab/kubera-case-studies)** | How the products were built: problem, approach, checks and limits. | Public |

## Checked results

| Project | Result on 28 December 2026 |
| :--- | :--- |
| Claude Academy | 110 of 110 unit tests · 286 of 286 browser checks · 9 of 9 sandbox isolation checks |
| AI Academy | 60 of 60 unit tests · 12 of 12 sandbox isolation checks · 136 of 136 browser checks — [verified main CI and production deployment](https://github.com/kubera-lab/kubera-ai-academy/actions/runs/52305439729); malformed-Origin tutor request returned HTTP 400 |
| Property Agent | 45 of 45 unit tests on Linux (44 and 1 skipped on Windows) · 3 real runs in rules mode Â· 2 real runs with local qwen2.5:3b on 28 Dec (choice run `consistent`, negative run `invalid_input`) |

## How I work

- **Evidence first.** Every figure carries its source, date and known limits. Unverified means labelled as unverified.
- **People decide.** AI prepares and checks; publishing, merging and sending need a human decision.
- **Open data, used lawfully.** Official open datasets under their licences; restricted sources stay out of public products.
- **Verified delivery.** Branch → automated tests → review → release → live check.

## Toolkit

Python · TypeScript · React · Vite · Node.js · Leaflet · Cloudflare Pages & Workers · GitHub Actions · n8n · Ollama · LLM tool-calling with server-side validation · UK open data

## Also

- Volunteer mapper on the [Humanitarian OpenStreetMap Team Tasking Manager](https://tasks.hotosm.org).
- Languages: Russian (native), Serbian/Croatian, Ukrainian, Polish, English.

Open to Data Quality, QA and AI operations roles.
