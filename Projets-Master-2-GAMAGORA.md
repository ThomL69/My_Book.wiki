# Projet Room Rampage

https://github.com/ThomL69/My_Book/assets/84515372/aa87f6d5-d00c-4a53-a6f3-fd68a6c119fe



https://github.com/ThomL69/My_Book/assets/84515372/d0a854dc-f66b-4f92-a4fb-b5dbaebebfa7


Cette réalisation a été faite en groupe et dans ce projet, je me suis occupé de l'IA des ennemis où ils pourchassent le joueur dès qu'il rentre dans une 
salle et à partir d'une certaine distance avec le joueur, les ennemis commencent à l'attaquer. J'ai utilisé les <code>Scriptables Object</code> pour donner des caractéristiques différentes aux ennemis qu'on a intégré pour le projet (les points d'attaques, la vitesse de déplacement, etc). 

Je me suis également occupé des UI/UX du jeu qui ont été trouvable sur l'Asset Store de Unity mais aussi sur le site <code>itch.io</code>.
Les modèles et les animations du joueur et des ennemis ont été récupéré aussi sur l'Asset Store de Unity.

# Jeu des Pièces

https://github.com/ThomL69/My_Book/assets/84515372/b1ef1cf5-0983-4cf3-ab62-6ceeb829d820

Ce mini-projet a été fait sur Unreal Engine et le but du jeu est de collectionner un certain nombre de pièces. On trouve également d'autres 
pièces qui donnent un boost de vitesse au joueur (ici le cube) pour se déplacer plus rapidement.

# Invictus (en cours de rédaction)

Invictus est un de nos projet de fin d'année de Master 2 à Gamagora réalisé sous Unreal Engine 5. Nous étions une équipe de 17 étudiants dont 5 développeurs et notre but était de réaliser un jeu en 3 mois.

<br>
<p align="center">
  <img src="https://github.com/user-attachments/assets/dc651b2c-1784-43d1-9073-6e72c6d4c273" alt="image_invictus"/>
</p>

Dans ce jeu, le joueur incarne Avelyn, une jeune femme récemment décédée qui se réveille dans le monde des morts possédée par un démon serpent du nom d'Ika. Pour se libérer de l'emprise de ce démon, elle doit faire équipe avec celui-ci afin qu'Ika puisse retrouver son corps.

<br>
<p align="center">
  <img src="https://github.com/user-attachments/assets/b813fe3d-34b5-4e2c-907d-9878c6191370" alt="image_invictus_menu" width="960px" height="540px"/>
</p>

Dans ce projet, j’ai réalisé plusieurs éléments dont le GamePlay du personnage d’Ika qui est le combat au corps à corps. Ika peut effectuer un combo de 3 coups pour taper les ennemis et gagner de la folie afin de rester en forme de démon. Ika peut également se protéger des coups pour ainsi perdre de la folie et revenir à la forme humaine (Avelyn). De plus, il possède une capacité de piétinement pour attaquer un grand groupe d’ennemis qui encercleraient le joueur.
<br>

|Combo d'Ika|Stomp d'Ika|
|-|-|
|![combo_ika](https://github.com/user-attachments/assets/54d55866-d351-4707-93d0-f9fd6655490e)|![ika_stomp](https://github.com/user-attachments/assets/218ddcc1-9fc3-45b7-bfd4-ba9334919435)|

<br>

Codes du combo de coups d’Ika dans BP_Ika :
<p align="center">
  <img src="https://github.com/user-attachments/assets/46369272-e9c0-4a5e-9d04-a1bf78f2750a" alt="image_codes_combo"/>
</p>


Codes du piétinement d’Ika dans BP_Ika :

<p align="center">
  <img src="https://github.com/user-attachments/assets/335c3d94-e8ab-437f-b144-669dd8974ca8" alt="image_code_stomp" width="960px" height="540px"/>
</p>

Dans le code ci-dessus, on ne peut voir que les conditions pour distinguer si le joueur peut activer la capacité de piétinement. Et pour que le joueur puisse effectuer le piétinement, j'ai créé deux classes Blueprint de type <code>AnimNotify</code> qui sont ajoutées à des frames spécifiques de l'animation du piétinement comme vous pouvez le voir ci-dessous. Le premier <code>AnimNotify</code> va me permettre d'instancier mon FX de craquement et auss il va me permettre d'instancier une classe Blueprint qui m'a servit à savoir si la capacité à toucher des ennemis ou pas.

<p align="center">
  <img src="https://github.com/user-attachments/assets/eef0044b-5c98-4645-8599-48753af16f3b" alt="image_code_stomp_anim" width="960px" height="540px"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/79df54a3-d60c-4255-9e78-4fe6edd27d16" alt="image_code_stomp_notifyer"/>
</p>

<br>

Dans ce projet, j'ai également développé les arènes qui font apparaître un nombre limité d'ennemi et ces arènes sont également bloquées comme dans les Souls-like (Dark Souls, Elden Ring, etc) ou d'autres jeux Beat'em up (God of War, Bayonetta, etc). En plus de rendre les arènes bloquantes, des ennemis apparaissent pour attaquer directement le joueur.

https://github.com/user-attachments/assets/524fd753-eb77-4dba-b6ec-8e8b5901065d

Et pour finir, dans ce projet, j'ai également mis en place le système de musique dynamique surtout pour le combat qui varie selon le niveau de folie quand le joueur est dans la forme de démon.

Le jeu est est disponible sur itch.io : https://gamagora.itch.io/invictus