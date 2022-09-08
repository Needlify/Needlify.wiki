Ce projet utilise des `Exception` personnalisées pour correspondre à un maximum de cas.

# Création d'une Exception

Une commande personnalisée a été créée pour faciliter la création d'exceptions.

```bash
php bin/console app:create:exception
```

ou

```bash
php bin/console a:c:e
```

# Arguments et Options

Cette commande peut prendre plusieurs paramètres

- `name` : Le nom de l'exception que vous souhaitez créer. Si cette dernière ne se termine pas par `Exception`, ce terme sera automatiquement ajouté à la fin. Également, une majuscule sera automatiquement ajoutée sur la première lettre.
- `--code` : Correspond au code d'erreur personnalisé (default : 0)
- `--status` : Correspond au status http à retourner en cas d'erreur (default : 500)
- `--message` : Format du message à afficher. Ce message sera injecté dans un vsprintf donc il peut contenir des alias du type `%s` ([doc](https://www.php.net/manual/en/function.vsprintf.php)) (default : "An error occured")

Si ces paramètres ne sont pas renseigné, une questions vous sera posée pour que vous puissiez renseigner ces valeurs.