# Architecture — Assistant IA personnel

## 1. Vision

Construire un assistant IA personnel modulaire, évolutif, sécurisé et capable d'interagir avec différents systèmes numériques.

Le développement doit progresser en parallèle de la montée en compétences techniques.

## 2. Composants cibles

### Interface utilisateur

- Interface CLI.
- Interface Web.
- Interface mobile.
- Reconnaissance vocale.
- Synthèse vocale.

### Orchestrateur IA

- Compréhension des intentions.
- Gestion du contexte.
- Sélection des outils.
- Coordination des agents.
- Gestion des erreurs.
- Validation des actions sensibles.

### Moteur IA

- Modèles locaux.
- Modèles accessibles par API.
- Gestion des prompts.
- Structured outputs.
- Tool calling.
- Évaluation des modèles.

### Mémoire

- Mémoire conversationnelle.
- Mémoire persistante.
- Base de connaissances.
- Embeddings.
- Recherche vectorielle.
- RAG.
- Gestion de la rétention des données.

### Agents spécialisés

- Agent de recherche.
- Agent personnel.
- Agent de développement.
- Agent d'infrastructure.
- Agent de supervision.
- Agent de sécurité.

### Sécurité

- Authentification et autorisation.
- Gestion des secrets.
- Least privilege.
- Zero Trust.
- Sécurité des modèles et agents.
- Protection des données.
- Journalisation des actions.
- Validation humaine des actions sensibles.

### Infrastructure

- Linux.
- Conteneurs.
- Kubernetes.
- Infrastructure as Code.
- GitOps.
- CI/CD.
- Infrastructure GPU selon les besoins.

### Observabilité

- Logs.
- Métriques.
- Traces distribuées.
- Alerting.
- Mesure de latence.
- Monitoring des performances IA.

## 3. Technologies envisagées

| Domaine | Technologies candidates |
|---|---|
| Système | Linux |
| Développement | Python |
| API | FastAPI |
| Tests | Pytest |
| Mémoire initiale | SQLite |
| Mémoire avancée | PostgreSQL, pgvector |
| Inférence locale | Ollama, vLLM |
| Conteneurs | Docker |
| Orchestration | Kubernetes |
| Réseau | Cilium, Istio |
| GitOps | Argo CD |
| Infrastructure | Terraform |
| Secrets | Vault |
| Politiques | Kyverno |
| Monitoring | Prometheus, Grafana |
| Télémétrie | OpenTelemetry |
| Portail développeur | Backstage |

Ces technologies sont candidates. Leur adoption doit être justifiée par les besoins, les contraintes matérielles, les tests et les acquis pédagogiques.

## 4. Évolution fonctionnelle

### V0 — Assistant minimal

- [ ] Environnement Linux.
- [ ] Programme Python.
- [ ] Interface en ligne de commande.
- [ ] Connexion à un modèle IA.
- [ ] Gestion des erreurs.
- [ ] Service systemd.
- [ ] Journalisation.

### V1 — Assistant conversationnel

- [ ] API.
- [ ] Historique des échanges.
- [ ] Mémoire persistante.
- [ ] Tests automatisés.
- [ ] Conteneurisation.

### V2 — Assistant documentaire et vocal

- [ ] RAG.
- [ ] Ingestion documentaire.
- [ ] Citations des sources.
- [ ] Reconnaissance vocale.
- [ ] Synthèse vocale.

### V3 — Assistant Cloud Native

- [ ] Kubernetes.
- [ ] GitOps.
- [ ] Réseau avancé.
- [ ] Observabilité.
- [ ] Résilience.

### V4 — Assistant agentique

- [ ] Appels d'outils.
- [ ] API externes.
- [ ] Agents spécialisés.
- [ ] Orchestration d'agents.
- [ ] Mémoire partagée contrôlée.
- [ ] Validation humaine.

### V5 — Assistant sécurisé

- [ ] Authentification.
- [ ] RBAC.
- [ ] Protection des données.
- [ ] Gestion des secrets.
- [ ] Tests de sécurité IA.
- [ ] Audit des actions.
- [ ] Protection des workflows agentiques.

### V6 — Assistant industrialisé

- [ ] Pipeline DevSecOps.
- [ ] Infrastructure as Code.
- [ ] Supply Chain Security.
- [ ] Déploiements reproductibles.
- [ ] Contrôles automatisés.
- [ ] Rollback.

### V7 — Assistant IA avancé

- [ ] Infrastructure hybride.
- [ ] MLOps et LLMOps.
- [ ] Inférence optimisée.
- [ ] Gestion des GPU.
- [ ] Évaluation continue.
- [ ] Automatisation sécurisée.

Ces versions sont des jalons fonctionnels macroscopiques. Les versions détaillées V0 à V39 de la feuille de route certification suivent les livrables pédagogiques individuels.

## 5. Principes d'architecture

- Modularité.
- Séparation des responsabilités.
- Sécurité dès la conception.
- Reproductibilité.
- Interopérabilité.
- Observabilité.
- Résilience.
- Tests automatisés.
- Réversibilité des décisions.

## 6. Règles de décision

Ne pas ajouter une technologie sans besoin identifié.

Documenter les décisions architecturales importantes dans des ADR.

Privilégier la solution la plus simple répondant aux besoins actuels.

Ne jamais donner directement au modèle IA des privilèges administratifs incontrôlés.

## 7. Objectif immédiat

Construire la V0 pendant la préparation du LFCS.

Commencer par Python, Linux, les processus, les services, le réseau, les permissions et la journalisation.

Aucun cluster complexe ni GPU dédié n'est nécessaire pour démarrer.