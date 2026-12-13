# Parcours SIG open source : tableau de bord de suivi

Page web statique qui affiche l'avancement du parcours d'apprentissage SIG open source (déc. 2026 → nov. 2027) : indicateurs, frise des modules et détail des séances et livrables.

## Fichiers

- `index.html` : la page du tableau de bord (aucune dépendance à installer).
- `suivi.json` : les données. C'est le seul fichier à modifier.

## Mettre à jour un statut

### Depuis la page (téléphone ou ordinateur)

1. Crée une fois une clé GitHub « fine-grained » limitée à ce dépôt : Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token. Repository access : seulement `suivi-sig-open-source`. Permissions : Contents en Read and write, rien d'autre. Choisis une date d'expiration.
2. Sur la page, colle la clé dans « Modifier les statuts » et touche « Enregistrer la clé ». Elle reste seulement dans le navigateur de cet appareil et n'est envoyée qu'à GitHub. Le bouton « Effacer la clé » la retire.
3. Choisis le statut dans le menu de la ligne. Le changement est enregistré dans `suivi.json` par un commit. « Auto » remet le calcul selon la date.

### Directement dans GitHub

1. Ouvre `suivi.json` et clique sur le crayon (Edit).
2. Pour l'élément voulu, remplace `"statut": ""` par `"Terminé"`, `"En cours"` ou `"En retard"`.
3. Valide (Commit changes). GitHub Pages republie la page en une minute environ.

Un statut choisi passe avant le calcul. Un statut vide est calculé selon la date du jour : à venir avant la date prévue, en cours pendant la période, en retard une fois la date passée.

## Publication avec GitHub Pages

Dans le dépôt : Settings → Pages → Source « Deploy from a branch », branche `main`, dossier `/ (root)`.

## Voir la page en local

Le navigateur bloque la lecture de `suivi.json` depuis un fichier ouvert directement. Lance un petit serveur dans le dossier :

```
python3 -m http.server 8000
```

puis ouvre http://localhost:8000.
