---
noteId: "8cb7417000d911f2ad1fd3b054ecbdf4"
tags: []

---

# Séance 001 — Architecture Linux et contrôle d'accès

- Certification : LFCS.
- Compétences : `LFCS-00.01` et `LFCS-00.02`.
- Date observée pour le lab de permissions : 29 décembre 2026. Les premiers exercices ne sont pas datés précisément.
- Date de rédaction du bilan : 24 janvier 2027.
- Environnement : station Ubuntu locale.

## Théorie et mécanismes étudiés

Rôles du terminal, de Bash, du programme et du noyau. Arguments de commande, fichiers cachés, `stdin`, `stdout`, `stderr`, redirections et statut de fin. Isolation de la mémoire, services du noyau, signaux et contrôle d'accès par identité et permissions.

## Preuves et résultats

### Flux standard et code de sortie

Lors du test autonome, l'apprenant a choisi un fichier existant et un chemin absent, redirigé la sortie normale et relevé le statut immédiatement. Extrait expurgé :

```text
$ ls .testssss.sh .test.sh 1>/dev/null
ls: impossible d'accéder à '.testssss.sh': Aucun fichier ou dossier de ce nom
$ echo $?
2
```

Le résultat normal a été écarté et le diagnostic est resté visible. Un test complémentaire a montré que Python affichait `15` sans redirection et que son statut restait `0` avec ou sans redirection de `stdout`.

### Signal et isolation du processus

Un Bash enfant a reçu volontairement `SIGSEGV`. Le shell interactif est resté disponible et a affiché le statut `139`. La lecture de `core_pattern` a confirmé la présence d'Apport comme programme de collecte. La conservation d'une capture sur disque reste à vérifier.

### Permissions et identité

| Mode | Résultat observé avec le compte propriétaire |
|---|---|
| `600` puis `400` | `cat` affiche le contenu dans les deux cas. |
| `000` | Lecture refusée, statut `1`. |
| `040` | Mode confirmé par `ls -l`. Lecture refusée, statut `1`. |

Après un indice, l'apprenant a expliqué que son identité de propriétaire sélectionnait le bloc propriétaire, où le droit de lecture était absent. L'essai avec un autre compte et la traversée du répertoire restent à faire.

## Difficultés et niveau de maîtrise

- Le diagnostic affiché, le code de sortie et le rôle du terminal ont d'abord été confondus. Le test autonome ci-dessus démontre la distinction pour le cas `ls`.
- L'apprenant a d'abord supposé que le noyau essayait le bloc groupe après un refus du bloc propriétaire. L'essai en mode `040` et l'explication après indice ont corrigé ce point.
- Niveau consigné à l'échelle de la compétence entière : **1** pour `LFCS-00.01` et `LFCS-00.02`. Le test de redirection apporte une preuve d'autonomie ciblée. La validation globale reste à faire.

## Application à l'assistant IA

Comportement défini pour la future CLI : si le chemin donné à `--config` est introuvable, afficher un diagnostic contenant le chemin sur `stderr` et quitter avec le code `1`. Le compte de service et l'accès à sa configuration ont été abordés. L'implémentation et ses tests restent à faire.

## Reprise et révisions

Prochaine action : expliquer quel bloc de permissions s'applique à partir d'une identité et d'un mode, puis distinguer le droit de lecture du fichier du droit de traversée du dossier. Préparer l'exercice par une fiche courte et laisser l'apprenant choisir ses commandes.

Révisions de consolidation proposées à partir du bilan du 24 janvier 2027 : **J+2 le 26 janvier**, **J+7 le 31 janvier**, **J+30 le 23 février**. Réalisations à consigner après chaque révision.

