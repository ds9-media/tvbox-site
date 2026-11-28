# Fiche technique — faits vérifiés (27/11/2026)

> Alignement du 27/11 : version de référence **1.1.3**, thème **Salle Obscure** uniquement.
> Aucune publication sans GO final d'Alex (L6).

| Objet | Valeur vérifiée | Source |
|---|---|---|
| Projet / enseigne | SAS-DS9 | directive d'alignement 27/11 |
| Moteur | Kodi 21.3 Omega | `Ubuntu-Kodi-OS` |
| Installateur | `script.ezm` **v1.1.3** | `~/script.ezm-1.1.3.zip` |
| ZIP installateur | 203 757 octets | `ls -la` WSL Kodi |
| SHA-256 installateur | `0ab71fd5a34e4b29898b3c97506e6eb1bab5f4ae9fec2365faeca81690ecae56` | `.sha256` WSL Kodi |
| Build complet | `TvBoX-21.3-20261119.zip`, 424 342 830 octets | `~/projects/kodi/` |
| SHA-256 build | `edc74b5f…21175` (voir le fichier `.sha256` du dépôt) | `site-github/` |
| Thème livré | **Salle Obscure** (or `#E0A32E`), vérifié le 16/11 | `docs/LOOK-SALLE-OBSCURE.md` |
| Version historique validée | 1.0.0 — 68/68 tests, GUI validé le 23/11 (`34d1348c…`) | mémoire projet |
| Versions intermédiaires | 1.1.0, 1.1.1, 1.1.2 — conservées en archives, hors vitrine | `~/ARCHIVES-RESIDUS-20261127/` |

## Conformité du ZIP 1.1.3
- 9 entrées, racine unique `script.ezm/`.
- **Aucun `__pycache__/*.pyc`** : conforme à la règle Kodi « all source files must be included, no pre-compiled files ».
- Vérification : `compileall` OK, 74/74 tests PASS.

## Thème abandonné
- **Nocturne OS / Cinéma Nocturne n'est plus utilisé nulle part** (décision 27/11). Ne plus y consacrer de temps, ne plus l'afficher en vitrine.
