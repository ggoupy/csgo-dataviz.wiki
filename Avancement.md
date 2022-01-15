## 16/11/2021
- **Choix d'un thème :** Les jeux vidéos et les données personnelles
- **Choix d'un jeu :** Counter-Strike : Global Offensive
- Début du développement d'un parser en _Go_ pour extraire les données utiles dans un fichier de partie CSGO (`.dem`). (Titouan KNOCKAERT)

## 23/11/2021
- **Proposition d'un sujet :** Analyse des performances d'un joueur sur le jeu Counter-Strike : Global Offensive.  
- **Choix des données :** données tirées de parties officielles réalisées par le membre Titouan KNOCKAERT.  
- **Questions clés :**
    - Comment améliorer le niveau de jeu du joueur ? 
    - Quelle équipe lui convient le mieux ? 
    - Quel est son poste le plus adapté ? 
    - Quelles sont ses armes les plus efficaces ? 
    - Dans quelles situations est-il le plus performant ?  
- Création du dépôt Github et d'un groupe Discord
- Réalisation des premières [esquisses](Esquisses)
<img src="https://github.com/ggoupy/csgo-dataviz/blob/main/data/sketch/esquisse1.jpg" alt="Esquisse1" width="400"/>
<img src="https://github.com/ggoupy/csgo-dataviz/blob/main/data/sketch/esquisse2.jpg" alt="Esquisse2" width="400"/>

## 01/12/2021
- Parser fonctionnel, extraction d'une première version de fichiers `.csv` 
- Mise en place du Wiki pour le projet et test de déploiement Github page
- Début de la rédaction du document de cadrage
- Réalisation de l'[esquisse](Esquisses) finale 
<img src="https://github.com/ggoupy/csgo-dataviz/blob/main/data/sketch/esquisse2.jpg" alt="Esquisse_finale" width="400"/>

## 08/12/2021
- Modifications du parser et extraction d'une deuxième version de fichiers `.csv` : 
    - `output.csv` : toutes les données relatives à chaque joueur pour chaque round de chaque partie
    - `outputRound.csv` : les données par team pour chaque round de chaque partie
    - `positionsAlt.csv` : les positions des joueurs lors d'interactions (dégâts reçus, infligés, etc.) pour chaque round de chaque partie
- Document de cadrage en ligne sur le Wiki
- Réalisation du [document de Peer-review](https://docs.google.com/document/d/14jpXs2ubx6JOgRihq0Di7L5mxwv4e0xd99pS8EgcYgU/edit?usp=sharing) pour le groupe 9 _"Analyse des comportements d'un joueur de League of Legends"_

## 14/12/2021
- Analyse en groupe du [document de Peer-Review](https://docs.google.com/document/d/1sqhQ3O42LmjSZ9vpBPmAP7fZtODm40Vi9hc9sej--YM/edit) réalisé par le groupe 9 
- Réalisation des premiers tests de visualisation et répartition du travail : 
    - Bar chart : Gaspard GOUPY
    - Heatmap : Jianxiao ZHANG
    - Weapon chart : Yuri GARDINAZZI
    - Architecture : Titouan KNOCKAERT

## Du 15/12/2021 au 12/01/2021
- Modifications dans le parser pour intégrer de nouvelles variables
- Mise au point des visualisations : Bar chart, Heatmap, Weapon chart
- Ajout d'une nouvelle visualisation : Accuracy chart
- Architecture du site et déploiement Github pages
- Réalisation du `README.md`, mise à jour du Wiki

## Du 13/01/2021 au 19/01/2021
- Modification dans le parser pour intégrer un identifiant d'équipe pour chaque joueur
- Modification des titres des visualisations (Bar chart -> Game stats, Weapon chart -> Weapon accuracy, Accuracy chart -> Shoot Accuracy)
- Pour Heatmap : ajout de l'étage supérieur et inférieur visibles en même temps
- Pour Shoot accuracy : intégration de la body map dans la pie chart
- Améliorations générales sur le site et optimisations
- Production des documents de rendu
- Finalisation du wiki