# Verdict du banc de fiabilite

Genere le 2026-12-08 par scripts/banc_verdict.py. Chiffres lus dans data/banc/, jamais supposes.

Archive depuis le **2026-09-17** : **83** jour(s) d'emissions. 28 jours le **2026-10-14**, borne des 45 jours le **2026-10-31**.
Seuils « ca compte » : vent > 25 km/h, houle > 0.5 m (et 0.8 m publie a cote), courant > 0.25 m/s.
Echeances : J+1, J+3, J+6. Il faut 30 h qualifiantes par echeance.

## Vent
Arbitre : LMML (METAR), 1977 heures observees dont **217** au-dessus du seuil.
**Verdict : gfs_seamless** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| ecmwf_ifs | J+1 | 217 | 5.38 km/h | -3.92 | — | 5.38 | — |
| ecmwf_ifs | J+3 | 216 | 6.51 km/h | -6.12 | — | 6.51 | — |
| ecmwf_ifs | J+6 | 216 | 11.42 km/h | -11.07 | — | 11.42 | — |
| gfs_seamless | J+1 | 217 | 5.00 km/h | +2.63 | — | 5.00 | — |
| gfs_seamless | J+3 | 216 | 5.49 km/h | +1.31 | — | 5.49 | — |
| gfs_seamless | J+6 | 216 | 9.79 km/h | -8.10 | — | 9.79 | — |
| icon_eu | J+1 | 217 | 11.03 km/h | -11.03 | — | 11.03 | — |
| icon_eu | J+3 | 216 | 12.45 km/h | -12.45 | — | 12.45 | — |
| icon_eu | J+6 | 0 | — | — | — | — | — |
| italia_meteo_arpae_icon_2i | J+1 | 217 | 11.56 km/h | -11.56 | — | 11.56 | — |
| italia_meteo_arpae_icon_2i | J+3 | 22 | 12.75 km/h | -12.75 | — | 12.75 | — |
| italia_meteo_arpae_icon_2i | J+6 | 0 | — | — | — | — | — |

## Houle
Arbitre : analyse Copernicus MEDSEA cmems_mod_med_wav_anfc_4.2km_PT1H-i, jours passes, aux 8 points (assimile l'altimetrie, vents ECMWF : independance partielle ; copernicus_houle score pour information, non designable), 15552 heures observees dont **10575** au-dessus du seuil.
**Verdict : ecmwf_wam025** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| copernicus_houle | J+1 | 10444 | 0.11 m | -0.00 | 0.12 | 0.11 | 0.11 |
| copernicus_houle | J+3 | 10426 | 0.17 m | -0.07 | 0.18 | 0.17 | 0.17 |
| copernicus_houle | J+6 | 10379 | 0.40 m | -0.15 | 0.39 | 0.36 | 0.43 |
| ecmwf_wam025 | J+1 | 10444 | 0.19 m | +0.00 | 0.22 | 0.19 | 0.16 |
| ecmwf_wam025 | J+3 | 10426 | 0.22 m | -0.05 | 0.24 | 0.21 | 0.20 |
| ecmwf_wam025 | J+6 | 10379 | 0.39 m | -0.15 | 0.40 | 0.35 | 0.40 |
| meteofrance_wave | J+1 | 10444 | 0.20 m | -0.04 | 0.22 | 0.21 | 0.18 |
| meteofrance_wave | J+3 | 10426 | 0.24 m | -0.09 | 0.26 | 0.25 | 0.22 |
| meteofrance_wave | J+6 | 10379 | 0.40 m | -0.18 | 0.42 | 0.37 | 0.42 |
| ncep_gfswave016 | J+1 | 10444 | 0.22 m | -0.07 | 0.21 | 0.22 | 0.23 |
| ncep_gfswave016 | J+3 | 10426 | 0.29 m | -0.13 | 0.29 | 0.29 | 0.30 |
| ncep_gfswave016 | J+6 | 10379 | 0.45 m | -0.26 | 0.46 | 0.44 | 0.46 |

Au seuil 0.8 m (publie, ne pese pas) : meilleur ecmwf_wam025.

### Controle independant : altimetrie satellite (< 25 km d'un point)
86 heure(s) observee(s) dont 81 au-dessus du seuil ; colonnes lues : VAVH. Meilleur ecmwf_wam025 ; concordance avec le verdict : OUI.

| modele | echeance | heures | MAE | biais |
|---|---|---|---|---|
| copernicus_houle | J+1 | 81 | 0.28 m | -0.20 |
| copernicus_houle | J+3 | 81 | 0.31 m | -0.21 |
| copernicus_houle | J+6 | 81 | 0.45 m | -0.29 |
| ecmwf_wam025 | J+1 | 81 | 0.24 m | -0.18 |
| ecmwf_wam025 | J+3 | 81 | 0.25 m | -0.19 |
| ecmwf_wam025 | J+6 | 81 | 0.40 m | -0.23 |
| meteofrance_wave | J+1 | 81 | 0.24 m | -0.18 |
| meteofrance_wave | J+3 | 81 | 0.27 m | -0.19 |
| meteofrance_wave | J+6 | 81 | 0.46 m | -0.22 |
| ncep_gfswave016 | J+1 | 81 | 0.32 m | -0.27 |
| ncep_gfswave016 | J+3 | 81 | 0.40 m | -0.28 |
| ncep_gfswave016 | J+6 | 81 | 0.59 m | -0.47 |

## Courant
Arbitre : CALYPSO radar HF, mailles a E-Delimara 0.8 km, N-Comino 1.2 km, N-Gozo 1.2 km, N-Qawra 1.4 km, N-Valletta 0.9 km, S-Gozo 1.1 km, S-Lapsi 1.9 km, S-Zurrieq 1.2 km, 6998 heures observees dont **2218** au-dessus du seuil.
**Verdict : meteofrance_currents** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| copernicus_courant | J+1 | 2140 | 0.44 m/s | -0.44 | 0.36 | 0.59 | 0.28 |
| copernicus_courant | J+3 | 2072 | 0.45 m/s | -0.45 | 0.36 | 0.60 | 0.28 |
| copernicus_courant | J+6 | 1928 | 0.44 m/s | -0.44 | 0.35 | 0.60 | 0.28 |
| meteofrance_currents | J+1 | 2140 | 0.41 m/s | -0.41 | 0.32 | 0.55 | 0.27 |
| meteofrance_currents | J+3 | 2072 | 0.41 m/s | -0.41 | 0.32 | 0.56 | 0.28 |
| meteofrance_currents | J+6 | 1941 | 0.42 m/s | -0.42 | 0.31 | 0.57 | 0.30 |

## Lecture
Le verdict designe un modele par variable pour tout l'archipel ; les colonnes nord, est, sud
donnent le MAE par facade, pour information. Un score ne dit rien sans son nombre d'heures.
Ce fichier est reecrit chaque jour ; METHODE.md de l'atlas reprend le verdict une fois par mois.
