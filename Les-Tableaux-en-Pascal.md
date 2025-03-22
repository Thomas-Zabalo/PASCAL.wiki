## 1. Qu'est-ce qu'un tableau ?  
Un **tableau** en Pascal est une structure de données permettant de stocker plusieurs valeurs du même type sous un seul nom de variable. Chaque valeur est accessible via un **indice**.  

### Exemple simple  
Imaginons une boîte contenant plusieurs balles numérotées :  
```pascal
var
  balles: array[1..5] of integer;
```
Ici, `balles` est un tableau pouvant contenir 5 nombres entiers.  

## 2. Déclaration et initialisation  
On peut initialiser un tableau directement :  
```pascal
var
  nombres: array[1..3] of integer = (10, 20, 30);
```
Ou en remplissant chaque case :  
```pascal
var
  balles: array[1..3] of string;
begin
  balles[1] := 'rouge';
  balles[2] := 'bleue';
  balles[3] := 'verte';
end.
```

## 3. Accéder aux valeurs  
Pour afficher une valeur du tableau :  
```pascal
writeln(balles[2]);  (* Affiche 'bleue' *)
```

## 4. Parcourir un tableau avec une boucle  
On utilise souvent une boucle `for` pour parcourir un tableau.  

### Exemple : Afficher toutes les balles  
```pascal
var
  i: integer;
begin
  for i := 1 to 3 do
    writeln('La balle ', i, ' est ', balles[i]);
end.
```
Cela affichera :  
```
La balle 1 est rouge  
La balle 2 est bleue  
La balle 3 est verte  
```

## 5. Modifier les valeurs d'un tableau  
On peut changer une valeur en la réaffectant :  
```pascal
balles[2] := 'jaune';  (* Remplace 'bleue' par 'jaune' *)
```

## 6. Utilisation d'une boucle `while`  
Imaginons que l'on veut arrêter d'afficher les balles dès qu'on trouve une balle verte :  
```pascal
var
  i: integer;
begin
  i := 1;
  while (i <= 3) and (balles[i] <> 'verte') do
  begin
    writeln('Balle ', i, ': ', balles[i]);
    i := i + 1;
  end;
end.
```
Cela affichera les balles jusqu'à la première balle verte.  

## 7. Tableau multidimensionnel  
Un tableau peut avoir plusieurs dimensions, comme un tableau contenant des scores pour plusieurs joueurs.  

### Exemple : Scores de 2 joueurs en 3 parties  
```pascal
var
  scores: array[1..2, 1..3] of integer;
begin
  scores[1,1] := 10; scores[1,2] := 15; scores[1,3] := 20;
  scores[2,1] := 12; scores[2,2] := 18; scores[2,3] := 25;
  writeln('Score du joueur 1 en 2e partie: ', scores[1,2]); (* Affiche 15 *)
end.
```

## Conclusion  
Les tableaux en Pascal permettent de stocker plusieurs valeurs organisées et facilitent leur manipulation grâce aux boucles. Ils sont très utiles pour gérer des collections d'informations comme des scores, des noms ou des objets.  