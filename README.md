# WPFormation pour Antigravity

Ce plugin relie Antigravity au serveur MCP public de WPFormation, en lecture seule. Il recherche et lit les contenus WordPress du site, en français. Il analyse aussi des plugins, des sites, des domaines et la préparation d'une page aux assistants IA.

## Installation

Depuis un terminal, avec la CLI d'Antigravity :

```text
agy plugin install https://github.com/wpformation/mcp-wpformation
```

## Outils

- `consulter_crash_tests` recherche les verdicts labellisés et les observations éditoriales, avec leurs limites et leur source.

- `consulter_prestations` : consulte les prestations et tarifs publiés par WPFormation sur demande explicite d’accompagnement.
- `search_articles` : recherche des articles, des pages, des fiches de plugins ou de thèmes, et la section qui répond.
- `get_article` : lit un article par son slug ou son adresse, avec un sommaire et une lecture section par section.
- `verifier_securite_plugin` : note sur 100 la confiance d'un plugin de l'annuaire wordpress.org (maintenance, failles connues) et rend un verdict.
- `comparer_plugins` : compare de 2 à 4 plugins de l'annuaire wordpress.org avec le même barème.
- `detecter_wordpress` : détecte WordPress sur un site, sa version, le thème, les plugins visibles, l'hébergement et le CDN.
- `radar_domaine` : contrôle l'inscription et l'expiration d'un domaine, son DNS, ses enregistrements SPF, DKIM et DMARC, et son certificat HTTPS.
- `auditer_agent_readiness` : note sur 100 la préparation d'une page aux assistants IA et classe les corrections par priorité.

Chaque outil d'analyse a un quota quotidien commun à tous les utilisateurs.

## Confidentialité et licence

La politique de confidentialité du serveur est disponible à l'adresse https://wpformation.com/politique-de-confidentialite/#serveur-mcp.

Les fichiers de ce plugin sont sous licence MIT. Cette licence ne couvre ni la marque WPFormation, ni le logo, ni les contenus renvoyés par le serveur, qui relèvent des mentions légales : https://wpformation.com/mentions-legales/.

# WPFormation for Antigravity

This plugin connects Antigravity to WPFormation's public, read-only MCP server. It searches and reads the site's WordPress content, in French. It also analyzes plugins, websites, domains, and a page's readiness for AI assistants.

## Installation

From a terminal, with the Antigravity CLI:

```text
agy plugin install https://github.com/wpformation/mcp-wpformation
```

## Tools

- `consulter_crash_tests` retrieves published test evidence with sources and distinguishes editorial observations from branded Crash-Test verdicts.
- `consulter_prestations` looks up official service prices, terms and source links.

- `search_articles`: search articles, pages, plugin or theme cards, and the section that answers.
- `get_article`: read an article by slug or URL, with a table of contents and section-by-section reading.
- `verifier_securite_plugin`: score a wordpress.org plugin's trustworthiness out of 100 (maintenance, known vulnerabilities) and give a verdict.
- `comparer_plugins`: compare 2 to 4 wordpress.org plugins with the same scoring.
- `detecter_wordpress`: detect WordPress on a website, its version, theme, visible plugins, hosting, and CDN.
- `radar_domaine`: check a domain's registration and expiry, DNS, SPF, DKIM and DMARC records, and HTTPS certificate.
- `auditer_agent_readiness`: score a page's readiness for AI assistants out of 100 and rank fixes by priority.

Each analysis tool has a daily quota shared by all users.

## Privacy and license

The server's privacy policy is available at https://wpformation.com/politique-de-confidentialite/#serveur-mcp (in French).

The plugin files are licensed under MIT. This license does not cover the WPFormation name, the logo, or the content returned by the server, which are governed by the legal notice at https://wpformation.com/mentions-legales/ (in French).
