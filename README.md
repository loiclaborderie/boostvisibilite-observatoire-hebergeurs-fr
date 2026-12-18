# Observatoire des prix de renouvellement hébergeurs France (Décembre 2026)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25367719.svg)](https://doi.org/10.5281/zenodo.25367719)

Jeu de données ouvert (CSV) comparant les tarifs d’appel promotionnels et les tarifs réels de renouvellement sur 1, 3 et 5 ans (HT et TTC, TVA 20 %) de **8 hébergeurs web majeurs en France / UE / Suisse** (10 formules mutualisées et cloud).

- **Étude complète & méthodologie :** [BoostVisibilité — Observatoire des prix de renouvellement hébergeurs France](https://boostvisibilite.com/guides/observatoire-prix-renouvellement-hebergeurs)
- **Simulateur interactif (1 à 5 ans) :** [Calculateur de coût réel d’hébergement web](https://boostvisibilite.com/outils/calculateur-cout-hebergement)
- **Licence :** Creative Commons Attribution 4.0 International (CC BY 4.0)

> *English summary:* Open CSV dataset tracking introductory promo vs. real 1-, 3-, and 5-year renewal costs (excl. and incl. 20% French VAT) across 10 shared/cloud hosting plans from 8 major web hosts serving France (LWS, Hostinger, OVHcloud, Infomaniak, Ex2, o2switch, IONOS, PlanetHoster).

## Enseignements clés (Décembre 2026)

- **8 formules sur 10** appliquent une hausse au renouvellement comprise entre **+100 % et +1 000 %** dès la fin de la période promotionnelle.
- **Plus forts chocs au 13e mois :** IONOS Plus (`+1 000 %`), o2switch Cloud (`+700 %`), OVHcloud Pro (`+234 %`).
- **Tarifs stables sur 5 ans :** seuls **Infomaniak Hébergement Web** (`5,75 €/mois HT` constant, `414 € TTC` sur 5 ans) et **o2switch Grow** (`~7,00 €/mois HT`, `504 € TTC` sur 5 ans) évitent l’effet falaise en année 2.

## Schéma du fichier (`observatoire-prix-renouvellement-hebergeurs-fr-2026.csv`)

| Colonne | Description |
| :--- | :--- |
| `hebergeur_formule` | Nom de l’hébergeur et de la formule (10 lignes) |
| `juridiction_data` | Localisation / juridiction des datacenters |
| `prix_appel_ht_eur_mois` | Prix mensuel promotionnel HT (€) |
| `duree_promo_mois` | Durée de la période promo en mois (`0` = tarif stable) |
| `renouvellement_ht_eur_mois` | Tarif mensuel de renouvellement HT (€) |
| `hausse_pct` | Hausse constatée au renouvellement |
| `cout_1an_ht_eur` | Coût cumulé 1 an HT (€, hors domaine an 2+) |
| `cout_3ans_ht_eur` | Coût cumulé 3 ans HT (€) |
| `cout_5ans_ht_eur` | Coût cumulé 5 ans HT (€) |
| `cout_5ans_ttc_eur` | Coût cumulé 5 ans TTC (€, TVA 20 %) |
| `notes` | Précisions méthodologiques (engagement 48 mois, paliers) |

## Citation

> BoostVisibilité (2026). *Observatoire des prix de renouvellement hébergeurs France (déc. 2026)* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25367719 — Full study: https://boostvisibilite.com/guides/observatoire-prix-renouvellement-hebergeurs
