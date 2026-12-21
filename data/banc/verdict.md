# Verdict du banc de fiabilite

Genere le 2026-12-21 par scripts/banc_verdict.py. Chiffres lus dans data/banc/, jamais supposes.

Archive depuis le **2026-09-17** : **96** jour(s) d'emissions. 28 jours le **2026-10-14**, borne des 45 jours le **2026-10-31**.
Seuils « ca compte » : vent > 25 km/h, houle > 0.5 m (et 0.8 m publie a cote), courant > 0.25 m/s.
Echeances : J+1, J+3, J+6. Il faut 30 h qualifiantes par echeance.

## Vent
Arbitre : LMML (METAR), 2289 heures observees dont **260** au-dessus du seuil.
**Verdict : gfs_seamless** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| ecmwf_ifs | J+1 | 260 | 5.04 km/h | -3.41 | — | 5.04 | — |
| ecmwf_ifs | J+3 | 259 | 6.22 km/h | -5.51 | — | 6.22 | — |
| ecmwf_ifs | J+6 | 259 | 10.48 km/h | -9.97 | — | 10.48 | — |
| gfs_seamless | J+1 | 260 | 5.86 km/h | +3.86 | — | 5.86 | — |
| gfs_seamless | J+3 | 259 | 6.09 km/h | +2.02 | — | 6.09 | — |
| gfs_seamless | J+6 | 259 | 9.08 km/h | -6.79 | — | 9.08 | — |
| icon_eu | J+1 | 260 | 10.71 km/h | -10.71 | — | 10.71 | — |
| icon_eu | J+3 | 259 | 11.94 km/h | -11.94 | — | 11.94 | — |
| icon_eu | J+6 | 0 | — | — | — | — | — |
| italia_meteo_arpae_icon_2i | J+1 | 260 | 11.36 km/h | -11.36 | — | 11.36 | — |
| italia_meteo_arpae_icon_2i | J+3 | 49 | 12.24 km/h | -12.24 | — | 12.24 | — |
| italia_meteo_arpae_icon_2i | J+6 | 0 | — | — | — | — | — |

## Houle
Arbitre : analyse Copernicus MEDSEA cmems_mod_med_wav_anfc_4.2km_PT1H-i, jours passes, aux 8 points (assimile l'altimetrie, vents ECMWF : independance partielle ; copernicus_houle score pour information, non designable), 18048 heures observees dont **12892** au-dessus du seuil.
**Verdict : ecmwf_wam025** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| copernicus_houle | J+1 | 12761 | 0.12 m | +0.00 | 0.12 | 0.11 | 0.11 |
| copernicus_houle | J+3 | 12743 | 0.17 m | -0.03 | 0.18 | 0.16 | 0.18 |
| copernicus_houle | J+6 | 12696 | 0.41 m | -0.13 | 0.41 | 0.37 | 0.44 |
| ecmwf_wam025 | J+1 | 12761 | 0.21 m | +0.02 | 0.24 | 0.20 | 0.18 |
| ecmwf_wam025 | J+3 | 12743 | 0.24 m | -0.03 | 0.26 | 0.23 | 0.21 |
| ecmwf_wam025 | J+6 | 12696 | 0.41 m | -0.10 | 0.42 | 0.37 | 0.42 |
| meteofrance_wave | J+1 | 12761 | 0.21 m | -0.03 | 0.23 | 0.22 | 0.18 |
| meteofrance_wave | J+3 | 12743 | 0.26 m | -0.06 | 0.27 | 0.26 | 0.23 |
| meteofrance_wave | J+6 | 12696 | 0.41 m | -0.15 | 0.42 | 0.38 | 0.42 |
| ncep_gfswave016 | J+1 | 12761 | 0.23 m | -0.07 | 0.21 | 0.23 | 0.24 |
| ncep_gfswave016 | J+3 | 12743 | 0.30 m | -0.11 | 0.30 | 0.29 | 0.32 |
| ncep_gfswave016 | J+6 | 12696 | 0.46 m | -0.25 | 0.47 | 0.45 | 0.47 |

Au seuil 0.8 m (publie, ne pese pas) : meilleur ecmwf_wam025.

### Controle independant : altimetrie satellite (< 25 km d'un point)
111 heure(s) observee(s) dont 106 au-dessus du seuil ; colonnes lues : VAVH. Meilleur ecmwf_wam025 ; concordance avec le verdict : OUI.

| modele | echeance | heures | MAE | biais |
|---|---|---|---|---|
| copernicus_houle | J+1 | 106 | 0.29 m | -0.21 |
| copernicus_houle | J+3 | 106 | 0.31 m | -0.17 |
| copernicus_houle | J+6 | 106 | 0.48 m | -0.30 |
| ecmwf_wam025 | J+1 | 106 | 0.23 m | -0.17 |
| ecmwf_wam025 | J+3 | 106 | 0.24 m | -0.15 |
| ecmwf_wam025 | J+6 | 106 | 0.47 m | -0.23 |
| meteofrance_wave | J+1 | 106 | 0.23 m | -0.18 |
| meteofrance_wave | J+3 | 106 | 0.28 m | -0.15 |
| meteofrance_wave | J+6 | 106 | 0.50 m | -0.23 |
| ncep_gfswave016 | J+1 | 106 | 0.31 m | -0.26 |
| ncep_gfswave016 | J+3 | 106 | 0.37 m | -0.22 |
| ncep_gfswave016 | J+6 | 106 | 0.60 m | -0.43 |

## Courant
Arbitre : CALYPSO radar HF, mailles a E-Delimara 0.8 km, N-Comino 1.2 km, N-Gozo 1.2 km, N-Qawra 1.4 km, N-Valletta 0.9 km, S-Gozo 1.1 km, S-Lapsi 1.9 km, S-Zurrieq 1.2 km, 7811 heures observees dont **2583** au-dessus du seuil.
**Verdict : meteofrance_currents** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| copernicus_courant | J+1 | 2505 | 0.45 m/s | -0.45 | 0.35 | 0.60 | 0.28 |
| copernicus_courant | J+3 | 2437 | 0.46 m/s | -0.46 | 0.36 | 0.61 | 0.28 |
| copernicus_courant | J+6 | 2293 | 0.45 m/s | -0.45 | 0.34 | 0.61 | 0.28 |
| meteofrance_currents | J+1 | 2505 | 0.43 m/s | -0.42 | 0.31 | 0.57 | 0.27 |
| meteofrance_currents | J+3 | 2437 | 0.43 m/s | -0.43 | 0.31 | 0.58 | 0.28 |
| meteofrance_currents | J+6 | 2306 | 0.44 m/s | -0.44 | 0.31 | 0.59 | 0.30 |

## Lecture
Le verdict designe un modele par variable pour tout l'archipel ; les colonnes nord, est, sud
donnent le MAE par facade, pour information. Un score ne dit rien sans son nombre d'heures.
Ce fichier est reecrit chaque jour ; METHODE.md de l'atlas reprend le verdict une fois par mois.
