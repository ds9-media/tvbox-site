# Liens Ã  brancher â€” Ã©tat au 29/11/2026

## BranchÃ© (commit `71ed2ed9`)
| Emplacement | Valeur |
|---|---|
| CTA Â« TÃ©lÃ©charger gratuitement Â» (section offre) | `https://github.com/ds9-media/tvbox-site/releases/download/MediaDS9-20261127/MediaDS9.zip` |
| Â« Contact / support Â» | `mailto:sas-ds9@outlook.com` â€” **identitÃ© publique du site** (contact + PayPal) |

## Encore inactifs â€” 2 occurrences `href="#" aria-disabled="true"`
| Bouton | Lien attendu | Ã‰tat |
|---|---|---|
| Contribuer 5 $ | lien de don validÃ© (PayPal / Ko-fi / Interac) | Ã  fournir |
| Contribuer 9,99 $ | lien de don validÃ© | Ã  fournir |

VÃ©rification aprÃ¨s branchement : `grep -c 'href="#"'` dans `index.html` doit retourner **0**.

## RÃ¨gles
- Email public du site : `sas-ds9@outlook.com` (contact, paiements, envoi EZM). DonnÃ©e publique, pas un secret.
- Le Google Apps Script (`licence.py`, `licence_url`) tourne sous le **compte Google** `osvirgil370@gmail.com` â€” adresse distincte, technique.
- Aucun secret (jeton, clÃ© API, identifiant de connexion) dans ce fichier ni dans la page (L7).
- Chaque lien de paiement = publication irrÃ©versible â†’ accord explicite d'Alex (L6).