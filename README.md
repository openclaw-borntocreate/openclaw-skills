# OpenClaw Skills Collection

A curated collection of OpenClaw skills that can be installed on any OpenClaw instance.

## 📦 Quick Install (for OpenClaw agents)

Clone this repo into your workspace skills directory:

```bash
cd /path/to/workspace
git clone https://github.com/openclaw-borntocreate/openclaw-skills.git skills-temp
cp -r skills-temp/skills/* skills/
rm -rf skills-temp
```

Or use the one-liner:

```bash
git clone https://github.com/openclaw-borntocreate/openclaw-skills.git /tmp/oc-skills && cp -r /tmp/oc-skills/skills/* /data/workspace/skills/ && rm -rf /tmp/oc-skills
```

## 📋 Available Skills (35 total)

### 🔥 Firecrawl (30 skills)
Complete web scraping, search, and AI-powered content extraction suite:

| Skill | Description |
|-------|-------------|
| `firecrawl` | Base Firecrawl skill |
| `firecrawl-agent` | Firecrawl agent coordination |
| `firecrawl-scrape` | Web page scraping |
| `firecrawl-search` | Web search with Firecrawl |
| `firecrawl-crawl` | Deep website crawling |
| `firecrawl-parse` | Content parsing & extraction |
| `firecrawl-download` | File & content download |
| `firecrawl-interact` | Website interaction |
| `firecrawl-competitive-intel` | Competitive intelligence |
| `firecrawl-deep-research` | Deep research workflows |
| `firecrawl-market-research` | Market research |
| `firecrawl-lead-gen` | Lead generation |
| `firecrawl-lead-research` | Lead research |
| `firecrawl-seo-audit` | SEO auditing |
| `firecrawl-shop` | Shopping & product scraping |
| `firecrawl-knowledge-base` | Knowledge base building |
| `firecrawl-knowledge-ingest` | Content ingestion |
| `firecrawl-company-directories` | Company directory scraping |
| `firecrawl-dashboard-reporting` | Dashboard & reporting |
| `firecrawl-research-papers` | Research paper extraction |
| `firecrawl-build-scrape` | Build scraping workflows |
| `firecrawl-build-search` | Build search features |
| `firecrawl-build-interact` | Build interactive features |
| `firecrawl-build-onboarding` | Build onboarding flows |
| `firecrawl-website-design-clone` | Design cloning |
| `firecrawl-qa` | Q&A extraction |
| `firecrawl-workflows` | Workflow automation |
| `firecrawl-map` | Map/location scraping |
| `firecrawl-demo-walkthrough` | Demo walkthroughs |

### 🛠 Custom Skills (5 skills)

| Skill | Description |
|-------|-------------|
| `agent-browser` | Browser automation agent |
| `dokploy-cli` | Dokploy deployment CLI |
| `notion-api` | Notion API integration |
| `opencode-acp-subagent` | OpenCode ACP subagent |
| `self-improving-agent` | Self-improving agent loop |
| `stop-slop` | Anti-slop content filter |

## 🏗 Structure

Each skill follows the OpenClaw skill format:

```
skills/
  <skill-name>/
    SKILL.md          # Main skill definition
    references/       # (optional) Reference docs
    scripts/          # (optional) Helper scripts
```

## 📝 Notes

- Skills are designed to be read by OpenClaw agents automatically via the skills system
- Each skill's `SKILL.md` contains trigger conditions and usage instructions
- Firecrawl skills require a Firecrawl API key configured in your environment

## 🔄 Updating

To update skills from this repo:

```bash
cd /path/to/workspace
git pull origin main
# Or re-copy if you made local changes:
git checkout -- skills/
```
