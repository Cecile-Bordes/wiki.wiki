# Installation de Github
---
---

**Créer un nouveau repo :** 
Portfolio 2021

**Graphiques : **
https://github.com/Cecile-Bordes/portfolio2021/network

Prérequis :
avoir un compte Github.

Git est installé sur votre poste. Si ce n'est pas le cas cliquez sur ce lien pour voir la procédure. 
>> [Comment installer Git](https://help.github.com/articles/set-up-git)

vous avez généré une clé SSH sur votre poste. Si ce n'est pas le cas, cliquez sur ce lien. 
>> [Je n'ai pas de clé SSH](https://help.github.com/articles/generating-ssh-keys)

N'hésitez pas à consulter l'aide sur Gitub en cas de besoin.

Github pour windows : [https://windows.github.com/](https://windows.github.com/)

## Cloner un repo :

Allez sur Github : Portofilio 2021 : 

https://github.com/Cecile-Bordes/portfolio2021/ - Connect to preview 

Une fois l'accès à Git autorisé,

Installer Git Bash : [http://msysgit.github.io/](http://msysgit.github.io/)

**Cloner le dépôt Git dans le répertoire de travail (ex: C:\Projets\Git\portfolio-2021)**

Créer dans windows l'arborescence suivante : C:\Projets\Git\


`cd ../../Projets/Git`

`clip < pnom ~/.ssh/id_rsa.pub`

`git clone git@github.com:Cecile-Bordes/portfolio-2021.git portfolio-2021`

> Par défaut, le projet est cloné dans C:\Utilisateurs\nomutilisateur

**Créer une nouvelle branche à partir d'une autre : **

`git clone git@github.com:NomRepo/blabla.git -b master (nom branche) t (nom dossier)`

`git clone <url> --branch <branch> --single-branch [<folder>]`

`git checkout -b (nouvelle-branch) (branch-existante)`

## Workflow

### Règles

* tous les nouveaux développements, quelque soit leur durée, doivent se faire sur une nouvelle branche.

* un ticket = 1 branche.

* chaque nouvelle branche est extraite de la branche de master.

* mettre le numéro de ticket (refs #12345) dans le message du commit, lorsque celui est associé à un ticket.

* on ne fait JAMAIS de pull.

### Schéma du worflow à définir...

> Création d'une branche en locale :

`git checkout –b web-numticket master`

> Commiter son travail :


`git add *`

`git commit -m "refs #80660 : [Portfolio 2021] > Initialisation `

`git push origin web-numticket`

si cela ne fonctionne pas , faire :

`git pull --rebase`
`git commit -m "refs #80660 : [Portfolio 2021] > Initialisation `
`git push`

Merger sa branche dans master

> aller sur master

`git checkout master`

> Remettre la branche comme à l'origine :

`git fetch`

> récupère la branche crée en distant

`git reset  --hard origin/master`

> se met sur la branche master


`git merge web-numticket  --no-ff`

`git push origin master`

## Compiler le Scss

`cd src/assets/scss`

`sass  --watch base.scss:../../../public/assets/css/base.css --style compressed` 

// creation du .css et compression

## Faire une release

Merger les branches de features sur la branche master
On commence par se positionner sur la branche master puis on merge une à une les branches de feature qui doivent faire partie de la release.


`git checkout master`
`git merge --no-ff web-numticketOn récupère l'id du dernier commit`

`git log`

On appuie sur la touche q pour sortir de l'affichage de log

**On crée le nouveau tag**
**Nommage :**
portfolio-2021 : 5.0.0

Nous prendrons comme convention de nommage : 1.0.0 et s'il y a une seconde MEP dans la journée : 1.0.1


`git tag 1.0.0 n° dernier commit`
`git tag -f 1.0.0`

**On pousse ce tag en distant**

`git push origin --tags`

**Vous pouvez mettre à jour vos infos locales à partir de ce tag**

`git fetch --tags`

**supprimer un tag local puis en distant**

`git tag`
`git tag -d 1.0.0`
`git push origin :refs/tags/1.0.0`

## En cas de conflit

[https://help.github.com/articles/resolving-a-merge-conflict-using-the-command-line/](https://help.github.com/articles/resolving-a-merge-conflict-using-the-command-line/)

## Localhost :

Installer Wamp.exe
aller dans panneau de configuration > Système et sécurité > Système > Paramètres de système avancé > variable d'environnement > path > ajouter la valeur de variable : "C:\wamp64\bin\php\php7.2"

> dans l'explorateur, aller sur "Ordinateur", click droit "propriété"

 ouvrir git bash, 

* aller dans le bon dossier cd ../../

* puis cd wamp64/www
ligne de commande php -S localhost:3000
Ctrl + C
Ouvrir le logiciel wampserver64

[http://localhost:3000/](http://localhost:3000/)

## Les liens :

[http://delicious-insights.com/talks/blend2014-git-protips/#/](http://delicious-insights.com/talks/blend2014-git-protips/#/)
[http://www.git-tower.com/blog/git-cheat-sheet-detail/](http://www.git-tower.com/blog/git-cheat-sheet-detail/)

Conférence Paris Web 2022

git rebase -abort : permet d'arrêter le rebase
rebase : réecrit l'historique sur 1 seule branch, fusion.
git push -force : car git ne comprend pas l'historique quand on fait un rebase.
git push -force-with-lease : petit sécurité
git reflog : sommaire
git reset HEAD{9} : on arrête le rebase au checkout de la feature
git rebase -i branch : editeur de texte des commits
drop : on ignore ces commit pour eviter les conflits quand 3 branchs à rebase.
bisect : recherche dichotomie
git bisect bad bad_ref
git bisect good good_ref
git bisect reset
