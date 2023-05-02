L'exercice consiste à ajouter des fonctionnalités à un mini-jeu de devinette de nombre. Le jeu demande à l'utilisateur de deviner un nombre aléatoire généré par l'ordinateur. Vous devez ajouter une fonctionnalité de menu pour que l'utilisateur puisse choisir la difficulté et quitter le programme.

# Comprendre le code
Le code fourni utilise la bibliothèque rand pour générer des nombres aléatoires et la bibliothèque read_input pour lire les entrées de l'utilisateur. Le programme commence par initialiser une boucle pour le menu principal du jeu.

Le menu principal est implémenté par la fonction `menu_principal()` et demande à l'utilisateur de choisir une option en entrant un nombre entre 1 et 3. Si l'utilisateur choisit l'option 1, il est invité à choisir une difficulté, tandis que l'option 2 lance le jeu de devinette de nombre. L'option 3 permet de quitter le programme.

La fonction `choix_difficulte()` demande à l'utilisateur de choisir une difficulté pour le jeu. Selon le choix de l'utilisateur, le programme attribue une valeur maximale pour le nombre aléatoire qui doit être deviné.

La fonction `lancer_jeux(difficulte: i32)` est responsable de lancer le jeu et d'inviter l'utilisateur à entrer un nombre. Si le nombre entré est différent du nombre aléatoire généré, l'utilisateur est informé si le nombre est plus grand ou plus petit que le nombre aléatoire. L'utilisateur doit continuer à entrer des nombres jusqu'à ce qu'il devine le nombre aléatoire.

Enfin, la fonction `quitter_programme()` permet de quitter le programme.

# Pistes pour résoudre l'exercice
Pour réussir cet exercice, vous devez ajouter un menu pour que l'utilisateur puisse choisir une option entre choisir la difficulté, lancer le jeu ou quitter le programme. Vous pouvez vous inspirer du code fourni pour écrire la fonction `menu_principal()`.

Ensuite, vous devez modifier la fonction `lancer_jeux(difficulte: i32)` pour qu'elle utilise la valeur de difficulté choisie par l'utilisateur. Vous pouvez utiliser une instruction if pour déterminer la valeur maximale du nombre aléatoire qui doit être deviné.

N'oubliez pas de tester votre code pour vous assurer qu'il fonctionne correctement. Vous pouvez également ajouter des fonctionnalités supplémentaires pour rendre le jeu plus intéressant ou complexe.