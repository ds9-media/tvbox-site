# Liens à brancher avant publication (L6)

Trois CTA sont encore inactifs dans `index.html` (`href="#"` + `aria-disabled="true"`).
Ils deviendront actifs uniquement après validation explicite d’Alex.

| # | Bouton | Occurrences réelles | Lien attendu | État |
|---|---|---|---|---|
| 1 | « Télécharger gratuitement » (section offre) | 1 | URL de la Release GitHub du dépôt `tvbox-site` (dépôt public + ZIP déposé) | à fournir |
| 2 | « Contribuer 5 $ » | 1 | Lien de don validé (Ko-fi / PayPal.Me / Interac) | à fournir |
| 3 | « Contribuer 9,99 $ » | 1 | Lien de don validé | à fournir |

Les autres boutons « Télécharger gratuitement » (header, hero, footer) pointent
déjà vers l’ancre interne `#offre` : ils n’ont pas besoin d’être modifiés.

## Vérification après branchement

```bash
grep -c 'href="#"' ~/projects/kodi/site-github/index.html   # doit retourner 0
```

Ne jamais mettre de secret (jeton, clé API, identifiant de compte) dans ce fichier.
