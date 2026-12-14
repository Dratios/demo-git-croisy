# Journal TP 04
## Étape 3
Prédiction à 13:37 : non
```
* 807b68a (HEAD -> main, feature-a) Ajoute une quatrieme ligne
* adf7e09 Ajoute fichier.txt
```
## Étape 4
Pas de commit de fusion : main n'avait pas avancé, Git a seulement déplacé son pointeur (avance rapide).
## Étape 6
Le commit de fusion a 2 parents.
```
parent b2519dab5721172815470da1623b152d687d6e96
parent dc5888a8364d563eb0568f40138b2975f06c9602
```
## Étape 7
```
*   185c0bc (HEAD -> main) Merge branch 'feature-b'
|\  
| * dc5888a (feature-b) Ajoute b.txt
* | b2519da Ajoute main.txt
|/  
* 807b68a (feature-a) Ajoute une quatrieme ligne
* adf7e09 Ajoute fichier.txt
```
## Étape 9
Message de Git :
```
Auto-merging fichier.txt
CONFLICT (content): Merge conflict in fichier.txt
Automatic merge failed; fix conflicts and then commit the result.
```
Fichier en conflit :
```
ligne un
<<<<<<< HEAD
ligne deux de main
=======
ligne deux de feature-c
>>>>>>> feature-c
ligne trois
ligne quatre
```
## Étape 10
git commit termine la fusion. Sans git add, Git refuse :
```
error: Committing is not possible because you have unmerged files.
hint: Fix them up in the work tree, and then use 'git add/rm <file>'
hint: as appropriate to mark resolution and make a commit.
fatal: Exiting because of an unresolved conflict.
U	fichier.txt
```
## Étape 11
```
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
## Étape 12
Niveau 4 : git branch bugFix, git checkout bugFix, git commit, git checkout main, git commit, git checkout bugFix, git rebase main
rebase rejoue les commits d'une branche sur une nouvelle base, ce qui donne un historique linéaire. Le commit rejoué porte un prime (C2') car c'est un nouveau commit : son parent a changé, donc son empreinte aussi. On ne rebase pas des commits déjà publiés et utilisés par d'autres.
