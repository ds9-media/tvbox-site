# Fiche technique — faits vérifiés (27/11/2026)

> Alignement du 27/11 : version de référence **1.1.5**, thème **Salle Obscure** uniquement.
> Aucune publication sans GO final d'Alex (L6).

| Objet | Valeur vérifiée | Source |
|---|---|---|
| Projet / enseigne | SAS-DS9 | directive d'alignement 27/11 |
| Moteur | Kodi 21.3 Omega | `Ubuntu-Kodi-OS` |
| Installateur | `script.ezm` **v1.1.5** | `~/script.ezm-1.1.5.zip` |
| ZIP installateur | 206 277 octets | `ls -la` WSL Kodi |
| SHA-256 installateur | `20ada83e7d64fef6cf9b38640ae50f2123edfbb241f0c503ed90b19c8eef740f` | `.sha256` WSL Kodi |
| Build complet | `TvBoX-21.3-20261119.zip`, 424 342 830 octets | `~/projects/kodi/` |
| SHA-256 build | `edc74b5f…21175` (voir le fichier `.sha256` du dépôt) | `site-github/` |
| Thème livré | **Salle Obscure** (or `#E0A32E`), vérifié le 16/11 | `docs/LOOK-SALLE-OBSCURE.md` |
| Version historique validée | 1.0.0 — 68/68 tests, GUI validé le 23/11 (`34d1348c…`) | mémoire projet |
| Versions intermédiaires | 1.1.0 → 1.1.4 — conservées en archives, hors vitrine | `~/ARCHIVES-RESIDUS-20261127/` |

## Conformité du ZIP 1.1.5
- 9 entrées, racine unique `script.ezm/`.
- **Aucun `__pycache__/*.pyc`** : conforme à la règle Kodi « all source files must be included, no pre-compiled files ».
- Vérification : `compileall` OK, 74/74 tests PASS (27/11).
- Navigateur de build + correctif TextBox des annonces (28/11) : `compileall` OK, **15/15 tests PASS** rejoués sur le ZIP livré (`ezm-src/tests/`). ZIP : 22 entrées, racine unique, aucun `.pyc`, empreinte concordante. L'erreur `ControlTextBox has no attribute setLabel` trouvée dans `kodi.log` est corrigée (`_set` choisit `setText` pour le contrôle 304).

## Thème abandonné
- **Nocturne OS / Cinéma Nocturne n'est plus utilisé nulle part** (décision 27/11). Ne plus y consacrer de temps, ne plus l'afficher en vitrine.
