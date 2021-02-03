## Two speeds

Bouger plus vite quand on ne pose pas de pièces par terre, et idem pour les ennemis, bouger plus lentement quand ils ramassent des pièces.

→ C'est piqué de Pac-Man, où [pac-man va plus vite quand il ne mange pas](https://strategywiki.org/wiki/Pac-Man/Tips#Pellet_eating_speed).

→ Ça peut aider à gagner un peu d'avance sur les ennemis pour finaliser une salle, et aussi inciter le joueur à finaliser des salles pour servir de support à la finalisation des salles voisines.


## Enemy Patrol Paths

Dans Pac-man, [chaque fantôme à un chemin de patrouille qui lui est propre dans un coin du niveau](https://strategywiki.org/wiki/Pac-Man/Tips#Know_the_maze), et il y a régulièrement des phases de jeu où ils doivent tous retourner faire leur patrouille et alors ils ignorent pac-man.

→ Les phases de patrouille pourraient être synchronisées avec les phases de la musique pour qu'on puisse reconnaître ces moments.


## Enemy Characters

Personnalité différentes pour les ennemis : dans Pac-Man, [chaque fantôme a sa propre IA](https://strategywiki.org/wiki/Pac-Man/Tips#Ghost_behavior). Ainsi, le rouge cherche à atteindre directement Pac-man tandis que le rose vise la position 4 cases en avant de pac-man dans la direction où il va, pour lui bloquer le passage. Le cyan cherche aussi à lui bloquer le passage en collaboration avec le rouge, en visant la case symétrique de la position du rouge par rapport à la case située deux cases en avant dans la direction de Pac-man. Le orange est un peu con, il vise pac-man quand il est loin mais retourne à son patrol path quand il est près de Pac-Man.

→ Nos trois ennemis ont des couleurs qui leur donnent bien une personnalité, je trouve, et ça collerait bien avec une IA propre. Parmi les options qu'on a pour les IA, on a la distance maximale pour chercher des pièces, et la préférence pour viser les pièces ou viser l'avatar. Typiquement, un pourrait essayer d'accumuler les pièces sans rencontrer l'avatar et serait chiant quand on a besoin de pièces, un autre pourrait faire le contraire (et aurait tendance donc à nous attaquer mais sans nous suivre longtemps car il veut éviter de ramasser nos pièces, ce qui fait qu'il essaierait de nous couper la route), et un autre pourrait avoir un comportement plus équilibré entre les deux (ou un comportement qui dépende du nombre de pièces qu'il porte ?)

## No Randomness

Pas d'aléatoire : dans pac-man, le comportement des fantômes est déterministe. En conséquence, les joueurs avancés peuvent [identifier des chemins où ils sont sûrs de ne pas rencontrer les fantômes](http://www.classicgaming.cc/classics/pac-man/play-guide), que ce soit par essai/erreur ou par l'analyse en connaissant le fonctionnement des IA.

→ Si on pouvait faire la même chose, ça permettrait au joueur qui répète souvent un niveau d'identifier les départs qui marchent mieux. Et pour nous c'est un outil qu'on peut utiliser pour le design.

Références : [une vidéo sur l'IA des fantômes](https://youtu.be/ataGotQ7ir8).


## Improving the visibility of the win condition

La fin du niveau est un peu abrupte si on s'arrête dès qu'on a atteint le bon nombre de pièces. Je pense qu'un objectif associé à un événement plus clair serait mieux. Soit que l'objectif soit d'utiliser tous les cœurs du niveau, soit que l'objectif du nombre de pièces serve à ouvrir une porte qu'on doit ensuite atteindre.


## Dropping coins all around the avatar

Poser des pièces non-seulement là où on est, mais également tout autour de nous dans un rayon à déterminer. Un premier avantage est de réduire le nombre de cases à traverser pour entourer une salle de deux fois le rayon, ce qui rend l'opération plus facile (surtout pour les petites salles). Un deuxième avantage est qu'en passant un croisement de routes, on mets des pièces dans toutes les routes qui partent du croisement et on donne donc aux ennemis qui nous poursuivent des chances supplémentaires d'arrêter de nous suivre.

→ cette fonction de perdre des pièces sur un certain rayon autour de nous pourrait n'être activée que si on est poursuivi par un ennemi (en mode "panique" - d'ailleurs on pourrait courir plus vite dans ce cas ?)

→ cette mécanique colle bien au thème puisqu'elle fait perdre plus d'argent, et correspond à l'idée qu'on perd de l'argent au lieu de semer de l'argent sur notre passage.
