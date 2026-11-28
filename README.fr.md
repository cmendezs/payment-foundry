# Payment Foundry

[English](README.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Italiano](README.it.md) | [Español](README.es.md) | [Português](README.pt.md) | [Polski](README.pl.md) | [العربية](README.ar.md)

Un alignement transversal, pas juste du code.

---

## Qu'est-ce que c'est

La plupart des assistants IA de développement génèrent une intégration PSP directement à partir d'un prompt : un formulaire de paiement, un gestionnaire de webhooks, terminé. Le code peut fonctionner, mais les décisions sous-jacentes (périmètre PCI, règles de fraude, devise de règlement, stratégie de relance) n'ont jamais été réellement prises par les personnes concernées.

Payment Foundry propose un engagement structuré à la place. Un agent IA de niveau senior (le Responsable d'Engagement) guide votre équipe technique du cadrage à l'implémentation, et capture en chemin les exigences des rôles qui devront vivre avec le résultat : Conformité, Fraude, Sécurité, Finance, Backend, Frontend, Architecture et le Responsable des Paiements.

Une session. Huit perspectives. Un Brief d'Implémentation que vos ingénieurs peuvent exécuter.

---

## Ce que vous obtenez

| Capacité | Ce que cela fait |
|---|---|
| Flux d'engagement structuré | Guide votre équipe à travers le cadrage, les exigences, l'implémentation et la revue dans un ordre fixe et logique |
| Capture des exigences des parties prenantes | Enregistre les décisions et contraintes de chaque rôle dans un fichier dédié au fur et à mesure de la session |
| Exemples de code ancrés sur le PSP | Chaque exemple de code est réel et exécutable, adapté à partir de contenu de référence PSP vérifié, jamais du pseudocode |
| Revues de spécialistes | Huit sous-agents répondent approuver, signaler ou bloquer, avec justification, aux points de décision critiques |
| Brief d'Implémentation | Un livrable écrit unique couvrant les décisions, le code, les points ouverts et tout ce qui est non vérifié |
| Extensible à de nouveaux PSPs | Ajoutez un nouveau PSP en suivant la structure existante `psps/<nom>/`, aucune modification des instructions principales nécessaire |

---

## Déroulement d'une session

```
/start-session
      |
      v
  Cadrage et contraintes  ->  Exigences des parties prenantes (un rôle à la fois)
      |
      v
  /validate-context  ->  Vérifier le contenu de référence PSP par rapport aux sources officielles
      |
      v
  /mockup (optionnel)  ->  Maquette conceptuelle aux couleurs de la marque, revue par les spécialistes, périmètre ajusté
      |
      v
  Paiements principaux -> Webhooks -> Produits et Prix -> Taxe -> Plateforme -> Capital
                                          -> Terminal -> Émission de cartes -> Treasury -> Stablecoins -> Crypto Onramp (selon le périmètre)
      |
      v
  Revues de spécialistes (approuver / signaler / bloquer)
      |
      v
/wrap-up  ->  Brief + Guide détaillé + Checklist de mise en production (outputs/<engagement>/)
```

---

## PSPs supportés

| PSP | Statut | Lignes de produits |
|---|---|---|
| Stripe | Disponible | Paiements (y compris Payment Links), Produits et Prix, Billing, Taxe, Plateforme (Connect), Capital, Terminal, Émission de cartes (Issuing), Treasury, Stablecoins, Crypto Onramp, Fraude et Litiges (Radar), Reporting |

D'autres PSPs sont prévus. Pour en demander un ou contribuer, ouvrez une issue ou une pull request.

---

## Prérequis

- Un des agents IA de développement supportés : Claude Code, Google Antigravity, AWS Kiro ou Mistral Vibe. Voir `setup/other-agents.md` pour les notes de configuration par outil
- Un PSP supporté (v1 : Stripe uniquement)
- Clés API Stripe de test (publishable + secret)

---

## Démarrage rapide (quatre étapes)

### 1. Cloner et accéder au répertoire

```bash
git clone https://github.com/cmendezs/payment-foundry.git
cd payment-foundry
```

### 2. Configurer votre environnement

```bash
cp .env.example .env
# Ouvrez .env et renseignez vos clés de test Stripe
# Voir setup/environment-keys.md pour plus de détails
```

### 3. Lire la checklist de première session

Ouvrez `setup/first-session-checklist.md` et suivez-la avant votre première session. Cela prend environ dix minutes et prévient les problèmes de configuration les plus courants.

### 4. Lancer et démarrer votre engagement

```bash
claude
```

Puis dans la session Claude Code :

```
/start-session
```

Vous utilisez Google Antigravity, AWS Kiro ou Mistral Vibe à la place ? Le même flux `/start-session`, `/validate-context`, `/mockup` et `/wrap-up` est disponible dans chacun d'eux, voir `setup/other-agents.md` pour les étapes de lancement équivalentes et les emplacements des compétences.

---

## Commandes Slash

Quatre commandes couvrent l'ensemble du cycle de vie de l'engagement. `/mockup` est optionnelle.

| Commande | Quand l'exécuter | Ce qu'elle fait |
|---|---|---|
| `/start-session` | Au début de chaque engagement | Identifie le PSP, définit le périmètre de l'engagement, capture les exigences des parties prenantes un rôle à la fois, et propose la séquence d'implémentation |
| `/validate-context` | Après `/start-session`, avant le début de l'implémentation | Vérifie les faits spécifiques au PSP dans le périmètre (statut, tarification, restrictions de capacités, chaînes d'en-tête, versions d'API) par rapport aux sources officielles du PSP, et enregistre ce qui est vérifié, non vérifié ou bloqué |
| `/mockup` (optionnel) | Après `/validate-context`, avant les paiements principaux, uniquement si l'équipe le souhaite | Construit une maquette conceptuelle statique et cliquable des parcours dans le périmètre, aux couleurs de la marque à partir de la charte graphique ou du site web public de l'entreprise (valeurs confirmées par l'entreprise), la fait revoir par les spécialistes et enregistre les changements de périmètre |
| `/wrap-up` | À la fin de l'engagement | Collecte les points ouverts, documente les résultats des sous-agents, et produit trois artefacts sous `outputs/<engagement>/` : un Brief d'Implémentation exécutif, un Guide d'Implémentation Détaillé orienté code, et une Checklist de Préparation à la Mise en Production |

Tout ce qui se passe entre `/start-session` et `/wrap-up` est géré de manière conversationnelle par le Responsable d'Engagement : conseils d'implémentation, exemples de code et revues de spécialistes au fil des décisions.

---

## Comment fonctionne une session

Un engagement typique passe par ces étapes dans l'ordre :

1. **Cadrage** : cas d'usage, stack technique, marchés, devises, calendrier, taille de l'équipe
2. **Exigences des parties prenantes** : Responsable des Paiements, Conformité, Fraude, Backend, Frontend, Architecture, Sécurité, Finance, capturées de manière conversationnelle et sauvegardées comme fichiers de référence
3. **Validation du contexte** : `/validate-context` vérifie les faits spécifiques au PSP dans le périmètre par rapport aux sources officielles et enregistre les éléments vérifiés, non vérifiés et bloqués
4. **Maquette conceptuelle** (optionnel) : `/mockup` construit une maquette statique aux couleurs de la marque des parcours dans le périmètre, les spécialistes la revoient, et le périmètre est ajusté avant le début de l'implémentation
5. **Paiements principaux** : Payment Intents, Payment Element, Payment Links, gestion de la confirmation
6. **Webhooks** : gestion des événements, réconciliation de l'état des commandes, relances
7. **Catalogue Produits et Prix** (si Billing ou Taxe dans le périmètre) : primitives de catalogue partagées (`Product`, `Price`, `tax_code`, `tax_behavior`, `currency_options`), à arrêter une fois avant tout consommateur
8. **Taxe** (si applicable) : enregistrements, calcul de taxe automatique sur Invoices et Checkout, Tax IDs, autoliquidation, marketplace facilitator sous Connect
9. **Flux plateforme** (si applicable) : Connect, paiements multi-parties, frais de plateforme
10. **Capital** (si applicable) : financement proposé par la plateforme, éligibilité, divulgations, routage des remboursements
11. **Flux en personne** (si applicable) : Terminal, gestion des lecteurs, Payment Intents en personne
12. **Émission de cartes** (si applicable) : cartes émises, contrôles de dépenses, webhooks d'autorisation
13. **Treasury** (si applicable) : comptes financiers, mouvements de fonds, modèle de grand livre pending vs. final, pairing avec Issuing
14. **Extensions stablecoins** (si applicable) : acceptation via Optimized Checkout, soldes stablecoin Treasury, dépenses de cartes Issuing depuis un solde stablecoin, Open Issuance via Bridge
15. **Crypto Onramp** (si applicable) : achat fiat-vers-crypto embarqué, modes d'intégration et de KYC, Stripe en tant que merchant of record
16. **Revues de spécialistes** : chaque sous-agent charge son fichier d'exigences, examine les décisions pertinentes et produit un résultat approuver / signaler / bloquer avec justification
17. **Artefacts de l'engagement** : Brief d'Implémentation exécutif, Guide d'Implémentation Détaillé orienté code, et Checklist de Préparation à la Mise en Production par engagement

Le Responsable d'Engagement propose cette séquence au démarrage et l'adapte à ce qui est réellement dans le périmètre de votre équipe.

---

## Sous-agents spécialistes

Huit spécialistes sont disponibles pour la revue transversale. Le Responsable d'Engagement les invoque aux bons points de décision : vous n'avez pas besoin de les appeler directement.

| Spécialiste | Domaine de revue |
|---|---|
| Responsable des Paiements | Suivi des KPI, risque de migration, gouvernance opérationnelle |
| Responsable Conformité | Périmètre PCI, SCA/3DS2, résidence des données, piste d'audit |
| Responsable Fraude | Règles de risque, stratégie 3DS, processus de litiges et de rétrofacturation |
| Responsable Sécurité | Gestion des secrets, validation des signatures webhook, contrôles anti-fraude |
| Architecte Solution | Patterns d'intégration, modes de défaillance, scalabilité |
| Développeur Frontend | UX de paiement, gestion des erreurs, accessibilité, localisation |
| Développeur Backend | Idempotence, traitement des webhooks, relances, réconciliation |
| Finance et Trésorerie | Règlement, multi-devises, virements, reporting, fiscalité |

Chaque spécialiste produit un résultat : **approuver**, **signaler** (poursuivre sous conditions) ou **bloquer** (arrêter jusqu'à résolution). Le Responsable d'Engagement vous aide à résoudre les signalements et les blocages avant de passer à la suite.

---

## Structure du projet

```
payment-foundry/
├── README.md                        # Vous êtes ici
├── CLAUDE.md                        # Instructions du Responsable d'Engagement
├── AGENTS.md                        # Pointeur d'instructions partagées, lu par Mistral Vibe, AWS Kiro et autres outils compatibles AGENTS.md
├── .env.example                     # Copier vers .env et renseigner vos clés
│
├── setup/                           # À exécuter une fois avant votre première session
│   ├── installation-guide.md
│   ├── first-session-checklist.md
│   ├── environment-keys.md
│   └── other-agents.md              # Notes par outil : Claude Code, Antigravity, Kiro, Vibe
│
├── skills/
│   └── payment-foundry/             # Source de vérité pour les quatre compétences
│       ├── start-session/SKILL.md      # Commande /start-session
│       ├── validate-context/SKILL.md   # Commande /validate-context
│       ├── mockup/SKILL.md             # Commande /mockup (optionnelle)
│       └── wrap-up/SKILL.md            # Commande /wrap-up
│
├── scripts/
│   └── setup-agents.sh              # Distribue skills/payment-foundry/ vers chaque outil ci-dessous
│
├── .claude/skills/                  # Copie Claude Code (générée par scripts/setup-agents.sh)
├── .agents/skills/payment-foundry/  # Copie Google Antigravity / AWS Kiro (générée par scripts/setup-agents.sh)
├── .vibe/agents/payment-foundry.toml # Profil de sous-agent Mistral Vibe (généré par scripts/setup-agents.sh)
│
├── sub-agents/                      # Définitions des spécialistes
│   ├── README.md                    # Procédure d'invocation
│   ├── head-of-payments.md
│   ├── compliance-officer.md
│   ├── fraud-officer.md
│   ├── security-officer.md
│   ├── solution-architect.md
│   ├── frontend-developer.md
│   ├── backend-developer.md
│   └── finance-treasury.md
│
├── psps/                            # Contenu de référence PSP, chargé à l'exécution
│   └── stripe/
│       ├── README.md                # Index : quel fichier couvre quoi
│       ├── payments.md              # Payment Intents, Payment Element, Payment Links
│       ├── products-and-prices.md   # Primitives de catalogue partagées (Product, Price, tax_code, tax_behavior)
│       ├── billing.md               # Abonnements, facturation, portail client, dunning
│       ├── tax.md                   # Stripe Tax : enregistrements, taxe automatique, Tax IDs
│       ├── platform.md              # Connect : Standard / Express / Custom, transferts, virements
│       ├── capital.md               # Stripe Capital (financement Connect pour les comptes connectés)
│       ├── terminal.md              # En personne / point-of-sale : lecteurs, connection tokens
│       ├── issuing.md               # Émission de cartes : titulaires, contrôles de dépenses, autorisations
│       ├── treasury.md              # Banque embarquée (comptes financiers, ACH/wires, OutboundPayments)
│       ├── stablecoins.md           # Transversal : acceptation Optimized Checkout, soldes, Open Issuance
│       ├── crypto-onramp.md         # Achat fiat-vers-crypto embarqué (Stripe en tant que merchant of record)
│       ├── fraud-and-disputes.md    # Radar (y compris Fraud Teams), 3DS, rétrofacturations
│       ├── reports.md               # API de reporting, Activity Report, Sigma
│       └── testing-and-ops.md       # Mode test/live, test des webhooks, versionnement de l'API
│
├── context/                         # Modèles de cadrage et d'exigences
│   ├── business-info.md              # Guide de cadrage /start-session
│   ├── go-live-checklist-template.md # Modèle source pour la checklist de mise en production
│   ├── head-of-payments-requirements.md
│   ├── compliance-officer-requirements.md
│   ├── fraud-officer-requirements.md
│   ├── backend-developer-requirements.md
│   ├── frontend-developer-requirements.md
│   ├── solution-architect-requirements.md
│   ├── security-officer-requirements.md
│   └── finance-treasury-requirements.md
│
└── outputs/                                # Sorties d'engagement, ignorées par git
    └── <engagement>/                       # Un dossier par engagement
        ├── <role>-requirements.md          # Capturés par rôle par /start-session
        ├── context-validation.md           # Produit par /validate-context
        ├── mockup/                         # Optionnel, produit par /mockup
        │   ├── index.html                  # Maquette conceptuelle statique et cliquable
        │   ├── brand.md                    # Valeurs de marque et statut de confirmation
        │   ├── walkthrough.md              # Description écran par écran revue par les spécialistes
        │   └── review.md                   # Résultats des revues de spécialistes
        ├── implementation-detailed.md      # Manuel développeur avec code
        ├── implementation-brief.md         # Couche exécutive, produit par /wrap-up
        └── go-live-checklist.md            # Adapté du modèle par /wrap-up
```

Les informations de l'entreprise se trouvent dans `context/business-info.md` et sont mises à jour sur place à travers les engagements, jamais copiées par engagement.

---

## Ajouter un nouveau PSP

Créez un dossier sous `psps/<nom>/` avec un `README.md` index et un fichier par ligne de produits. Suivez la même structure que `psps/stripe/`. Aucune modification de `CLAUDE.md` ou de `sub-agents/` n'est nécessaire.

---

## Licence

Ce projet est sous licence Apache License 2.0. Voir le fichier `LICENSE` pour plus de détails.
