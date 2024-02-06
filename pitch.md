--- Création d'un bot discord ---
Prise De Service (PDS) | Fin De Service (FDS) :

A. Boutons :
Je souhaiterais avoir un premier bouton de couleur vert nommée PDS qui s'affichera dans un message du bot (un channel a été créer pour afficher ce message) : lorsqu'on appuie sur ce bouton, le bot enverra dans un autre channel un message sous format embeds de couleur verte avec ce contenu :
Nouvelle prise de service EMS
- [nom d'affichage discord] a prit son service
- Début de service : [heure à laquelle le bouton vert a été actionné]
- Temps total de service : [addition de tous les temps de service sauvegardé pour la personne en question]
Bon service à toi !

Dans ce même message avec le bouton vert je souhaiterais un 2eme bouton qui sera cette fois-ci de couleur rouge nommée FDS : lorsqu'on appuie sur ce bouton, le bot enverra dans le même channel que pour le message envoyé à la suite de l'utilisation du bouton vert un message sous format embed de couleur rouge avec ce contenu :
Nouvelle fin de service EMS
- [nom d'affichage discord] a prit sa fin de service
- Début de service : [heure à laquelle le bouton vert a été actionné]
- Fin de service : [heure à laquelle le bouton rouge a été actionné]
- Temps de service : [calcul du temps entre l'interaction avec le bouton vert et le bouton rouge]
- Temps total de service : [addition du temps de service]
Bonne fin de service à toi !

Juste possibilité d'avoir le tableau des prise de service actuel ?

B. Commandes :
Je souhaiterais créer une première commande qui sera /list : elle permettra de lister le temps total des prise de service de chacun sous ce format
[nom d'affichage discord] : Lundi  Mardi  Mercredi  Jeudi  Vendredi  Samedi  Dimanche  Total
...

Je souhaiterai une 2eme commande qui sera /reinit : elle permettra de réinitialiser le temps total de service