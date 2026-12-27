# Verdict du banc de fiabilite

Genere le 2026-12-27 par scripts/banc_verdict.py. Chiffres lus dans data/banc/, jamais supposes.

Archive depuis le **2026-09-17** : **102** jour(s) d'emissions. 28 jours le **2026-10-14**, borne des 45 jours le **2026-10-31**.
Seuils « ca compte » : vent > 25 km/h, houle > 0.5 m (et 0.8 m publie a cote), courant > 0.25 m/s.
Echeances : J+1, J+3, J+6. Il faut 30 h qualifiantes par echeance.

## Vent
Arbitre : LMML (METAR), 2433 heures observees dont **291** au-dessus du seuil.
**Verdict : gfs_seamless** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| ecmwf_ifs | J+1 | 291 | 4.99 km/h | -3.36 | — | 4.99 | — |
| ecmwf_ifs | J+3 | 290 | 5.92 km/h | -4.84 | — | 5.92 | — |
| ecmwf_ifs | J+6 | 290 | 10.35 km/h | -9.88 | — | 10.35 | — |
| gfs_seamless | J+1 | 291 | 5.83 km/h | +3.88 | — | 5.83 | — |
| gfs_seamless | J+3 | 290 | 6.39 km/h | +1.61 | — | 6.39 | — |
| gfs_seamless | J+6 | 290 | 8.62 km/h | -6.31 | — | 8.62 | — |
| icon_eu | J+1 | 291 | 10.62 km/h | -10.61 | — | 10.62 | — |
| icon_eu | J+3 | 290 | 12.05 km/h | -12.05 | — | 12.05 | — |
| icon_eu | J+6 | 0 | — | — | — | — | — |
| italia_meteo_arpae_icon_2i | J+1 | 291 | 11.26 km/h | -11.26 | — | 11.26 | — |
| italia_meteo_arpae_icon_2i | J+3 | 50 | 12.34 km/h | -12.34 | — | 12.34 | — |
| italia_meteo_arpae_icon_2i | J+6 | 0 | — | — | — | — | — |

## Houle
Arbitre : analyse Copernicus MEDSEA cmems_mod_med_wav_anfc_4.2km_PT1H-i, jours passes, aux 8 points (assimile l'altimetrie, vents ECMWF : independance partielle ; copernicus_houle score pour information, non designable), 19200 heures observees dont **14014** au-dessus du seuil.
**Verdict : ecmwf_wam025** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| copernicus_houle | J+1 | 13883 | 0.11 m | +0.00 | 0.12 | 0.11 | 0.11 |
| copernicus_houle | J+3 | 13865 | 0.18 m | -0.02 | 0.18 | 0.16 | 0.18 |
| copernicus_houle | J+6 | 13818 | 0.41 m | -0.12 | 0.41 | 0.36 | 0.45 |
| ecmwf_wam025 | J+1 | 13883 | 0.21 m | +0.03 | 0.24 | 0.21 | 0.17 |
| ecmwf_wam025 | J+3 | 13865 | 0.24 m | -0.00 | 0.27 | 0.24 | 0.22 |
| ecmwf_wam025 | J+6 | 13818 | 0.42 m | -0.07 | 0.44 | 0.39 | 0.43 |
| meteofrance_wave | J+1 | 13883 | 0.21 m | -0.03 | 0.24 | 0.22 | 0.18 |
| meteofrance_wave | J+3 | 13865 | 0.26 m | -0.04 | 0.28 | 0.27 | 0.22 |
| meteofrance_wave | J+6 | 13818 | 0.42 m | -0.13 | 0.43 | 0.38 | 0.43 |
| ncep_gfswave016 | J+1 | 13883 | 0.23 m | -0.06 | 0.22 | 0.22 | 0.24 |
| ncep_gfswave016 | J+3 | 13865 | 0.31 m | -0.10 | 0.31 | 0.29 | 0.32 |
| ncep_gfswave016 | J+6 | 13818 | 0.47 m | -0.21 | 0.47 | 0.45 | 0.50 |

Au seuil 0.8 m (publie, ne pese pas) : meilleur ecmwf_wam025.

### Controle independant : altimetrie satellite (< 25 km d'un point)
119 heure(s) observee(s) dont 114 au-dessus du seuil ; colonnes lues : VAVH. Meilleur ecmwf_wam025 ; concordance avec le verdict : OUI.

| modele | echeance | heures | MAE | biais |
|---|---|---|---|---|
| copernicus_houle | J+1 | 114 | 0.29 m | -0.20 |
| copernicus_houle | J+3 | 114 | 0.32 m | -0.15 |
| copernicus_houle | J+6 | 114 | 0.48 m | -0.29 |
| ecmwf_wam025 | J+1 | 114 | 0.24 m | -0.16 |
| ecmwf_wam025 | J+3 | 114 | 0.26 m | -0.12 |
| ecmwf_wam025 | J+6 | 114 | 0.47 m | -0.22 |
| meteofrance_wave | J+1 | 114 | 0.23 m | -0.17 |
| meteofrance_wave | J+3 | 114 | 0.30 m | -0.12 |
| meteofrance_wave | J+6 | 114 | 0.49 m | -0.23 |
| ncep_gfswave016 | J+1 | 114 | 0.31 m | -0.25 |
| ncep_gfswave016 | J+3 | 114 | 0.40 m | -0.19 |
| ncep_gfswave016 | J+6 | 114 | 0.60 m | -0.43 |

## Courant
Arbitre : CALYPSO radar HF, mailles a E-Delimara 0.8 km, N-Comino 1.2 km, N-Gozo 1.2 km, N-Qawra 1.4 km, N-Valletta 0.9 km, S-Gozo 1.1 km, S-Lapsi 1.9 km, S-Zurrieq 1.2 km, 8276 heures observees dont **2831** au-dessus du seuil.
**Verdict : meteofrance_currents** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| copernicus_courant | J+1 | 2753 | 0.46 m/s | -0.46 | 0.35 | 0.61 | 0.28 |
| copernicus_courant | J+3 | 2685 | 0.47 m/s | -0.47 | 0.35 | 0.62 | 0.28 |
| copernicus_courant | J+6 | 2541 | 0.46 m/s | -0.46 | 0.34 | 0.62 | 0.28 |
| meteofrance_currents | J+1 | 2753 | 0.44 m/s | -0.44 | 0.31 | 0.60 | 0.26 |
| meteofrance_currents | J+3 | 2685 | 0.45 m/s | -0.45 | 0.31 | 0.61 | 0.28 |
| meteofrance_currents | J+6 | 2554 | 0.45 m/s | -0.45 | 0.31 | 0.62 | 0.30 |

## Lecture
Le verdict designe un modele par variable pour tout l'archipel ; les colonnes nord, est, sud
donnent le MAE par facade, pour information. Un score ne dit rien sans son nombre d'heures.
Ce fichier est reecrit chaque jour ; METHODE.md de l'atlas reprend le verdict une fois par mois.
