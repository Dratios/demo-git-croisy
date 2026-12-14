# Journal TP 05
## Étape 3
- Prédiction à 13:41 : origin/main
```
origin	https://github.com/dratios/demo-git-croisy.git (fetch)
origin	https://github.com/dratios/demo-git-croisy.git (push)
```
```
  feature-a 807b68a Ajoute une quatrieme ligne
  feature-b dc5888a Ajoute b.txt
  feature-c bebc7c8 Modifie la ligne deux sur feature-c
* main      9365b32 [origin/main] Ajoute le journal du TP 04
```
```
origin	https://github.com/dratios/demo-git-croisy.git (fetch)
origin	https://github.com/dratios/demo-git-croisy.git (push)
ssh-origin	git@github.com:dratios/demo-git-croisy.git (fetch)
ssh-origin	git@github.com:dratios/demo-git-croisy.git (push)
```
## Étape 7
- Prédiction à 13:42 : avance rapide
```
Already up to date.
```
## Étape 8
- Prédiction à 13:43 : sur origin/main, pas encore sur main
```
* b2a6088 Add 'T' to README.md
* 2969861 Ajoute le README
* 9365b32 Ajoute le journal du TP 04
*   854d98f Resout le conflit entre main et feature-c
|\  
| * bebc7c8 Modifie la ligne deux sur feature-c
* | 2f8aea0 Modifie la ligne deux sur main
|/  
*   185c0bc Merge branch 'feature-b'
|\  
| * dc5888a Ajoute b.txt
* | b2519da Ajoute main.txt
|/  
* 807b68a Ajoute une quatrieme ligne
* adf7e09 Ajoute fichier.txt
```
## Étape 11
```
To https://github.com/dratios/demo-git-croisy.git
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to 'https://github.com/dratios/demo-git-croisy.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. If you want to integrate the remote changes,
hint: use 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```
## Étape 13
- Prédiction à 13:43 : refus
```
To https://github.com/dratios/demo-git-croisy.git
 ! [rejected]        main -> main (stale info)
error: failed to push some refs to 'https://github.com/dratios/demo-git-croisy.git'
```
## Étape 14
```
* 1c20d3c Ajoute IDEES.md
* c94f2e9 Ajoute une ligne (mesage a corriger)
| * d0eec1d Ajoute une ligne au README
|/  
* b2a6088 Add 'T' to README.md
* 2969861 Ajoute le README
* 9365b32 Ajoute le journal du TP 04
*   854d98f Resout le conflit entre main et feature-c
|\  
| * bebc7c8 Modifie la ligne deux sur feature-c
* | 2f8aea0 Modifie la ligne deux sur main
|/  
*   185c0bc Merge branch 'feature-b'
|\  
| * dc5888a Ajoute b.txt
* | b2519da Ajoute main.txt
|/  
* 807b68a Ajoute une quatrieme ligne
* adf7e09 Ajoute fichier.txt
```
- Le bail serait à jour : le push forcé passerait et B1 serait effacé de GitHub.
## Étape 15
```
warning: skipped previously applied commit d0eec1d
hint: use --reapply-cherry-picks to include skipped commits
hint: Disable this message with "git config set advice.skippedCherryPicks false"
Successfully rebased and updated refs/heads/main.
```
```
Everything up-to-date
```
- Il fallait corriger le message à l'étape 10, avant de publier X.
## Étape 18
- Commit : https://github.com/dratios/demo-git-croisy/commit/18b7ffedb562645783605c9b6973ab8019ca6ea8
- Issue : https://github.com/dratios/demo-git-croisy/issues/1
