# Énoncé
Nous allons écrire un programme permettant de saisir des informations sur des albums de musique. Ces informations seront ensuite stockées dans, puis lues depuis un fichier (nommé musique.dat). Les informations que nous voulons conserver sur les albums sont : le nom de l’auteur ou du groupe, le nom de l’album, la liste des titres, et l’année de sortie.

Le programme doit permettre de gérer un ensemble d’albums à l’aide d’un tableau statique. Il comprend quatre étapes principales :
1. D’abord, l’utilisateur choisit s’il souhaite ou non charger une liste d’albums existante dans un fichier.
2. Ensuite, un menu lui propose, en boucle, les options suivantes : ajouter un nouvel album, afficher un album ou quitter le programme.
3. Enfin, il réalise la sauvegarde des albums dans le fichier.

## Étape 1 : Conception globale
1. Définir les types de données nécessaires.
2. Définir l’analyse descendante.

## Étape 2 : Conception détaillée
1. Écrire en pseudo-code les sous-programmes manipulant des fichiers.

## Étape 3 : Conception détaillée (avec tableau dynamique)
1. Réécrire le type correspondant à l’ensemble des albums pour qu’ils soient stockés dans un tableau dynamique.
2. Réécrire en pseudo-code les sous-programmes manipulant des fichiers.

## Étape 4 : Implémentation
1. Implémenter la partie structure : saisie des albums et affichage d’un album. Compiler, tester.
2. Implémenter la partie fichier : sauvegarde des albums dans un fichier et lecture d’une liste d’albums dans un fichier. Compiler, tester.


# Comment j'ai raisonné

## Étape 1 : Conception globale

### Typage des données

#### 1. Album
On commence par définir les types nécessaires pour cette application. Un album contient un artiste ou un groupe, un nom d’album, une année de sortie et une liste de titres.

Cela se traduit par la création du type `Album`, qui contient les données suivantes :
```pascal
type 
  Album = record
    artisteGroup: String;
    nomAlbum: String;
    sons: Array[] of String;
    anneeSortie: Integer;
end;
```

#### 2. Premier choix de l'utilisateur
Lors du lancement de l’application, l’utilisateur doit choisir s’il souhaite charger un album depuis un fichier. On crée alors un type `ResponseUser`, qui agit comme un booléen, renvoyant `True` ou `False`. En fonction de la réponse de l’utilisateur, le programme interagira avec différentes fonctions ou procédures.

```pascal
type ResponseUser: (Oui, Non);

var
  response: ResponseUser;

begin
  writeln("Voulez-vous charger de la musique ? (Oui/Non)");
  readln(response);

  case response of
    Oui: Charger le fichier de musique;
    Non: Ne fait rien pour l'instant;
  end;
```

#### 3. Boucle infinie
Une boucle infinie est nécessaire pour afficher un menu à l’utilisateur, avec trois options :
1. Ajouter un nouvel album
2. Afficher un album
3. Quitter le programme

```pascal
type ChoiceUser: (add, show, exit);

var
  choice: ChoiceUser;

begin
  { Boucle infinie pour le menu }
  while true do
  begin
    writeln('Voulez-vous ajouter un nouvel album? Afficher un album ? ou quitter le programme ? (add/show/exit)');
    readln(choice);
    
    case choice of
      add: AddAlbum; { Fonction pour ajouter un album }
      show: ShowAlbums; { Fonction pour voir un album }
      exit: 
        begin
          writeln('Merci d''avoir utilisé le programme. Au revoir !');
          break; { Quitter le programme }
        end;
    else
      writeln('Choix invalide. Veuillez entrer "add", "show" ou "exit".');
    end;
  end;
end.
```

#### 4. Sauvegarde des fichiers
> Bon je ne suis pas un expert pour ça, mais j'ai trouvé une méthode sur un [WIKI](https://wiki.freepascal.org/File_Handling_In_Pascal) :
```pascal
const
  FileExt = 'dat';

var
  file: String;

begin
  file := Album.sons[x];
 
  AssignFile(file, FileExt);

  {$I+}

  try
    rewrite(file);
    writeln(file, 'Hello textfile!');
    writeln(file, 'The answer to life, the universe and everything: ', 42);
    CloseFile(file);
  except
    on E: EInOutError do
      writeln('File handling error occurred. Details: ', E.ClassName, '/', E.Message);
  end;

  writeln('File ', C_FNAME, ' created if all went ok. Press Enter to stop.');
  readln;
end.
```

### Structure descendante

> Bon je l'ai faite en français mais dans l'idée ça serait ça

```pascal
Demander si l'utilisateur veut charger un album
Si oui, renvoyer la procédure de la liste des albums
Si non, renvoyer à la boucle infinie

procédure liste des albums
  Demander quel album il veut ouvrir
  Afficher les informations sur l'album

boucle infinie
  Demander ce qu'il veut faire
  1. Ajouter un album
  2. Voir un album
  3. Quitter l'application
  Si choix = "add", renvoyer vers la fonction d'ajout
  Si choix = "show", renvoyer vers la procédure de la liste des albums
  Si choix = "exit", sortir du programme

fonction pour ajouter un album
  Demander le nom de l'artiste
  Demander le nom de l'album
  Demander les titres des sons
  Ajouter chaque titre à un tableau ou utiliser une boucle pour ajouter les titres jusqu'à ce que l'utilisateur indique qu'il a terminé (par exemple en tapant "stopAjout")
  Demander l'année de sortie

Puis, sauvegarder le nouvel album dans le tableau d'albums.
```