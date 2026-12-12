# Verdict du banc de fiabilite

Genere le 2026-12-12 par scripts/banc_verdict.py. Chiffres lus dans data/banc/, jamais supposes.

Archive depuis le **2026-09-17** : **87** jour(s) d'emissions. 28 jours le **2026-10-14**, borne des 45 jours le **2026-10-31**.
Seuils « ca compte » : vent > 25 km/h, houle > 0.5 m (et 0.8 m publie a cote), courant > 0.25 m/s.
Echeances : J+1, J+3, J+6. Il faut 30 h qualifiantes par echeance.

## Vent
Arbitre : LMML (METAR), 2073 heures observees dont **241** au-dessus du seuil.
**Verdict : gfs_seamless** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| ecmwf_ifs | J+1 | 241 | 5.21 km/h | -3.67 | — | 5.21 | — |
| ecmwf_ifs | J+3 | 240 | 6.51 km/h | -5.87 | — | 6.51 | — |
| ecmwf_ifs | J+6 | 240 | 10.91 km/h | -10.60 | — | 10.91 | — |
| gfs_seamless | J+1 | 241 | 5.43 km/h | +3.27 | — | 5.43 | — |
| gfs_seamless | J+3 | 240 | 5.99 km/h | +1.61 | — | 5.99 | — |
| gfs_seamless | J+6 | 240 | 9.33 km/h | -7.77 | — | 9.33 | — |
| icon_eu | J+1 | 241 | 10.72 km/h | -10.72 | — | 10.72 | — |
| icon_eu | J+3 | 240 | 12.15 km/h | -12.15 | — | 12.15 | — |
| icon_eu | J+6 | 0 | — | — | — | — | — |
| italia_meteo_arpae_icon_2i | J+1 | 241 | 11.36 km/h | -11.36 | — | 11.36 | — |
| italia_meteo_arpae_icon_2i | J+3 | 36 | 11.37 km/h | -11.37 | — | 11.37 | — |
| italia_meteo_arpae_icon_2i | J+6 | 0 | — | — | — | — | — |

## Houle
Arbitre : analyse Copernicus MEDSEA cmems_mod_med_wav_anfc_4.2km_PT1H-i, jours passes, aux 8 points (assimile l'altimetrie, vents ECMWF : independance partielle ; copernicus_houle score pour information, non designable), 16320 heures observees dont **11296** au-dessus du seuil.
**Verdict : ecmwf_wam025** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| copernicus_houle | J+1 | 11165 | 0.11 m | -0.00 | 0.12 | 0.11 | 0.11 |
| copernicus_houle | J+3 | 11147 | 0.17 m | -0.05 | 0.18 | 0.17 | 0.18 |
| copernicus_houle | J+6 | 11100 | 0.41 m | -0.16 | 0.41 | 0.38 | 0.44 |
| ecmwf_wam025 | J+1 | 11165 | 0.20 m | +0.01 | 0.23 | 0.18 | 0.18 |
| ecmwf_wam025 | J+3 | 11147 | 0.23 m | -0.05 | 0.26 | 0.21 | 0.21 |
| ecmwf_wam025 | J+6 | 11100 | 0.39 m | -0.15 | 0.42 | 0.36 | 0.40 |
| meteofrance_wave | J+1 | 11165 | 0.21 m | -0.05 | 0.23 | 0.21 | 0.18 |
| meteofrance_wave | J+3 | 11147 | 0.25 m | -0.08 | 0.27 | 0.25 | 0.23 |
| meteofrance_wave | J+6 | 11100 | 0.41 m | -0.19 | 0.43 | 0.38 | 0.42 |
| ncep_gfswave016 | J+1 | 11165 | 0.22 m | -0.07 | 0.21 | 0.22 | 0.24 |
| ncep_gfswave016 | J+3 | 11147 | 0.30 m | -0.13 | 0.30 | 0.29 | 0.31 |
| ncep_gfswave016 | J+6 | 11100 | 0.46 m | -0.27 | 0.47 | 0.46 | 0.46 |

Au seuil 0.8 m (publie, ne pese pas) : meilleur ecmwf_wam025.

### Controle independant : altimetrie satellite (< 25 km d'un point)
96 heure(s) observee(s) dont 91 au-dessus du seuil ; colonnes lues : VAVH. Meilleur ecmwf_wam025 ; concordance avec le verdict : OUI.

| modele | echeance | heures | MAE | biais |
|---|---|---|---|---|
| copernicus_houle | J+1 | 91 | 0.30 m | -0.21 |
| copernicus_houle | J+3 | 91 | 0.32 m | -0.19 |
| copernicus_houle | J+6 | 91 | 0.51 m | -0.34 |
| ecmwf_wam025 | J+1 | 91 | 0.24 m | -0.19 |
| ecmwf_wam025 | J+3 | 91 | 0.25 m | -0.18 |
| ecmwf_wam025 | J+6 | 91 | 0.48 m | -0.31 |
| meteofrance_wave | J+1 | 91 | 0.24 m | -0.19 |
| meteofrance_wave | J+3 | 91 | 0.27 m | -0.17 |
| meteofrance_wave | J+6 | 91 | 0.52 m | -0.29 |
| ncep_gfswave016 | J+1 | 91 | 0.31 m | -0.25 |
| ncep_gfswave016 | J+3 | 91 | 0.38 m | -0.24 |
| ncep_gfswave016 | J+6 | 91 | 0.60 m | -0.49 |

## Courant
Arbitre : CALYPSO radar HF, mailles a E-Delimara 0.8 km, N-Comino 1.2 km, N-Gozo 1.2 km, N-Qawra 1.4 km, N-Valletta 0.9 km, S-Gozo 1.1 km, S-Lapsi 1.9 km, S-Zurrieq 1.2 km, 7251 heures observees dont **2321** au-dessus du seuil.
**Verdict : meteofrance_currents** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| copernicus_courant | J+1 | 2243 | 0.44 m/s | -0.44 | 0.36 | 0.58 | 0.28 |
| copernicus_courant | J+3 | 2175 | 0.45 m/s | -0.45 | 0.36 | 0.59 | 0.28 |
| copernicus_courant | J+6 | 2031 | 0.44 m/s | -0.44 | 0.35 | 0.59 | 0.28 |
| meteofrance_currents | J+1 | 2243 | 0.41 m/s | -0.41 | 0.32 | 0.55 | 0.27 |
| meteofrance_currents | J+3 | 2175 | 0.41 m/s | -0.41 | 0.32 | 0.55 | 0.28 |
| meteofrance_currents | J+6 | 2044 | 0.42 m/s | -0.42 | 0.31 | 0.57 | 0.30 |

## Lecture
Le verdict designe un modele par variable pour tout l'archipel ; les colonnes nord, est, sud
donnent le MAE par facade, pour information. Un score ne dit rien sans son nombre d'heures.
Ce fichier est reecrit chaque jour ; METHODE.md de l'atlas reprend le verdict une fois par mois.
