# SAS DS9 — site public MediaDS9 + EZM Express

> **Publié le 10/12/2026** (validation Alex) : <https://ds9-media.github.io/tvbox-site/>
> GitHub Pages : source `main` / (root), HTTPS forcé, statut vérifié `built` (HTTP 200).
> Historique de préparation (27/11) conservé plus bas à titre de trace.

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | **Vitrine v18 publiée** : MediaDS9 gratuit + EZM Express 9,99 $ CAD (Paypal), menu Amber en français, aucun contenu fourni. |
| `images/og-image.jpg` | Image de partage social 1200×630 (Open Graph/Twitter), recadrée depuis `ds9-splash.jpg`. |
| `addons.xml` + `.md5` | Flux de mise à jour Kodi (copie de `depot_kodi/`). |
| `TvBoX-21.3-20261119.zip.sha256` | Empreinte du build complet (424 342 830 octets) — le ZIP reste en Release, trop gros pour Git. |
| `.nojekyll` | Désactive Jekyll pour GitHub Pages. |
| `LIENS-A-BRANCHER.md` | Les 3 liens à fournir avant publication. |
| `FICHE-TECHNIQUE.md` | Faits vérifiés (versions, tailles, empreintes). |

## Modèle affiché (v18, publié le 10/12/2026)

- **MediaDS9** : build gratuit, téléchargeable en Release, à installer soi-même.
- **EZM Express** : installateur commercial **9,99 $ CAD, paiement unique, sans abonnement**
  (lien de paiement PayPal sur la page). Kodi 21.3 requis (gratuit, tiers).
- **Dons facultatifs** (5 $ / 15 $ CAD) : aucune contrepartie, le build reste complet.
- **Aucun contenu vidéo fourni** : la bibliothèque de l'utilisateur reste chez lui;
  Kodi et le skin Amber sont des tiers non affiliés (disclaimer sur la page).

## Ancien modèle (27/11, remplacé par la v18)

**Gratuit + contributions volontaires** (décision Alex du 27/11). Aucun abonnement,
aucune publicité, aucun blocage des bibliothèques personnelles.

## État réel vérifié le 27/11

- Dépôt `tvbox-site` : **privé** (requête anonyme → HTTP 404).
- Navigateur Browse : hors ligne au premier contrôle, **reconnecté le 27/11** ; CLI `gh` : absente.
- Aucun ZIP déposé, aucune Release, aucune page Pages publiée.
- Vitrine commerciale antérieure gelée (R1–R8) : comptes PayPal/Square à corriger
  par Alex avant tout lien de paiement. Le modèle gratuit + dons ne réactive pas ces comptes.

## Bascule à faire (accord Alex du 27/11 — confirmation finale requise avant exécution, L6)

1. ~~Reconnecter l’extension Chrome~~ : fait le 27/11 (navigateur connecté).
2. Ouvrir `https://github.com/ds9-media/tvbox-site`.
3. Settings → General → **Change repository visibility** → **Public**.
4. Fait le 27/11 : 4 fichiers poussés (`index.html`, `README.md`, `LIENS-A-BRANCHER.md`, `FICHE-TECHNIQUE.md`).
5. Settings → Pages → Source = `main` / `/ (root)` → attendre la publication.
6. Vérifier `HTTP 200` sur l’URL Pages publice, puis seulement brancher les 3 liens.

Rollback : repasser le dépôt en privé et retirer la source Pages.
