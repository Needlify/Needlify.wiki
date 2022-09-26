# Introduction

Les évènement servent à afficher un élément simple dans la timeline, par exemple :
- La création d'un nouveau topic
- La création d'un bannière
- Un message pour le lancement du site
- ...

Les messages de chaque type sont regroupés dans le service `src/Service/EventMessage.php`.

# Création d'un nouveau type d'évènement

Pour créer un nouveau type d'évènement, il faut : 
- Créer le nouveau message
- Déterminer le déclencheur
- Sauvegarder l'évènement dans la base de données

Le message renseigné peut contenir du markdown