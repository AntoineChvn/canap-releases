# canap-releases

Source SideStore / AltStore de **Canap**, lecteur IPTV Xtream Codes pour iPhone et iPad (iOS / iPadOS 26 ou plus).
Canap ne fournit aucun contenu : il lit l'abonnement Xtream Codes de ton fournisseur.

## Adresse de la source

```
https://raw.githubusercontent.com/AntoineChvn/canap-releases/main/apps.json
```

## Ajouter la source dans SideStore

1. Active LocalDevVPN sur l'iPhone ou l'iPad.
2. Ouvre SideStore › **Sources** › **+**, colle l'adresse ci-dessus, puis valide.
3. Dans la source « Canap », touche **Installer**.
4. Les nouvelles versions apparaissent dans **Mises à jour** : installe-les par-dessus, sans désinstaller
   (comptes, téléchargements et réglages sont conservés).

La signature d'un Apple ID gratuit dure 7 jours : ouvre SideStore (LocalDevVPN actif) au moins une fois par semaine
pour la renouveler. Canap affiche un bandeau 2 jours avant la fin.

## Contenu

- `apps.json` : la source (versions, tailles, liens de téléchargement).
- `icon.png` : l'icône de l'app.
- Les fichiers `.ipa` sont joints aux [releases](https://github.com/AntoineChvn/canap-releases/releases) `v<version>`.

Fichiers générés par `scripts/build-ipa.sh` et `scripts/update-source.py` du projet Canap.
