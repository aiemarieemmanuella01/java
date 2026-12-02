// Étape 1
function creerGenerateurDeNumeros(depart) {
  let courant = depart;
  return () => {
    courant += 1;
    return courant;
  };
}

// Question 1 : le premier générateur n'est PAS modifié.
const genA = creerGenerateurDeNumeros(100);
const genB = creerGenerateurDeNumeros(500);
console.log(genA()); // 101
console.log(genB()); // 501
console.log(genA()); // 102
// Pourquoi : chaque appel de creerGenerateurDeNumeros crée sa propre
// variable `courant`, cachée dans sa propre closure.

// Étape 2
function creerRemise(pourcentage) {
  return (prix) => Math.round(prix * (1 - pourcentage / 100));
}

const remise15 = creerRemise(15);
const prixRemises = plats.map((p) => remise15(p.prix));
console.log(prixRemises);

// Étape 3
function creerPanier() {
  const lignes = []; // privée : personne ne peut y accéder de l'extérieur

  return {
    ajouter(platId, quantite) {
      const ligne = lignes.find((l) => l.platId === platId);
      if (ligne) {
        ligne.quantite += quantite;
      } else {
        lignes.push({ platId, quantite });
      }
    },
    retirer(platId) {
      const index = lignes.findIndex((l) => l.platId === platId);
      if (index !== -1) lignes.splice(index, 1);
    },
    total(carte) {
      return lignes.reduce((somme, l) => {
        const plat = carte.find((p) => p.id === l.platId);
        return somme + (plat ? plat.prix * l.quantite : 0);
      }, 0);
    },
    contenu() {
      return lignes.map((l) => ({ ...l })); // copie
    },
  };
}

// Question 3 : le vrai panier n'a pas changé.
const panier = creerPanier();
panier.ajouter(1, 2);
panier.contenu().push({ platId: 99, quantite: 1 });
console.log(panier.contenu()); // toujours une seule ligne
// Pourquoi : contenu() renvoie une copie ; le push modifie la copie,
// pas le tableau `lignes` gardé dans la closure.

// Étape 4
function uneSeuleFois(fonction) {
  let dejaAppelee = false;
  let resultat;
  return (...args) => {
    if (!dejaAppelee) {
      dejaAppelee = true;
      resultat = fonction(...args);
    }
    return resultat;
  };
}