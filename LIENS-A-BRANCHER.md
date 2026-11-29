# Liens à brancher — état au 29/11/2026

## Branché (commit `71ed2ed9`)
| Emplacement | Valeur |
|---|---|
| CTA « Télécharger gratuitement » (section offre) | `https://github.com/ds9-media/tvbox-site/releases/download/MediaDS9-20261127/MediaDS9.zip` |
| « Contact / support » | `mailto:sas-ds9@outlook.com` — **identité publique du site** (contact + PayPal) |

## Encore inactifs — 2 occurrences `href="#" aria-disabled="true"`
| Bouton | Lien attendu | État |
|---|---|---|
| Contribuer 5 $ | lien de don validé (PayPal / Ko-fi / Interac) | à fournir |
| Contribuer 9,99 $ | lien de don validé | à fournir |

Vérification après branchement : `grep -c 'href="#"'` dans `index.html` doit retourner **0**.

## Règles
- Email public du site : `sas-ds9@outlook.com` (contact, paiements, envoi EZM). Donnée publique, pas un secret.
- Le Google Apps Script (`licence.py`, `licence_url`) tourne sous le **compte Google** `osvirgil370@gmail.com` — adresse distincte, technique.
- Aucun secret (jeton, clé API, identifiant de connexion) dans ce fichier ni dans la page (L7).
- Chaque lien de paiement = publication irréversible → accord explicite d'Alex (L6).
