## Qu'est-ce qu'un tableau ?

Un tableau en Pascal est une structure de données permettant de stocker plusieurs valeurs du même type sous un seul nom de variable. Chaque valeur est accessible via un indice.

Exemple simple

Imaginons une boîte contenant plusieurs balles numérotées :

VAR
  balles: ARRAY[1..5] OF INTEGER;

Ici, balles est un tableau pouvant contenir 5 nombres entiers.

## Déclaration et initialisation

On peut initialiser un tableau directement :

VAR
  nombres: ARRAY[1..3] OF INTEGER = (10, 20, 30);

Ou en remplissant chaque case :

VAR
  balles: ARRAY[1..3] OF STRING;
BEGIN
  balles[1] := 'Rouge';
  balles[2] := 'Bleue';
  balles[3] := 'Verte';
END.

## Accéder aux valeurs

Pour afficher une valeur du tableau :

WRITELN(balles[2]);  (* Affiche 'Bleue' *)

## Parcourir un tableau avec une boucle

On utilise souvent une boucle FOR pour parcourir un tableau.

Exemple : Afficher toutes les balles

VAR
  i: INTEGER;
BEGIN
  FOR i := 1 TO 3 DO
    WRITELN('La balle ', i, ' est ', balles[i]);
END.

Cela affichera :

La balle 1 est Rouge
La balle 2 est Bleue
La balle 3 est Verte

## Modifier les valeurs d'un tableau

On peut changer une valeur en la réaffectant :

balles[2] := 'Jaune';  (* Remplace 'Bleue' par 'Jaune' *)

## Utilisation d'une boucle WHILE

Imaginons que l'on veut arrêter d'afficher les balles dès qu'on trouve une balle verte :

VAR
  i: INTEGER;
BEGIN
  i := 1;
  WHILE (i <= 3) AND (balles[i] <> 'Verte') DO
  BEGIN
    WRITELN('Balle ', i, ': ', balles[i]);
    i := i + 1;
  END;
END.

Cela affichera les balles jusqu'à la première balle verte.

## Tableau multidimensionnel

Un tableau peut avoir plusieurs dimensions, comme un tableau contenant des scores pour plusieurs joueurs.

Exemple : Scores de 2 joueurs en 3 parties

VAR
  scores: ARRAY[1..2, 1..3] OF INTEGER;
BEGIN
  scores[1,1] := 10; scores[1,2] := 15; scores[1,3] := 20;
  scores[2,1] := 12; scores[2,2] := 18; scores[2,3] := 25;
  WRITELN('Score du joueur 1 en 2e partie: ', scores[1,2]); (* Affiche 15 *)
END.

Conclusion

Les tableaux en Pascal permettent de stocker plusieurs valeurs organisées et facilitent leur manipulation grâce aux boucles. Ils sont très utiles pour gérer des collections d'informations comme des scores, des noms ou des objets.