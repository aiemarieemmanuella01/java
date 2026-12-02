
| N° | Ma prévision | Pourquoi | Juste ? |
|----|--------------|----------|---------|
| 1 | Chez John Doe | `afficher()` accède à la constante `restaurant` déclarée dans le même bloc | ✅ |
| 2 | Erreur | La variable `total` a une portée locale à la fonction `calculer()` et n'est pas accessible en dehors | ✅ |
| 3 | Abidjan | `afficherVille()` lit la variable `ville` de l'endroit où elle a été définie | ✅ |
| 4 | Erreur : message is not defined | `message` est déclarée avec `const` dans le bloc `if`, elle n'existe pas en dehors de ce bloc | |
| 5 | Bissap puis Garba | La fonction affiche son propre `boisson` local (Bissap) ; en dehors, le `boisson` du bloc (Garba) n'a pas changé | |
| 6 | Erreur : Cannot access 'quantite' before initialization | Avec `let`, la variable existe mais est inutilisable avant sa ligne de déclaration (zone morte temporelle) | |
| 7 | 10 | `interieure()` voit le paramètre `n` de `exterieure()` (5) et renvoie 5 × 2 | |
| 8 | `var : 4` trois fois, puis `let : 1`, `let : 2`, `let : 3` | `var` n'a qu'une seule variable `i` partagée, qui vaut 4 quand les timers s'exécutent ; `let` crée un nouveau `j` à chaque tour de boucle | |