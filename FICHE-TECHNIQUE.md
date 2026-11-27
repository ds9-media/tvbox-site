# Fiche technique — faits vérifiés (27/11/2026)

| Objet | Valeur vérifiée | Source |
|---|---|---|
| Moteur | Kodi 21.3 Omega | `Ubuntu-Kodi-OS` / `Ubuntu-Amber-OS` |
| Installateur | `script.ezm` **v1.1.2** | `~/script.ezm-1.1.2.zip` |
| ZIP installateur | 211 080 octets | `ls -la` WSL Kodi |
| SHA-256 installateur | `7bc867bb7fecd5591c1b378a78acc39aa48c730dcbca902181e90cbf65255f76` | `.sha256` WSL Kodi |
| Build complet | `TvBoX-21.3-20261119.zip`, 424 342 830 octets | `~/projects/kodi/` |
| SHA-256 build | `edc74b5f…` (voir le fichier `.sha256` du dépôt) | `site-github/` |
| Ancienne version EZM | 1.0.0 — 68/68 tests, GUI validé le 23/11 | mémoire projet |
| Versions intermédiaires | 1.1.0 (46 359 o), 1.1.1 (210 687 o) | WSL Kodi |

## Point de vigilance avant diffusion du ZIP

Le ZIP 1.1.2 contient des `__pycache__/*.pyc` précompilés (5 fichiers).
À retirer avant toute diffusion publique : règle Kodi « all source files must be
included, no pre-compiled files ». Voir `docs/DIFFUSION-TORRENTS-EZM.md` §2.
