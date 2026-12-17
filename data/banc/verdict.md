# Verdict du banc de fiabilite

Genere le 2026-12-17 par scripts/banc_verdict.py. Chiffres lus dans data/banc/, jamais supposes.

Archive depuis le **2026-09-17** : **92** jour(s) d'emissions. 28 jours le **2026-10-14**, borne des 45 jours le **2026-10-31**.
Seuils « ca compte » : vent > 25 km/h, houle > 0.5 m (et 0.8 m publie a cote), courant > 0.25 m/s.
Echeances : J+1, J+3, J+6. Il faut 30 h qualifiantes par echeance.

## Vent
Arbitre : LMML (METAR), 2193 heures observees dont **259** au-dessus du seuil.
**Verdict : gfs_seamless** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| ecmwf_ifs | J+1 | 259 | 5.06 km/h | -3.43 | — | 5.06 | — |
| ecmwf_ifs | J+3 | 258 | 6.23 km/h | -5.54 | — | 6.23 | — |
| ecmwf_ifs | J+6 | 258 | 10.51 km/h | -10.00 | — | 10.51 | — |
| gfs_seamless | J+1 | 259 | 5.85 km/h | +3.85 | — | 5.85 | — |
| gfs_seamless | J+3 | 258 | 6.09 km/h | +2.00 | — | 6.09 | — |
| gfs_seamless | J+6 | 258 | 9.10 km/h | -6.83 | — | 9.10 | — |
| icon_eu | J+1 | 259 | 10.74 km/h | -10.73 | — | 10.74 | — |
| icon_eu | J+3 | 258 | 11.95 km/h | -11.95 | — | 11.95 | — |
| icon_eu | J+6 | 0 | — | — | — | — | — |
| italia_meteo_arpae_icon_2i | J+1 | 259 | 11.39 km/h | -11.39 | — | 11.39 | — |
| italia_meteo_arpae_icon_2i | J+3 | 49 | 12.24 km/h | -12.24 | — | 12.24 | — |
| italia_meteo_arpae_icon_2i | J+6 | 0 | — | — | — | — | — |

## Houle
Arbitre : analyse Copernicus MEDSEA cmems_mod_med_wav_anfc_4.2km_PT1H-i, jours passes, aux 8 points (assimile l'altimetrie, vents ECMWF : independance partielle ; copernicus_houle score pour information, non designable), 17280 heures observees dont **12242** au-dessus du seuil.
**Verdict : ecmwf_wam025** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| copernicus_houle | J+1 | 12111 | 0.12 m | +0.00 | 0.12 | 0.11 | 0.11 |
| copernicus_houle | J+3 | 12093 | 0.18 m | -0.04 | 0.18 | 0.17 | 0.18 |
| copernicus_houle | J+6 | 12046 | 0.42 m | -0.14 | 0.42 | 0.38 | 0.44 |
| ecmwf_wam025 | J+1 | 12111 | 0.21 m | +0.02 | 0.24 | 0.20 | 0.18 |
| ecmwf_wam025 | J+3 | 12093 | 0.24 m | -0.03 | 0.26 | 0.23 | 0.22 |
| ecmwf_wam025 | J+6 | 12046 | 0.41 m | -0.12 | 0.42 | 0.37 | 0.42 |
| meteofrance_wave | J+1 | 12111 | 0.21 m | -0.03 | 0.23 | 0.22 | 0.18 |
| meteofrance_wave | J+3 | 12093 | 0.25 m | -0.07 | 0.27 | 0.26 | 0.23 |
| meteofrance_wave | J+6 | 12046 | 0.41 m | -0.16 | 0.42 | 0.38 | 0.42 |
| ncep_gfswave016 | J+1 | 12111 | 0.23 m | -0.06 | 0.21 | 0.23 | 0.24 |
| ncep_gfswave016 | J+3 | 12093 | 0.31 m | -0.11 | 0.30 | 0.30 | 0.32 |
| ncep_gfswave016 | J+6 | 12046 | 0.47 m | -0.25 | 0.48 | 0.46 | 0.48 |

Au seuil 0.8 m (publie, ne pese pas) : meilleur ecmwf_wam025.

### Controle independant : altimetrie satellite (< 25 km d'un point)
105 heure(s) observee(s) dont 100 au-dessus du seuil ; colonnes lues : VAVH. Meilleur ecmwf_wam025 ; concordance avec le verdict : OUI.

| modele | echeance | heures | MAE | biais |
|---|---|---|---|---|
| copernicus_houle | J+1 | 100 | 0.30 m | -0.21 |
| copernicus_houle | J+3 | 100 | 0.32 m | -0.19 |
| copernicus_houle | J+6 | 100 | 0.49 m | -0.32 |
| ecmwf_wam025 | J+1 | 100 | 0.24 m | -0.18 |
| ecmwf_wam025 | J+3 | 100 | 0.24 m | -0.17 |
| ecmwf_wam025 | J+6 | 100 | 0.45 m | -0.28 |
| meteofrance_wave | J+1 | 100 | 0.24 m | -0.19 |
| meteofrance_wave | J+3 | 100 | 0.28 m | -0.18 |
| meteofrance_wave | J+6 | 100 | 0.49 m | -0.28 |
| ncep_gfswave016 | J+1 | 100 | 0.32 m | -0.27 |
| ncep_gfswave016 | J+3 | 100 | 0.38 m | -0.23 |
| ncep_gfswave016 | J+6 | 100 | 0.60 m | -0.43 |

## Courant
Arbitre : CALYPSO radar HF, mailles a E-Delimara 0.8 km, N-Comino 1.2 km, N-Gozo 1.2 km, N-Qawra 1.4 km, N-Valletta 0.9 km, S-Gozo 1.1 km, S-Lapsi 1.9 km, S-Zurrieq 1.2 km, 7547 heures observees dont **2455** au-dessus du seuil.
**Verdict : meteofrance_currents** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| copernicus_courant | J+1 | 2377 | 0.44 m/s | -0.44 | 0.36 | 0.57 | 0.28 |
| copernicus_courant | J+3 | 2309 | 0.44 m/s | -0.44 | 0.36 | 0.58 | 0.28 |
| copernicus_courant | J+6 | 2165 | 0.44 m/s | -0.43 | 0.35 | 0.58 | 0.28 |
| meteofrance_currents | J+1 | 2377 | 0.41 m/s | -0.41 | 0.32 | 0.54 | 0.27 |
| meteofrance_currents | J+3 | 2309 | 0.41 m/s | -0.41 | 0.31 | 0.54 | 0.28 |
| meteofrance_currents | J+6 | 2178 | 0.42 m/s | -0.42 | 0.31 | 0.56 | 0.30 |

## Lecture
Le verdict designe un modele par variable pour tout l'archipel ; les colonnes nord, est, sud
donnent le MAE par facade, pour information. Un score ne dit rien sans son nombre d'heures.
Ce fichier est reecrit chaque jour ; METHODE.md de l'atlas reprend le verdict une fois par mois.
