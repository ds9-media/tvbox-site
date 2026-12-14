# Liens à brancher — état au 29/11/2026

## Tous branchés (commit `8710c2e0`)
| Emplacement | Valeur |
|---|---|
| CTA « Télécharger gratuitement » (section offre) | `https://github.com/ds9-media/tvbox-site/releases/download/MediaDS9-20261212/MediaDS9.zip` |
| « Télécharger EZM-Express » (en-tête + carte offre, depuis le 12/12/2026) | `https://github.com/ds9-media/tvbox-site/releases/download/EZM-2.0.1/script.ezm-2.0.1.zip` (2.0.1 depuis le 14/12/2026 ; le build servi par EZM est MediaDS9-20261212) |
| « Contact / support » | `mailto:sas-ds9@outlook.com` |
| « Contribuer 5 $ » | `mailto:sas-ds9@outlook.com?subject=Contribution%205%20%24%20-%20SAS%20DS9` |
| « Contribuer 9,99 $ » | `mailto:sas-ds9@outlook.com?subject=Contribution%209%2C99%20%24%20-%20SAS%20DS9` |

Vérification : `grep -c 'href="#"'` dans `index.html` = **0** (contrôlé via l'API GitHub).

## Responsabilité Alex — banque
- `sas-ds9@outlook.com` = **identité publique du site** : contact, virements Interac, envoi d'EZM. Donnée publique, pas un secret.
- Compte bancaire canadien actif + **auto-dépôt Interac** configuré avec cette adresse : à faire par Alex. Tant que ce n'est pas en place, les boutons ouvrent bien l'email mais aucun paiement ne peut être reçu.
- EQ Bank (R4) et la correction des comptes PayPal/Square (R1–R2) restent à traiter par Alex.

## Règles
- L'Apps Script Google (`licence.py`, `licence_url`) tourne sous le compte technique `osvirgil370@gmail.com` — adresse distincte de l'email public.
- Aucun secret (jeton, clé API, identifiant de connexion) dans ce fichier ni dans la page (L7).
- Le branchement des liens a été fait sur instruction explicite d'Alex (L6 levé le 29/11).
