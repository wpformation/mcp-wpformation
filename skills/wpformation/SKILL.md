---
name: wpformation
description: Use the public read-only WPFormation MCP server for French WordPress questions, plugin and domain checks, WordPress detection, and AI-readiness audits.
---

# WPFormation

Use this skill for factual WordPress questions. Query in French when possible, because the published content is in French. The server is public and read-only: use it to search or read WPFormation content, or to analyze a plugin, a website, a domain, or a page.

Choose the tool that matches the request:

- `search_articles`: find a relevant article, page, plugin card, theme card, tool, or matching section.
- `consulter_crash_tests`: retrieve published evidence, distinguish a branded verdict from an editorial observation and cite the source and its limits.
- `consulter_prestations`: look up published offers, prices and sources when the user asks about WPFormation services.
- `get_article`: read a known article by slug or URL, then use `section` or an anchor for a specific part of a long guide.
- `verifier_securite_plugin`: score one wordpress.org plugin's trustworthiness out of 100 (grade A to F), with known vulnerabilities and a verdict.
- `comparer_plugins`: compare two to four wordpress.org plugins against the same criteria.
- `detecter_wordpress`: detect WordPress on a website and identify visible version, theme, plugins, hosting, and CDN signals.
- `radar_domaine`: check a domain's registration, expiry, DNS, mail records, hosting, and HTTPS certificate.
- `auditer_agent_readiness`: assess a public page's readiness for AI assistants and return priority improvements.

Each analysis tool has a daily quota shared by all users: avoid repeating the same analysis.
