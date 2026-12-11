# Verdict du banc de fiabilite

Genere le 2026-12-11 par scripts/banc_verdict.py. Chiffres lus dans data/banc/, jamais supposes.

Archive depuis le **2026-09-17** : **86** jour(s) d'emissions. 28 jours le **2026-10-14**, borne des 45 jours le **2026-10-31**.
Seuils « ca compte » : vent > 25 km/h, houle > 0.5 m (et 0.8 m publie a cote), courant > 0.25 m/s.
Echeances : J+1, J+3, J+6. Il faut 30 h qualifiantes par echeance.

## Vent
Arbitre : LMML (METAR), 2049 heures observees dont **230** au-dessus du seuil.
**Verdict : gfs_seamless** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| ecmwf_ifs | J+1 | 230 | 5.32 km/h | -3.93 | — | 5.32 | — |
| ecmwf_ifs | J+3 | 229 | 6.64 km/h | -6.28 | — | 6.64 | — |
| ecmwf_ifs | J+6 | 229 | 11.13 km/h | -10.81 | — | 11.13 | — |
| gfs_seamless | J+1 | 230 | 5.10 km/h | +2.84 | — | 5.10 | — |
| gfs_seamless | J+3 | 229 | 5.51 km/h | +0.91 | — | 5.51 | — |
| gfs_seamless | J+6 | 229 | 9.42 km/h | -7.79 | — | 9.42 | — |
| icon_eu | J+1 | 230 | 10.91 km/h | -10.91 | — | 10.91 | — |
| icon_eu | J+3 | 229 | 12.44 km/h | -12.44 | — | 12.44 | — |
| icon_eu | J+6 | 0 | — | — | — | — | — |
| italia_meteo_arpae_icon_2i | J+1 | 230 | 11.54 km/h | -11.54 | — | 11.54 | — |
| italia_meteo_arpae_icon_2i | J+3 | 34 | 11.43 km/h | -11.43 | — | 11.43 | — |
| italia_meteo_arpae_icon_2i | J+6 | 0 | — | — | — | — | — |

## Houle
Arbitre : analyse Copernicus MEDSEA cmems_mod_med_wav_anfc_4.2km_PT1H-i, jours passes, aux 8 points (assimile l'altimetrie, vents ECMWF : independance partielle ; copernicus_houle score pour information, non designable), 16128 heures observees dont **11106** au-dessus du seuil.
**Verdict : ecmwf_wam025** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| copernicus_houle | J+1 | 10975 | 0.11 m | -0.01 | 0.12 | 0.11 | 0.11 |
| copernicus_houle | J+3 | 10957 | 0.17 m | -0.06 | 0.17 | 0.17 | 0.17 |
| copernicus_houle | J+6 | 10910 | 0.41 m | -0.15 | 0.41 | 0.38 | 0.44 |
| ecmwf_wam025 | J+1 | 10975 | 0.20 m | +0.00 | 0.23 | 0.18 | 0.18 |
| ecmwf_wam025 | J+3 | 10957 | 0.23 m | -0.05 | 0.25 | 0.21 | 0.21 |
| ecmwf_wam025 | J+6 | 10910 | 0.39 m | -0.15 | 0.41 | 0.36 | 0.40 |
| meteofrance_wave | J+1 | 10975 | 0.21 m | -0.05 | 0.23 | 0.21 | 0.18 |
| meteofrance_wave | J+3 | 10957 | 0.25 m | -0.09 | 0.27 | 0.25 | 0.22 |
| meteofrance_wave | J+6 | 10910 | 0.41 m | -0.18 | 0.42 | 0.38 | 0.42 |
| ncep_gfswave016 | J+1 | 10975 | 0.22 m | -0.07 | 0.21 | 0.22 | 0.24 |
| ncep_gfswave016 | J+3 | 10957 | 0.30 m | -0.14 | 0.30 | 0.30 | 0.31 |
| ncep_gfswave016 | J+6 | 10910 | 0.46 m | -0.28 | 0.47 | 0.45 | 0.46 |

Au seuil 0.8 m (publie, ne pese pas) : meilleur ecmwf_wam025.

### Controle independant : altimetrie satellite (< 25 km d'un point)
93 heure(s) observee(s) dont 88 au-dessus du seuil ; colonnes lues : VAVH. Meilleur ecmwf_wam025 ; concordance avec le verdict : OUI.

| modele | echeance | heures | MAE | biais |
|---|---|---|---|---|
| copernicus_houle | J+1 | 88 | 0.28 m | -0.20 |
| copernicus_houle | J+3 | 88 | 0.31 m | -0.18 |
| copernicus_houle | J+6 | 88 | 0.52 m | -0.34 |
| ecmwf_wam025 | J+1 | 88 | 0.24 m | -0.18 |
| ecmwf_wam025 | J+3 | 88 | 0.24 m | -0.17 |
| ecmwf_wam025 | J+6 | 88 | 0.46 m | -0.29 |
| meteofrance_wave | J+1 | 88 | 0.23 m | -0.18 |
| meteofrance_wave | J+3 | 88 | 0.27 m | -0.16 |
| meteofrance_wave | J+6 | 88 | 0.51 m | -0.28 |
| ncep_gfswave016 | J+1 | 88 | 0.31 m | -0.25 |
| ncep_gfswave016 | J+3 | 88 | 0.39 m | -0.24 |
| ncep_gfswave016 | J+6 | 88 | 0.59 m | -0.48 |

## Courant
Arbitre : CALYPSO radar HF, mailles a E-Delimara 0.8 km, N-Comino 1.2 km, N-Gozo 1.2 km, N-Qawra 1.4 km, N-Valletta 0.9 km, S-Gozo 1.1 km, S-Lapsi 1.9 km, S-Zurrieq 1.2 km, 7218 heures observees dont **2303** au-dessus du seuil.
**Verdict : meteofrance_currents** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| copernicus_courant | J+1 | 2225 | 0.44 m/s | -0.44 | 0.36 | 0.58 | 0.28 |
| copernicus_courant | J+3 | 2157 | 0.45 m/s | -0.45 | 0.36 | 0.59 | 0.28 |
| copernicus_courant | J+6 | 2013 | 0.44 m/s | -0.44 | 0.35 | 0.59 | 0.28 |
| meteofrance_currents | J+1 | 2225 | 0.41 m/s | -0.41 | 0.32 | 0.55 | 0.27 |
| meteofrance_currents | J+3 | 2157 | 0.41 m/s | -0.41 | 0.32 | 0.56 | 0.28 |
| meteofrance_currents | J+6 | 2026 | 0.42 m/s | -0.42 | 0.31 | 0.57 | 0.30 |

## Lecture
Le verdict designe un modele par variable pour tout l'archipel ; les colonnes nord, est, sud
donnent le MAE par facade, pour information. Un score ne dit rien sans son nombre d'heures.
Ce fichier est reecrit chaque jour ; METHODE.md de l'atlas reprend le verdict une fois par mois.
