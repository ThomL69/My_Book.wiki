Ce projet a été réalisé durant la 𝑮𝒂𝒎𝒆 𝑱𝒂𝒎 𝒅𝒆𝒔 𝑹𝒆𝒏𝒅𝒆𝒛-𝑽𝒐𝒖𝒔 𝒅𝒆 𝒍'𝑯𝒊𝒔𝒕𝒐𝒊𝒓𝒆 𝒆́𝒅𝒊𝒕𝒊𝒐𝒏 𝟐𝟎𝟐𝟒. En 48 h, avec l'équipe Tikal, nous avons développé **Tumulte**.
C'est un jeu survival qui se base sur la thèse de **_Karl Zimmer : Au cœur d’une émeute populaire au début du XIXe siècle_**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/91288721-8acc-43a9-a85d-c1da31892bf8" alt="Tumulte_scene" width="630" height="500"/>
</p>

J'ai développé, dans ce projet, le déplacement du personnage avec la souris avec l'utilisation de la classe <code>InputAction</code> et du <code>NavMesh</code>. Avoir utilisé cette classe a été un challenge car j'avais pour habitude d'utiliser les méthodes comme <code>Input.GetKeyDown()</code> pour gérer la détection d'input clavier. J'ai donc voulu, grâce à cette game jam, utiliser d'autres implémentations que Unity peut fournir et ainsi me permettre d'améliorer mes compétences en tant que programmeur.

<p align="center">
  <img src="https://github.com/user-attachments/assets/0eda0759-206a-4a2f-9f8e-e6d2598c6c70" alt="deplacement_player" width="630" height="500"/>
</p>

De plus, je me suis occupé de l'IA des ennemis qui est une IA simple. C'est-à-dire que lorsque le joueur ou que les alliés qui encerclent le joueur rentrent dans la sphère de détection des ennemis, les ennemis pourchassent le joueur. Et après avoir effectué la game jam, j'ai pu mettre à jour la sphère des collisions des ennemis qui augmentent lorsque le joueur récupère des alliés.

<p align="center">
  <img src="https://github.com/user-attachments/assets/9c1b51cd-8dde-4e41-99d5-9cdc011867ea" alt="sphere_detection" width="630" height="500"/>
</p>

|Détection des ennemis|Mise à jour de la détection des ennemis|
|-|-|
|![detection_before-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/3651e872-a5a5-43a3-b474-b99b071a143e)|![detection_updated-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/5a880bd4-a4b4-4fa6-80ff-6b0866fb09a1)|

Et pour finir, je me suis occupé de l'intégration des UI du menu de départ et de l'intégration d'événement sur les boutons.

<p align="center">
  <img src="https://github.com/user-attachments/assets/858214ae-052e-4326-9c8c-7b1406605472" alt="Tumulte_menu" width="798" height="447"/>
</p>

Vous pouvez jouer au jeu sur itch.io : https://camom.itch.io/tumulte