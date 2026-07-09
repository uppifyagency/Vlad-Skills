# Vlad Skills

Libreria personale di **Claude Code / Agent Skills** — knowledge base distillate da libri, corsi e documentazione, più alcune skill operative (SEO, dev, video, email).

**30 skill** in questa raccolta. Ogni cartella in [`skills/`](skills/) è una skill autonoma con il suo `SKILL.md` (frontmatter + istruzioni) e i materiali di supporto (`chapters/`, `references/`, ecc.).

## Come si usano

Copia la cartella di una skill in `~/.claude/skills/` (globale) o in `<progetto>/.claude/skills/` (locale al progetto). Claude Code la carica automaticamente e la invoca quando la richiesta corrisponde alla sua `description`.

```bash
# esempio: installare una skill a livello globale
cp -r skills/hormozi-offers ~/.claude/skills/
```

## Indice

| Skill | Descrizione |
|---|---|
| [`advanced-email-marketing`](skills/advanced-email-marketing/) | Knowledge base da "AEMA — Email Marketing Automation avanzata" di Alessandro Frangioni (ROADS®) e contributori. |
| [`agile-technical-practices`](skills/agile-technical-practices/) | Impersonate Pedro Moreira Santos, Marco Consolaro & Alessandro Di Gioia — the authors of "Agile Technical Practices Distilled: A Journey Toward Mastering Software Design." Use to apply their… |
| [`ai-visual-prompting`](skills/ai-visual-prompting/) | Knowledge base from four AI image & Sora video prompt packs (Prompting Guideline Pack; Cats/Lifestyle/Product v4; AI Sora Vol.2 by ohneis.studio; Advanced Prompt Pack v7). |
| [`ali-abdaal-youtuber`](skills/ali-abdaal-youtuber/) | Knowledge base from "Part-Time YouTuber Academy" by Ali Abdaal. |
| [`book-to-skill`](skills/book-to-skill/) | Converts books and documents (PDF, EPUB, DOCX, HTML, Markdown, plain text, RTF, MOBI/AZW with Calibre) into structured agent skills, extracting frameworks, mental models, principles, techniques, and… |
| [`bugl-fullstack-react`](skills/bugl-fullstack-react/) | Knowledge base from "Modern Full-Stack React Projects" by Daniel Bugl (Packt, 3rd ed). |
| [`butcher-productize`](skills/butcher-productize/) | Knowledge base from "Productize Yourself — How Jack Butcher Built His $1M/Year Online Business" (AppSumo × Jack Butcher / Visualize Value). |
| [`christensen-jobs`](skills/christensen-jobs/) | Knowledge base from "Competing Against Luck: The Story of Innovation and Customer Choice" by Clayton M. Christensen, Taddy Hall, Karen Dillon & David S. Duncan. |
| [`dataforseo`](skills/dataforseo/) | Complete reference for the DataForSEO API and its MCP server — all 11 API tiers (SERP, Keywords Data, DataForSEO Labs, Backlinks, OnPage, Domain Analytics, Content Analysis, Merchant/Amazon+Google… |
| [`doing-content-right`](skills/doing-content-right/) | Knowledge base from "Doing Content Right" by Steph Smith. |
| [`drew-sucks-framework`](skills/drew-sucks-framework/) | Knowledge base from "The SUCKS Framework — How to write well for the internet" by Kieran Drew. |
| [`dunford-positioning`](skills/dunford-positioning/) | Knowledge base from "Obviously Awesome: How to Nail Product Positioning so Customers Get It, Buy It, Love It" by April Dunford. |
| [`fazio-vsl`](skills/fazio-vsl/) | Knowledge base from "Video Sales Letter (VSL) Mastery" by Daniel Fazio. |
| [`fitzpatrick-mom-test`](skills/fitzpatrick-mom-test/) | Knowledge base from "The Mom Test: how to talk to customers and learn if your business is a good idea when everybody is lying to you" by Rob Fitzpatrick. |
| [`gray-founder-os`](skills/gray-founder-os/) | Knowledge base from "Founder OS Program" by Matt Gray. |
| [`gretta-start-scale`](skills/gretta-start-scale/) | Knowledge base from "Start & Scale 3.0" by Gretta van Riel (Foundr). |
| [`gtm-internet-pipes`](skills/gtm-internet-pipes/) | Knowledge base from "Internet Pipes" by Steph Smith. |
| [`hormozi-leads`](skills/hormozi-leads/) | Knowledge base from "$100M Leads: How to Get Strangers To Want To Buy Your Stuff" by Alex Hormozi. |
| [`hormozi-offers`](skills/hormozi-offers/) | Knowledge base from "$100M Offers: How to Make Offers So Good People Feel Stupid Saying No" by Alex Hormozi. |
| [`instagram-performance-marketing`](skills/instagram-performance-marketing/) | Knowledge base from "Instagram Performance Marketing: The Programmatic Guide to Conversion Marketing" by Robert Thomas. |
| [`liguori-limitless`](skills/liguori-limitless/) | Knowledge base da "Limitless" di Gianluca Liguori (My Life, 2021). |
| [`liguori-persuasystem`](skills/liguori-persuasystem/) | Knowledge base da "Persuasystem — Il sistema per chiudere 9 contratti su 10, anche a freddo" di Gianluca Liguori. |
| [`neville-copywriting`](skills/neville-copywriting/) | Knowledge base from "The Copywriting Course" by Neville Medhora. |
| [`oliur-video-creator`](skills/oliur-video-creator/) | Knowledge base from "Video Creator Course" by Oliur. |
| [`secure-source-code`](skills/secure-source-code/) | Knowledge base from "Using LLMs to secure source code" by Anthropic (Eugene Yan & Henna Dattani). |
| [`seo-2026-sota`](skills/seo-2026-sota/) | Knowledge base sulla SEO/GEO 2026 (trilogia 'SEO 2026 — Lo Stato dell'Arte', 'GEO 2026 — Generative Engine Optimization', 'SOTA 2026 Executive'). |
| [`shleyner-landing-pages`](skills/shleyner-landing-pages/) | Knowledge base from "Transformational Landing Pages" by Eddie Shleyner (VeryGoodCopy). |
| [`shopify-development`](skills/shopify-development/) | Reference knowledge base for Shopify development — Online Store themes (Liquid, sections, blocks, schemas, templates), theme JS APIs (Ajax, Section Rendering), custom apps & extensions (auth, App… |
| [`welsh-idea-audience`](skills/welsh-idea-audience/) | Knowledge base from "Idea to Audience" by Justin Welsh. |
| [`welsh-linkedin`](skills/welsh-linkedin/) | Knowledge base from "The LinkedIn Playbook" by Justin Welsh. |

## Note

- Molte skill sono **distillazioni di libri e corsi protetti da copyright**, create per studio personale e per applicare i framework degli autori mentre si lavora. I diritti sui contenuti originali restano dei rispettivi autori/editori.
- Le skill con prefisso `nw-` (metodologia nWave) **non** sono incluse in questa repo.
