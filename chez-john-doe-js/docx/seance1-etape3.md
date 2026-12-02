
| N° | Ma prévision | Pourquoi | Juste ? |
|----|--------------|----------|---------|
| 1 | Chez John Doe | `afficher()` accède à la constante `restaurant` déclarée dans le même bloc | ✅ Oui |
| 2 | Erreur | La variable `total` a une portée locale à la fonction `calculer()` et n'est pas accessible en dehors | ✅ Oui |
| 3 | Abidjan | `afficherVille()` lit la variable `ville` de l'endroit où elle a été définie | ✅ Oui |
| 4 | Erreur avec message | Une variable déclarée avec `const` dans le bloc `if` a une portée limitée à ce bloc et n'existe pas à l'extérieur |  |
| 5 |  |  |  |
| 6 |  |  |  |
| 7 |  |  |  |
| 8 |  |  |  |