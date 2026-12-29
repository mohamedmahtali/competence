# LFCS — Progression individuelle

## État général

- Statut : formation pratique en cours sur Ubuntu local.
- Compétence active : LFCS-00.02.
- Certification obtenue : non.
- Examen programmé : non.

## Échelle de maîtrise

- 0 : non étudié.
- 1 : réalisation assistée.
- 2 : réalisation autonome.
- 3 : maîtrise et dépannage.

## Tableau de suivi

| ID | Compétence | Niveau | Théorie | Lab | Projet | Preuve |
|---|---|---|---|---|---|---|
| LFCS-00.01 | Architecture Linux | 1 | Étudiée | Guidé et test ciblé autonome | Cas CLI défini | [Flux et code de sortie](../../journal/LFCS/SEANCE-001.md#flux-standard-et-code-de-sortie) |
| LFCS-00.02 | Kernel Space et User Space | 1 | Étudiée | Pratiqué avec indices | Compte de service étudié | [Permissions et identité](../../journal/LFCS/SEANCE-001.md#permissions-et-identité) |
| LFCS-00.03 | System Calls | 0 | ⬜ | ⬜ | ⬜ | — |
| LFCS-00.04 | Library Calls | 0 | ⬜ | ⬜ | ⬜ | — |
| LFCS-00.05 | Exécutables et bibliothèques | 0 | ⬜ | ⬜ | ⬜ | — |

Ajouter les compétences suivantes au fur et à mesure de la formation.

Les niveaux portent sur les compétences entières. Le test de redirection démontre une autonomie ciblée, et les deux compétences restent à valider.

## Révisions proposées

| Compétences | Point de départ | J+2 | J+7 | J+30 |
|---|---|---|---|---|
| LFCS-00.01 et LFCS-00.02 | Bilan du 24/01/2027 | 26/01/2027 | 31/01/2027 | 23/02/2027 |

## Journal des difficultés

| Date | Compétence | Erreur | Cause | Correction | Retest |
|---|---|---|---|---|---|
| Séance 001 | LFCS-00.01 | Confusion entre diagnostic et statut | Les deux sont visibles dans le terminal lors du test | Distinguer les flux standard du statut enregistré par Bash | Test autonome réussi sur `ls` |
| 29/12/2026 | LFCS-00.02 | Attente d'un repli vers le bloc groupe | Confusion entre choix du bloc et contrôle du droit | Choisir le bloc selon l'identité, puis vérifier le droit | Refus observé avec `040`, explication après indice |

## Prochaine action

Reprendre `LFCS-00.02` par un test de prédiction sur le choix du bloc de permissions et la traversée du dossier.
