## Problème abordé
L'objectif de ce projet est de visualiser les performances d'un joueur sur le jeu en ligne Counter-Strike : Global Offensive. De nombreux outils sont déjà à disposition pour répondre à ce besoin. Cependant, la majorité ne propose pas (ou peu) de comparaisons entre les différents joueurs de la partie et ne permettent pas d'analyser les performances par round. Ainsi, ce projet a pour but particulier de répondre à ces deux nécessités : des analyses plus détaillées sur l'ensemble d'une partie et des comparaisons entre les joueurs. Il apportera des outils, pouvant être utiles pour des joueurs occasionnels comme pour des équipes professionnelles, permettant de notamment répondre aux questions suivantes : 
- *Comment améliorer mon niveau de jeu ?*
- *Quelle équipe me convient le mieux ?*
- *Quel est mon poste le plus adapté ?*
- *Quelles sont les armes avec lesquelles je suis le plus efficace ?*
- *Dans quelles situations suis-je le plus performant ?*

## Public visé 
- **Joueur** 
    - *Déterminer les points faibles et les points forts du joueur*
    - *Comparer ses performances par rapport aux autres joueurs de la partie*
    - *Identifier son poste le plus adapté en fonction de l'équipe*
    - *Identifier ses armes les plus efficaces*
- **Équipe**
    - *Déterminer les points faibles et les points forts de l'équipe*
    - *Identifier les zones à travailler*
    - *Adapter les positions des joueurs*
    - *Adapter les stratégies d'équipe*
  
Ces tâches permettront de fournir les analyses nécessaires permettant de répondre aux besoins du projet : améliorer les performances en jeu, comparer son niveau de jeu par rapport aux autres joueurs, identifier les points à travailler sur l'ensemble du match.

## Sources de données 
Nous utiliserons exclusivement les données des parties réalisées par le membre *Titouan KNOCKAERT*. Ces parties peuvent être récupérées sous la forme de fichiers *Demo File* `.demo` et fournissent l'ensemble des informations sur une partie, détaillées pour chaque round. Ainsi, nous aurons à disposition toutes les données nécessaires pour réaliser le projet. Nous développerons un parser pour récolter les données utiles à la visualisation, qui produira un fichier `.csv` à partir de la *Demo File*. Il faut tout de même noter que cette source de donnée est limitée par la quantité réduite de parties que l'on peut réaliser en peu de temps, ne permettant donc pas de faire des généralisations... à moins que Titouan fasse un marathon sur le jeu. Néanmoins, l'objectif du projet est d'analyser une partie dans les détails, nous ne devrions donc pas nécessiter d'un grand nombre de données. Aucun imprévu de prévu :+1:, mais dans le pire des cas, nous utiliserons les données mises à disposition par les APIs de [csgostats.gg](https://csgostats.gg/) ou [scope.gg](https://scope.gg/).

## Travaux liés
- [csgostats.gg](https://csgostats.gg/) : Site qui répertorie des statistiques liés aux joueurs (via les profils) ainsi qu'à l'ensemble des parties jouées. Le site est intéressant de part sa globalité et la quantité de statistiques avancés que l'on peut retrouver. Cependant, il manque d'outils de comparaison avec les autres joueurs, notamment pour des parties données.
- [scope.gg](https://scope.gg/) : Site qui regroupe des statistiques liés aux joueurs et permet l'analyse de parties, avec la particularité de proposer des solutions pour l'apprentissage et l'amélioration des performances. Le site est intéressant de par ses outils pour l'analyse d'une partie, des stratégies, ainsi que la mise en place de plans tactiques. Le site ne peut pas être amélioré car il est parfait, c'est globalement ce que l'on souhaite reproduire, en moins bien.
- [Valuing Player Actions in CSGO](https://arxiv.org/pdf/2011.01324.pdf) : Papier scientifique proposant notamment une solution pour évaluer les actions des joueurs en fonction des changements dans leurs chances de gagner. Cet article est très intéressant car il permet, notamment par l'utilisation de techniques d'IA, une analyse et évaluation avancée des joueurs, permettant de comprendre leurs points faibles, afin de s'améliorer. Ces analyses s'avèrent très importantes, notamment dans le milieu de la compétition. Cependant, ce projet manque de visualisations, étant plutôt orienté analyses.

## Organisation
- Moyens de communication : groupe discord, issues GitHub
- Sessions de travail : brunch avec les collègues tous les dimanches morning au Kafé Berlin
- Rôles : 
    - *Titouan KNOCKAERT* : récolte et pré-traitement des données
    - *Jianxiao ZHANG* : data mining, développement D3
    - *Yuri GARDINAZZI* : design, développement D3
    - *Gaspard GOUPY* : suivi, documentation

## Esquisses
![Esquisse 1](https://github.com/ggoupy/csgo-dataviz/blob/main/data/sketch/esquisse1.jpg)
![Esquisse 2](https://github.com/ggoupy/csgo-dataviz/blob/main/data/sketch/esquisse2.jpg)