## Énoncé
Nous allons écrire un programme qui permet de saisir des informations sur des albums
de musique, qui seront ensuite stockées dans puis lues depuis un fichier (fichier type
nommé musique.dat). Les informations que nous voulons conserver sur les albums sont :
nom de l’auteur ou du groupe, nom de l’album, liste des titres, années de sortie.
Le programme doit permettre de gérer un ensemble d’albums `a l’aide d’un tableau
statique. Il a quatre étapes principales : d’abord, l’utilisateur choisit ou non de charger
une liste d’albums existante dans un fichier. Ensuite, un menu lui propose, en boucle,
d’ajouter un nouvel album, d’afficher un album ou de quitter le programme. Enfin, il
réalise la sauvegarde des albums dans le fichier.


### Etape 1 (Conception globale)
1. Définir les `types` de données nécessaires ;
2. Définir l’`analyse descendante`.

### Etape 2 (Conception détaillée)
1. Ecrire en `pseudo code` les sous-programmes manipulant des fichiers.

### Etape 3 (Conception détaillée -v tableau dynamique)
1. `Réécrire le type` correspondant à l’ensemble d’albums pour que ceux-ci
soient stockés dans un `tableau dynamique`,
2. `Réécrire en pseudo code` les sous-programmes manipulant des fichiers.

### Etape 4 (Implémentation)
1. Implémenter la partie `structure` : saisie des albums et affichage d’un
album. Compiler, tester.
2. Implémenter la partie `fichier` : sauvegarde des albums dans un fichier et
lecture d’une liste d’album dans un fichier. Compiler, tester.

## Comment j'ai résonné.

On nous demande d'abord de définir les types nécessaires, on sait qu'on as un album, qui contient un artiste/groupe, le nom de l'album, une année de sortie et les titres des différents sons.

Donc ça se résume à créer un tableau album qui contiendra les différentes données:
```pascal
type Album:
  artisteGroup: String;
  nomAlbum: String;
  sons: Array[] of String;
  anneeSortie: Integer;
```

On nous demande aussi que lors du lancement de `l'application` on demande à l'utilisateur s'il veut écoute ou non un album donc:
```pascal
type ResponseUser: (Oui, Non);

var
  response: ResponseUser;

begin
writeln("Voulez-vous charger de la musique ? (Oui/Non)");
readln(response);

case response of
  Oui: Charger le fichier de musique
  Non: Ne rien faire

end.
```

On nous demande aussi d'avoir une boucle infini proposé à l'utilisateur qui lui propose à chaque fois trois choix : 
1. Ajouter un nouvel album, 
2. Afficher un album 
3. Quitter le programme

  