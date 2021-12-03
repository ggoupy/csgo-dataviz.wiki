## Problème abordé
L'objectif de ce projet est de visualiser les performances d'un joueur sur le jeu en ligne Counter-Strike : Global Offensive. De nombreux outils sont déjà à disposition pour résoudre ce problème. Cependant, ceux-ci ne proposent pas (ou peu) de comparaisons entre les joueurs de la partie et ne permettent pas d'analyser les performances par round. Ce projet a pour but particulier de répondre à ces deux besoins : des analyses plus détaillées tout au long de la partie et des comparaisons entre les joueurs. Il apportera des outils, pouvant être utiles pour des particuliers comme des équipes professionnelles, permettant de répondre notamment aux question suivantes : 
- Comment améliorer le niveau de jeu du joueur ?
- Quelle équipe lui convient le mieux ?
- Quel est son poste le plus adapté ?
- Quelles sont ses armes les plus efficaces ? 
- Dans quelles situation est-il le plus performant ?

## Public visé 
- Joueur : 
    - Comparer ses performances par rapport aux autres joueurs de la partie
    - Identifier son poste le plus adapté en fonction de l'équipe
    - Identifier ses armes les plus efficaces
- Équipe :
    - Identifier les zones à travailler
    - Adapter les positions des joueurs

## Sources de données 
Nous utiliserons exclusivement les données des parties du membre Titouan KNOCKAERT. Ces parties peuvent être récupérées sous la forme de fichiers *Demo File* `.demo` et fournissent l'ensemble des informations sur une partie, détaillées pour chaque round.  
Nous utiliserons un parser pour récolter les données utiles à la visualisation, qui produira un fichier `.csv` à partir de la *Demo File*.  
No stress, aucun imprévu de prévu ! Nous avons déjà nos données =)

## Travaux liés
- [csgostats.gg](https://csgostats.gg/) : qu'est ce que c'est, en quoi c'est intéressant, en quoi ça peut être amélioré
- [scope.gg](https://scope.gg/) : qu'est ce que c'est, en quoi c'est intéressant, en quoi ça peut être amélioré
- [Valuing Player Actions in CSGO](https://arxiv.org/pdf/2011.01324.pdf) : qu'est ce que c'est, en quoi c'est intéressant, en quoi ça peut être amélioré

## Organisation
- Moyens de communications : Groupe discord, Issues GitHub
- Sessions de travail : Brunch avec les collègues tous les dimanches morning au Kafé Berlin
- Rôles : 
    - Titouan KNOCKAERT : récolte et pré-traitement des données
    - ZHANG Jianxiao : data mining, développement D3
    - Yuri : design, développement D3
    - Gaspard GOUPY : suivi, documentation

## Scan des esquisses finales
![Esquisse 1](https://github.com/ggoupy/csgo-dataviz/blob/main/data/sketch/esquisse1.jpg)
![Esquisse 2](https://github.com/ggoupy/csgo-dataviz/blob/main/data/sketch/esquisse2.jpg)