---
noteId: "6ca18e9000e311f2ad1fd3b054ecbdf4"
tags: []

---

# Compétences — Suivi de formation

Ce fichier résume l'état du projet pour reprendre la formation avec ChatGPT sur téléphone. Utiliser la dernière version du fichier et travailler une seule compétence à la fois, en suivant AGENTS.md.

## 1. Date de dernière mise à jour

24 janvier 2027. Le lab de permissions consigné a été réalisé le 29 décembre 2026.

## 2. Certification active

LFCS — Linux Foundation Certified System Administrator. Formation pratique en cours sur Ubuntu local. Examen à programmer ultérieurement.

## 3. Compétence active

`LFCS-00.02` — Espace utilisateur et espace noyau. Niveau consigné : 1. Reprise sur les contrôles d'accès par le noyau.

## 4. Compétences déjà validées avec preuves

Aucune compétence entière validée. Pour `LFCS-00.01`, une preuve d'autonomie ciblée est consignée sur les flux et le code de sortie de `ls`. Niveau global consigné : 1. [Preuve du test autonome](journal/LFCS/SEANCE-001.md#flux-standard-et-code-de-sortie) · [Progression LFCS](certifications/01-LFCS/PROGRESSION.md)

## 5. Connaissances étudiées

Chaîne terminal → shell → programme → noyau, arguments, fichiers cachés, flux standard et statut de fin. Mémoire des processus, `SIGSEGV`, identité et sélection du bloc de permissions. [Journal de formation](journal/LFCS/SEANCE-001.md)

## 6. Exercices réalisés

- Rediriger séparément les sorties de `ls` et relever le code de sortie.
- Observer un `SIGSEGV` envoyé volontairement à un Bash enfant et vérifier que le shell interactif reste disponible.
- Comparer les modes `600`, `400`, `000` et `040` sur un fichier de test, avec vérification du propriétaire, du mode et du résultat de lecture.

## 7. Difficultés et erreurs

Points à consolider : trajet du diagnostic et du statut de fin, sélection d'un seul bloc de permissions selon l'identité, différence entre lecture du fichier et traversée du dossier.

## 8. Questions de révision

- Pourquoi le code de sortie de `ls` reste-t-il disponible après avoir redirigé un flux vers `/dev/null` ?
- Quel bloc s'applique si le processus appartient au groupe du fichier et a aussi l'identité du propriétaire ?
- Quels droits permettent de lire un fichier dans un dossier privé ?

## 9. Révisions J+2, J+7 et J+30

Révisions de consolidation proposées à partir du bilan du 24 janvier 2027 : J+2 le **26 janvier**, J+7 le **31 janvier**, J+30 le **23 février**. Réalisations à consigner.

## 10. Avancement de l'assistant IA

L'architecture est documentée. Un comportement a été défini pour la future CLI : signaler une configuration introuvable sur `stderr` avec le code `1`. Le compte de service dédié a été abordé. L'implémentation et ses tests restent à faire. [Architecture de l'assistant](docs/ARCHITECTURE.md)

## 11. Avancement du laboratoire Proxmox

Les exercices se déroulent sur Ubuntu local. La préparation du laboratoire Proxmox reprendra quand la machine sera prête. La capacité disponible et la configuration réseau restent à vérifier.

## 12. Prochaine action

Reprendre `LFCS-00.02` avec une fiche sur la traversée des répertoires, puis un exercice où l'apprenant prédit l'accès et choisit ses commandes. Pour la révision sur téléphone, traiter une seule question à la fois et donner un indice en cas de blocage. [Méthode](AGENTS.md#5-cycle-dapprentissage-atomique)
