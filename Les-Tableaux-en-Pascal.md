Les tableaux sont très utilisés en programmation parce qu'ils permettent de stocker et d'organiser un grand nombre de données de manière structurée. Souvent, ces données proviennent d'une base de données ou sont utilisées pour regrouper des informations similaires dans un programme.  

### **À quoi sert un tableau ?**  
Un tableau permet de stocker plusieurs valeurs sous une seule variable, ce qui est pratique pour manipuler des ensembles de données. Il peut contenir différents types de valeurs : nombres (integer), textes (string), caractères (char), objets, etc.  

### **Exemple d'utilisation**  
Imaginons que je veux gérer plusieurs projets dans mon programme. Je vais utiliser un tableau pour stocker ces projets avec leurs informations :  

```plaintext
Projet[0] => { Nom: "Site Web", Description: "Un site en Next.js", Collaborateurs: ["Thomas", "Clément"] }
Projet[1] => { Nom: "Escape Lab", Description: "Un jeu Unity", Collaborateurs: ["Thomas", "Clément"] }
Projet[2] => { Nom: "Wiki", Description: "Un wiki personnel", Collaborateurs: ["Thomas"] }
```

Dans cet exemple, chaque élément du tableau représente un projet avec ses propres données.  

### **Comment parcourir un tableau ?**  
Si je veux afficher la liste des projets, je peux utiliser une boucle. En pseudo-code :  

```pseudo
POUR CHAQUE projet DANS monTableauDeProjets
    Afficher projet.Nom
FIN POUR
```

Cela va parcourir tous les projets et afficher leurs noms.  

### **Quand utiliser un tableau ?**  
Tu utilises un tableau lorsque tu dois stocker plusieurs éléments du même type et que tu veux les manipuler facilement. Par exemple :  
- Une liste d’albums contenant leurs titres et morceaux  
- Un ensemble d’utilisateurs avec leurs identifiants et rôles  
- Un inventaire d’objets dans un jeu vidéo  

Et oui, on peut aussi avoir des tableaux à l’intérieur d’autres tableaux ! Par exemple, chaque album peut contenir un tableau de morceaux, tu peux aussi le voir un peu plus haut, avec les collaborateurs, j'ai créer un tableau dans un tableau.