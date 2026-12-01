# Déploiement & industrialisation d’un système IA — Master IA

Présentation Reveal.js locale sur la mise en production et l’exploitation des systèmes à base de LLM et d’agents : déployer, surveiller, suivre en production, et maîtriser les coûts. Cours entièrement théorique de 2 h, avec deux exercices en binôme. Il complète les cours « Architectures & patterns des systèmes agentiques » (`../iut_mas`), « MCP & A2A » (`../cours_mcp_a2a`) et « Automatiser le développement avec l’IA : tests et chaîne de QA » (`../cours_ia_tests_qa`).

Un fil rouge traverse le cours : l’assistant support fictif d’un site de vente en ligne (agent avec base d’aide et outil de suivi de commande, 200 000 conversations par mois).

Dans ce cours, **ADE** signifie **Agentic Development Environment** : un environnement de développement conçu pour lancer, isoler et superviser plusieurs agents de code en parallèle (Warp, Orca, Emdash…). Les notes orateur signalent une fois l’homonyme Azure Deployment Environments.

## Plan

- **Introduction** (5 min) : ce qui change avec un système IA, présentation du fil rouge
0. **Industrialiser** (15 min) : CI / livraison continue / déploiement continu, métriques DORA et leurs limites, de l’IDE à l’ADE, la CI comme garde-fou, pipeline avec job d’évaluations, workflow GitHub Actions
1. **Déployer un système IA** (20 min) : architecture avec passerelle LLM, ce qu’on versionne, un prompt comme artefact, évaluations comme gate de CI, job d’évaluation, shadow / canary / A/B / flags, résilience face aux fournisseurs
2. **Monitoring et observabilité** (23 min) : défaillances silencieuses, quatre familles de signaux (technique, qualité, coût, comportement), qualité en ligne et limites du LLM juge, dérive et signaux d’agents, traces d’agent, OpenTelemetry GenAI, outils, RGPD, SLO et alertes
3. **Suivi de production** (17 min) : cycle d’un incident, trois incidents typiques (modèle changé, injection, boucle d’agent), runbook, postmortem sans blâme, boucle production → jeu d’évaluation, journal des changements, exercice en binôme (5 min)
4. **Optimisation des coûts** (20 min) : anatomie d’une facture (ratios vérifiés et datés), où partent les tokens, calcul chiffré sur le fil rouge, leviers par effort, cache de prompt, routage et cascade, coût des agents, API ou auto-hébergement, FinOps
5. **Propositions** (17 min) : chaîne de référence, tableau de bord minimal, checklist de mise en production, paliers de maturité, sujets de mémoire, question de conception en binôme (7 min)
- **Conclusion** (3 min) : à retenir, ressources, questions

Total : 120 min.

Les schémas sont des SVG en ligne dans `index.html`, stylés par les classes `.dg` de `custom.css` (couleur d’accent violette, variable `--accent`).

## Lancer

```bash
npm install
npm start
```

Ouvrir http://localhost:8002. Appuyer sur S pour les notes orateur. La présentation et ses dépendances sont locales après installation.

## Avant la séance

Vérifié les 27–30/11/2026 (à revérifier avant la séance, ces chiffres bougent) :

- Tarifs Anthropic (platform.claude.com, « Pricing ») : sortie = 5 × l’entrée ; lecture du cache 0,1 × (0,05 × sur Opus 5.5 et Sonnet 5.5) ; écriture 1,25 × (5 min) ou 2 × (1 h) ; Batch −50 % ; Haiku 5.5 vs Opus 5.5 : facteur 40 en entrée.
- OpenAI : Batch API −50 %, fenêtre de 24 h ; le guide de prompt caching calcule avec une lecture à 0,1 × et une écriture à 1,25 × (variable selon le modèle).
- OpenTelemetry : conventions GenAI toujours au statut « development », déplacées dans le dépôt `open-telemetry/semantic-conventions-genai` (sans release stable) ; noms d’attributs susceptibles de changer.
- Rapport DORA 2024 : ajout du taux de reprise (*Deployment Rework Rate*) dans Stabilité, reclassement du temps de rétablissement (*Failed Deployment Recovery Time*) dans Débit, et estimation de −1,5 % de débit et −7,2 % de stabilité par +25 % d’adoption IA.
- Travaux cités : FrugalGPT (Chen et al., 2023, jusqu’à −98 % de coût), Judging LLM-as-a-Judge / MT-Bench (Zheng et al., 2023), constat Anthropic (2025, ≈ 4× agent seul et ≈ 15× multi-agents, déjà sourcé dans `../iut_mas`).

À revérifier avant chaque séance (marché mouvant) :

- Offre et positionnement actuels des outils cités : passerelles (LiteLLM, Portkey, OpenRouter, Cloudflare AI Gateway, Vercel AI Gateway), observabilité (Langfuse, Arize Phoenix, LangSmith, Helicone, Datadog LLM Observability, OpenLLMetry), ADE (Warp, Orca, Emdash).

Tous les autres chiffres (volumes du fil rouge, prix à 3 $ / 15 $, SLO, journal des changements, coût GPU) sont fictifs et présentés comme tels sur les slides.
