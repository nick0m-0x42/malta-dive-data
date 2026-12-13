# Verdict du banc de fiabilite

Genere le 2026-12-13 par scripts/banc_verdict.py. Chiffres lus dans data/banc/, jamais supposes.

Archive depuis le **2026-09-17** : **88** jour(s) d'emissions. 28 jours le **2026-10-14**, borne des 45 jours le **2026-10-31**.
Seuils « ca compte » : vent > 25 km/h, houle > 0.5 m (et 0.8 m publie a cote), courant > 0.25 m/s.
Echeances : J+1, J+3, J+6. Il faut 30 h qualifiantes par echeance.

## Vent
Arbitre : LMML (METAR), 2097 heures observees dont **256** au-dessus du seuil.
**Verdict : gfs_seamless** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| ecmwf_ifs | J+1 | 256 | 5.09 km/h | -3.50 | — | 5.09 | — |
| ecmwf_ifs | J+3 | 255 | 6.28 km/h | -5.59 | — | 6.28 | — |
| ecmwf_ifs | J+6 | 255 | 10.58 km/h | -10.07 | — | 10.58 | — |
| gfs_seamless | J+1 | 256 | 5.82 km/h | +3.79 | — | 5.82 | — |
| gfs_seamless | J+3 | 255 | 6.04 km/h | +1.91 | — | 6.04 | — |
| gfs_seamless | J+6 | 255 | 9.03 km/h | -7.09 | — | 9.03 | — |
| icon_eu | J+1 | 256 | 10.74 km/h | -10.74 | — | 10.74 | — |
| icon_eu | J+3 | 255 | 11.98 km/h | -11.97 | — | 11.98 | — |
| icon_eu | J+6 | 0 | — | — | — | — | — |
| italia_meteo_arpae_icon_2i | J+1 | 256 | 11.40 km/h | -11.40 | — | 11.40 | — |
| italia_meteo_arpae_icon_2i | J+3 | 48 | 12.32 km/h | -12.32 | — | 12.32 | — |
| italia_meteo_arpae_icon_2i | J+6 | 0 | — | — | — | — | — |

## Houle
Arbitre : analyse Copernicus MEDSEA cmems_mod_med_wav_anfc_4.2km_PT1H-i, jours passes, aux 8 points (assimile l'altimetrie, vents ECMWF : independance partielle ; copernicus_houle score pour information, non designable), 16512 heures observees dont **11486** au-dessus du seuil.
**Verdict : ecmwf_wam025** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| copernicus_houle | J+1 | 11355 | 0.12 m | -0.00 | 0.12 | 0.11 | 0.11 |
| copernicus_houle | J+3 | 11337 | 0.18 m | -0.05 | 0.18 | 0.17 | 0.18 |
| copernicus_houle | J+6 | 11290 | 0.41 m | -0.16 | 0.42 | 0.38 | 0.44 |
| ecmwf_wam025 | J+1 | 11355 | 0.20 m | +0.01 | 0.23 | 0.19 | 0.18 |
| ecmwf_wam025 | J+3 | 11337 | 0.23 m | -0.04 | 0.26 | 0.22 | 0.21 |
| ecmwf_wam025 | J+6 | 11290 | 0.40 m | -0.15 | 0.42 | 0.36 | 0.40 |
| meteofrance_wave | J+1 | 11355 | 0.21 m | -0.04 | 0.23 | 0.21 | 0.18 |
| meteofrance_wave | J+3 | 11337 | 0.25 m | -0.07 | 0.27 | 0.26 | 0.23 |
| meteofrance_wave | J+6 | 11290 | 0.41 m | -0.19 | 0.43 | 0.38 | 0.42 |
| ncep_gfswave016 | J+1 | 11355 | 0.22 m | -0.06 | 0.21 | 0.22 | 0.24 |
| ncep_gfswave016 | J+3 | 11337 | 0.30 m | -0.12 | 0.30 | 0.30 | 0.32 |
| ncep_gfswave016 | J+6 | 11290 | 0.47 m | -0.28 | 0.47 | 0.46 | 0.47 |

Au seuil 0.8 m (publie, ne pese pas) : meilleur ecmwf_wam025.

### Controle independant : altimetrie satellite (< 25 km d'un point)
96 heure(s) observee(s) dont 91 au-dessus du seuil ; colonnes lues : VAVH. Meilleur ecmwf_wam025 ; concordance avec le verdict : OUI.

| modele | echeance | heures | MAE | biais |
|---|---|---|---|---|
| copernicus_houle | J+1 | 91 | 0.29 m | -0.21 |
| copernicus_houle | J+3 | 91 | 0.32 m | -0.19 |
| copernicus_houle | J+6 | 91 | 0.51 m | -0.33 |
| ecmwf_wam025 | J+1 | 91 | 0.24 m | -0.19 |
| ecmwf_wam025 | J+3 | 91 | 0.25 m | -0.18 |
| ecmwf_wam025 | J+6 | 91 | 0.47 m | -0.31 |
| meteofrance_wave | J+1 | 91 | 0.24 m | -0.19 |
| meteofrance_wave | J+3 | 91 | 0.27 m | -0.17 |
| meteofrance_wave | J+6 | 91 | 0.52 m | -0.29 |
| ncep_gfswave016 | J+1 | 91 | 0.31 m | -0.25 |
| ncep_gfswave016 | J+3 | 91 | 0.38 m | -0.24 |
| ncep_gfswave016 | J+6 | 91 | 0.60 m | -0.49 |

## Courant
Arbitre : CALYPSO radar HF, mailles a E-Delimara 0.8 km, N-Comino 1.2 km, N-Gozo 1.2 km, N-Qawra 1.4 km, N-Valletta 0.9 km, S-Gozo 1.1 km, S-Lapsi 1.9 km, S-Zurrieq 1.2 km, 7325 heures observees dont **2353** au-dessus du seuil.
**Verdict : meteofrance_currents** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| copernicus_courant | J+1 | 2275 | 0.44 m/s | -0.44 | 0.36 | 0.57 | 0.28 |
| copernicus_courant | J+3 | 2207 | 0.44 m/s | -0.44 | 0.36 | 0.59 | 0.28 |
| copernicus_courant | J+6 | 2063 | 0.44 m/s | -0.44 | 0.35 | 0.58 | 0.28 |
| meteofrance_currents | J+1 | 2275 | 0.41 m/s | -0.41 | 0.32 | 0.54 | 0.27 |
| meteofrance_currents | J+3 | 2207 | 0.41 m/s | -0.41 | 0.32 | 0.55 | 0.28 |
| meteofrance_currents | J+6 | 2076 | 0.42 m/s | -0.42 | 0.31 | 0.56 | 0.30 |

## Lecture
Le verdict designe un modele par variable pour tout l'archipel ; les colonnes nord, est, sud
donnent le MAE par facade, pour information. Un score ne dit rien sans son nombre d'heures.
Ce fichier est reecrit chaque jour ; METHODE.md de l'atlas reprend le verdict une fois par mois.
