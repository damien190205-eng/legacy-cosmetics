# Legacy Client — cosmetics registry

Fichiers publics lus par le client. **Aucun code du client ici.**

- `registry.json` : qui a quel cosmétique.
- `badges/` : les images (logo, etc.).

## Ajouter un joueur

Dans `registry.json`, ajoute une ligne dans `"players"` avec son UUID (sans tirets) :

```json
"players": {
  "d7289ce371c64eecadb45a1da832e1c2": { "badge": "legacy" }
}
```

UUID d'un pseudo : https://api.mojang.com/users/profiles/minecraft/PSEUDO

## Ajouter un badge

Mets l'image dans `badges/`, puis déclare-la dans `"badges"` :

```json
"badges": {
  "legacy": "badges/legacy.png"
}
```

Le client relit ce fichier à chaque lancement — pas besoin de recompiler.
