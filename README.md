# ppl-but--ducatif-
# paypal
#projet de simulation

Clone statique et non officiel de l'interface mobile PayPal, à usage personnel et
éducatif. Aucune affiliation avec PayPal. Code écrit à la main, aucune donnée
collectée, aucune requête réseau.

- `index.html` : l'interface
- `icon.png` : icône du webclip
- `PayPal.mobileconfig` : profil de webclip iOS (généré, ne pas éditer)
- `plist.template` : modèle du profil

## Fonctions

- Solde, transactions et abonnements persistants en `localStorage`
- Paramètres → Profil : changer le nom du compte et la photo
- Paramètres → Profil → « Version » (3 appuis) : panneau admin
  - créer un transfert reçu ou envoyé (nom + montant)
  - fixer le solde, le vider, tout réinitialiser

## Notes

GitHub Pages n'est pas prévu pour du commerce. Un clone de site existant est
toléré à trois conditions : code écrit soi-même, aucune collecte de données,
disclaimer visible. Voir
https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
