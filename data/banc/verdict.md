# Verdict du banc de fiabilite

Genere le 2026-12-22 par scripts/banc_verdict.py. Chiffres lus dans data/banc/, jamais supposes.

Archive depuis le **2026-09-17** : **97** jour(s) d'emissions. 28 jours le **2026-10-14**, borne des 45 jours le **2026-10-31**.
Seuils « ca compte » : vent > 25 km/h, houle > 0.5 m (et 0.8 m publie a cote), courant > 0.25 m/s.
Echeances : J+1, J+3, J+6. Il faut 30 h qualifiantes par echeance.

## Vent
Arbitre : LMML (METAR), 2313 heures observees dont **268** au-dessus du seuil.
**Verdict : gfs_seamless** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| ecmwf_ifs | J+1 | 268 | 4.93 km/h | -3.33 | — | 4.93 | — |
| ecmwf_ifs | J+3 | 267 | 6.14 km/h | -5.26 | — | 6.14 | — |
| ecmwf_ifs | J+6 | 267 | 10.57 km/h | -10.09 | — | 10.57 | — |
| gfs_seamless | J+1 | 268 | 5.88 km/h | +3.94 | — | 5.88 | — |
| gfs_seamless | J+3 | 267 | 6.11 km/h | +2.16 | — | 6.11 | — |
| gfs_seamless | J+6 | 267 | 8.93 km/h | -6.57 | — | 8.93 | — |
| icon_eu | J+1 | 268 | 10.58 km/h | -10.57 | — | 10.58 | — |
| icon_eu | J+3 | 267 | 11.80 km/h | -11.80 | — | 11.80 | — |
| icon_eu | J+6 | 0 | — | — | — | — | — |
| italia_meteo_arpae_icon_2i | J+1 | 268 | 11.30 km/h | -11.30 | — | 11.30 | — |
| italia_meteo_arpae_icon_2i | J+3 | 49 | 12.24 km/h | -12.24 | — | 12.24 | — |
| italia_meteo_arpae_icon_2i | J+6 | 0 | — | — | — | — | — |

## Houle
Arbitre : analyse Copernicus MEDSEA cmems_mod_med_wav_anfc_4.2km_PT1H-i, jours passes, aux 8 points (assimile l'altimetrie, vents ECMWF : independance partielle ; copernicus_houle score pour information, non designable), 18240 heures observees dont **13084** au-dessus du seuil.
**Verdict : ecmwf_wam025** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| copernicus_houle | J+1 | 12953 | 0.11 m | +0.00 | 0.12 | 0.11 | 0.11 |
| copernicus_houle | J+3 | 12935 | 0.17 m | -0.03 | 0.18 | 0.16 | 0.18 |
| copernicus_houle | J+6 | 12888 | 0.40 m | -0.13 | 0.40 | 0.36 | 0.44 |
| ecmwf_wam025 | J+1 | 12953 | 0.21 m | +0.02 | 0.24 | 0.20 | 0.18 |
| ecmwf_wam025 | J+3 | 12935 | 0.24 m | -0.02 | 0.27 | 0.23 | 0.21 |
| ecmwf_wam025 | J+6 | 12888 | 0.41 m | -0.10 | 0.42 | 0.37 | 0.41 |
| meteofrance_wave | J+1 | 12953 | 0.21 m | -0.03 | 0.24 | 0.22 | 0.18 |
| meteofrance_wave | J+3 | 12935 | 0.26 m | -0.06 | 0.28 | 0.26 | 0.22 |
| meteofrance_wave | J+6 | 12888 | 0.41 m | -0.15 | 0.42 | 0.37 | 0.41 |
| ncep_gfswave016 | J+1 | 12953 | 0.23 m | -0.07 | 0.22 | 0.22 | 0.24 |
| ncep_gfswave016 | J+3 | 12935 | 0.30 m | -0.11 | 0.30 | 0.29 | 0.31 |
| ncep_gfswave016 | J+6 | 12888 | 0.46 m | -0.24 | 0.46 | 0.45 | 0.47 |

Au seuil 0.8 m (publie, ne pese pas) : meilleur ecmwf_wam025.

### Controle independant : altimetrie satellite (< 25 km d'un point)
116 heure(s) observee(s) dont 111 au-dessus du seuil ; colonnes lues : VAVH. Meilleur ecmwf_wam025 ; concordance avec le verdict : OUI.

| modele | echeance | heures | MAE | biais |
|---|---|---|---|---|
| copernicus_houle | J+1 | 111 | 0.28 m | -0.20 |
| copernicus_houle | J+3 | 111 | 0.32 m | -0.15 |
| copernicus_houle | J+6 | 111 | 0.47 m | -0.28 |
| ecmwf_wam025 | J+1 | 111 | 0.23 m | -0.16 |
| ecmwf_wam025 | J+3 | 111 | 0.26 m | -0.12 |
| ecmwf_wam025 | J+6 | 111 | 0.46 m | -0.21 |
| meteofrance_wave | J+1 | 111 | 0.23 m | -0.16 |
| meteofrance_wave | J+3 | 111 | 0.29 m | -0.12 |
| meteofrance_wave | J+6 | 111 | 0.49 m | -0.22 |
| ncep_gfswave016 | J+1 | 111 | 0.30 m | -0.24 |
| ncep_gfswave016 | J+3 | 111 | 0.39 m | -0.18 |
| ncep_gfswave016 | J+6 | 111 | 0.58 m | -0.41 |

## Courant
Arbitre : CALYPSO radar HF, mailles a E-Delimara 0.8 km, N-Comino 1.2 km, N-Gozo 1.2 km, N-Qawra 1.4 km, N-Valletta 0.9 km, S-Gozo 1.1 km, S-Lapsi 1.9 km, S-Zurrieq 1.2 km, 7862 heures observees dont **2611** au-dessus du seuil.
**Verdict : meteofrance_currents** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| copernicus_courant | J+1 | 2533 | 0.47 m/s | -0.46 | 0.35 | 0.62 | 0.28 |
| copernicus_courant | J+3 | 2465 | 0.47 m/s | -0.47 | 0.36 | 0.63 | 0.28 |
| copernicus_courant | J+6 | 2321 | 0.47 m/s | -0.47 | 0.34 | 0.64 | 0.28 |
| meteofrance_currents | J+1 | 2533 | 0.44 m/s | -0.44 | 0.31 | 0.60 | 0.27 |
| meteofrance_currents | J+3 | 2465 | 0.44 m/s | -0.44 | 0.31 | 0.60 | 0.28 |
| meteofrance_currents | J+6 | 2334 | 0.45 m/s | -0.45 | 0.31 | 0.62 | 0.30 |

## Lecture
Le verdict designe un modele par variable pour tout l'archipel ; les colonnes nord, est, sud
donnent le MAE par facade, pour information. Un score ne dit rien sans son nombre d'heures.
Ce fichier est reecrit chaque jour ; METHODE.md de l'atlas reprend le verdict une fois par mois.
