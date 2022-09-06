Les groupes de sérialisation permet globalement de restreindre les champs sérialisés lorsque l'on envoye du contenu JSON depuis un `controller`.

# Normes utilisées

Il est compliqué de trouver une norme pour homogénéiser les groupes de sérialisation mais pour le moment, voici le format des groupes qui est choisi : 
- `_entity_:basic` : Regoupe les informations **essentielles** mais **non-sensibles**.
- `_entity_:extend` : Regroupe les informations **essentiels** **ET** **non-essentielles** et toujours **non-sensibles**. Ce groupe regroupe également les attributs de `_entity_:basic`.
- `_entity_:partial` : Regroupe des informations **non-essentiels** **ET** **non-sensibles** utilisées.
- `_entity_:partial:_context_` : Regroupe des informations **non-essentiels** **ET** **non-sensibles** utilisées dans un contexte particulier.

# Exemple

Supposons que nous ayons la classe suivante.
```php
<?php

namespace App\Entity;

use App\Repository\UserRepository;
use DateTimeImmutable;
use Symfony\Component\Security\Core\User\PasswordAuthenticatedUserInterface;
use Symfony\Component\Security\Core\User\UserInterface;
use Symfony\Component\Serializer\Annotation\Groups;
use Symfony\Component\Uid\Uuid;

#[ORM\Entity(repositoryClass: UserRepository::class)]
class User implements UserInterface, PasswordAuthenticatedUserInterface
{
    #[Groups(['user:extend'])]
    private ?Uuid $id = null;

    #[Groups(['user:extend'])]
    private ?string $email = null;

    private ?string $password = null;

    #[Groups(['user:basic', 'user:extend', 'user:partial'])]
    private ?string $username = null;

    #[Groups(['user:basic', 'user:extend'])]
    private ?\DateTimeImmutable $createdAt;

    // Construct, Getters, Setters
}
```

Alors, lorsque l'on retournera la version sérialisée de l'entitée dans un `controller` avec la route suivante.

```php
#[Route('/users', 'api_get_users', methods: ['GET'])]
public function getUsersAction(UserRepository $userRepository): JsonResponse
{
    return $this->json($userRepository->findAll(), context: ['groups' => 'user:basic']);
}
```

Le résultat sera le suivant.

```json
[
   {
      "username": "norval35",
      "createdAt": "2022-09-05T20:34:14+00:00"
   },
   {
      "username": "hillard.botsford",
      "createdAt": "2022-09-05T20:34:15+00:00"
   },
   {
      "username": "layla15",
      "createdAt": "2022-09-05T20:34:15+00:00"
   },
   {
      "username": "dickinson.don",
      "createdAt": "2022-09-05T20:34:16+00:00"
   },
   {
      "username": "torphy.newton",
      "createdAt": "2022-09-05T20:34:16+00:00"
   }
]
```