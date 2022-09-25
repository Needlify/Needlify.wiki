# Introduction

Pour le moment, seuls les types `Article`, `Moodline` et `Event` sont disponibles. Ces types sont listés dans les fichiers `assets/enum.ts`, `assets/types.d.ts` et `src/Service/PublicationType.php`.

# Création d'un nouveau type

Pour créer un nouveau type de thread, il suffit simplement d'ajouter le nouveau type dans les fichiers :
- `assets/enums.ts` en ajoutant le l'icone associée
- `assets/types.d.ts` en ajouter le `literal` correspondant dans la variable `ThreadTypeVariation`
- `src/Service/ThreadType.php` en renseignant le nouveau type dans l'enum

# Choix de l'icone

L'icone doit provenir de la librairie [feather icons](https://feathericons.com/)