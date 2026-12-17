# BandFinder 🎸

Trouve des musiciens près de chez toi, dans un rayon donné, à partir d'une ville ou d'un code postal.

**État actuel : prototype visuel.** Les profils affichés sont fictifs et servent à valider l'interface : carte avec épingles, rayon de recherche ajustable, filtres par instrument, style, niveau et objectif, et ajout de profil en démo locale.

## Principes

- **Vie privée d'abord** : on affiche une ville et un secteur postal (3 premiers caractères), jamais une adresse exacte. Les épingles sont placées au niveau du secteur, avec un léger décalage.
- **Pour tout le monde** : musiciens de tous niveaux, du jam occasionnel au projet studio.
- **Simple à héberger** : une seule page HTML autonome, comme les autres projets personnels de Richard.

## Technique

- `index.html` : page autonome (HTML/CSS/JavaScript), aucun build.
- Carte : [Leaflet](https://leafletjs.com/) + tuiles [OpenStreetMap](https://www.openstreetmap.org/).
- Recherche de ville / code postal : géocodage [Nominatim](https://nominatim.openstreetmap.org/) (Canada).
- Distances calculées à vol d'oiseau (formule de haversine).

## Prochaines étapes envisagées

1. Comptes utilisateurs et vrais profils persistants (base de données, ex. Supabase ou Firebase).
2. Messagerie ou contact intégré entre musiciens.
3. Annonces de bands qui cherchent un membre (l'inverse d'un profil de musicien).
4. Filtres supplémentaires : disponibilités, âge, équipement, transport.
5. Modération et signalement.
