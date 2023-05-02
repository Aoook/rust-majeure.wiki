L'exercice consiste à ajouter deux fonctions à un programme existant, à savoir la sauvegarde automatique du score dans un fichier .txt et l'ajout d'un choix dans le menu pour visualiser le dernier score.

# Pistes pour résoudre l'exercice
## Ajout de la fonctionnalité de sauvegarde automatique
Pour sauvegarder le score automatiquement dans un fichier, vous pouvez utiliser la fonction `fs::write()` de la bibliothèque standard de Rust.
Vous devrez créer un fichier texte et y enregistrer le nombre d'essais qu'il a fallu à l'utilisateur pour trouver le nombre aléatoire. Vous pouvez utiliser la fonction `format!()` de Rust pour formater la chaîne de caractères que vous écrivez dans le fichier.
Vous devrez appeler cette fonction dans la fonction `lancer_jeux()`, une fois que l'utilisateur a trouvé le nombre.

## Ajout de la fonctionnalité de visualisation du score
Pour visualiser le score, vous pouvez utiliser la fonction `fs::read_to_string()` de la bibliothèque standard de Rust pour lire le contenu du fichier de score.
Vous devrez appeler cette fonction dans la fonction `visualisation_score()`.

## Ajout d'un choix de menu pour la fonctionnalité de visualisation du score
Vous devrez ajouter une nouvelle option de menu à la fonction `menu_principal()` pour permettre à l'utilisateur de visualiser le score.
Une fois que l'utilisateur choisit cette option, vous devrez appeler la fonction `visualisation_score()`.