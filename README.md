# SAS DS9 — site de visibilité (préparation locale)

> Statut au 27/11/2026 : **préparation uniquement. Rien n’est publié.**
> Décision Alex du 27/11 : basculer le dépôt existant `osvirgil370-cell/tvbox-site`
> de **privé** vers **public** (les autres options écartées pour l’instant).

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | Vitrine SAS DS9 (page Nocturne du 27/11, mise à jour avec les vraies infos : EZM v1.1.2, SHA-256, gratuit + dons). |
| `addons.xml` + `.md5` | Flux de mise à jour Kodi (copie de `depot_kodi/`). |
| `TvBoX-21.3-20261119.zip.sha256` | Empreinte du build complet (424 342 830 octets) — le ZIP reste en Release, trop gros pour Git. |
| `.nojekyll` | Désactive Jekyll pour GitHub Pages. |
| `LIENS-A-BRANCHER.md` | Les 3 liens à fournir avant publication. |
| `FICHE-TECHNIQUE.md` | Faits vérifiés (versions, tailles, empreintes). |

## Modèle affiché

**Gratuit + contributions volontaires** (décision Alex du 27/11). Aucun abonnement,
aucune publicité, aucun blocage des bibliothèques personnelles. Les boutons de don
restent désactivés (`href="#"`) tant que les liens ne sont pas fournis.

## État réel vérifié le 27/11

- Dépôt `tvbox-site` : **privé** (requête anonyme → HTTP 404).
- Navigateur Browse : hors ligne au premier contrôle, **reconnecté le 27/11** ; CLI `gh` : absente.
- Aucun ZIP déposé, aucune Release, aucune page Pages publiée.
- Vitrine commerciale antérieure gelée (R1–R8) : comptes PayPal/Square à corriger
  par Alex avant tout lien de paiement. Le modèle gratuit + dons ne réactive pas ces comptes.

## Bascule à faire (accord Alex du 27/11 — confirmation finale requise avant exécution, L6)

1. ~~Reconnecter l’extension Chrome~~ : fait le 27/11 (navigateur connecté).
2. Ouvrir `https://github.com/osvirgil370-cell/tvbox-site`.
3. Settings → General → **Change repository visibility** → **Public**.
4. Fait le 27/11 : 4 fichiers poussés (`index.html`, `README.md`, `LIENS-A-BRANCHER.md`, `FICHE-TECHNIQUE.md`).
5. Settings → Pages → Source = `main` / `/ (root)` → attendre la publication.
6. Vérifier `HTTP 200` sur l’URL Pages publice, puis seulement brancher les 3 liens.

Rollback : repasser le dépôt en privé et retirer la source Pages.
