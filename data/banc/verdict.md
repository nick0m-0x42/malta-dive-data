# Verdict du banc de fiabilite

Genere le 2026-11-29 par scripts/banc_verdict.py. Chiffres lus dans data/banc/, jamais supposes.

Archive depuis le **2026-09-17** : **74** jour(s) d'emissions. 28 jours le **2026-10-14**, borne des 45 jours le **2026-10-31**.
Seuils « ca compte » : vent > 25 km/h, houle > 0.5 m (et 0.8 m publie a cote), courant > 0.25 m/s.
Echeances : J+1, J+3, J+6. Il faut 30 h qualifiantes par echeance.

## Vent
Arbitre : LMML (METAR), 1761 heures observees dont **202** au-dessus du seuil.
**Verdict : gfs_seamless** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| ecmwf_ifs | J+1 | 202 | 5.57 km/h | -4.11 | — | 5.57 | — |
| ecmwf_ifs | J+3 | 201 | 6.81 km/h | -6.44 | — | 6.81 | — |
| ecmwf_ifs | J+6 | 201 | 11.90 km/h | -11.61 | — | 11.90 | — |
| gfs_seamless | J+1 | 202 | 5.18 km/h | +2.71 | — | 5.18 | — |
| gfs_seamless | J+3 | 201 | 5.79 km/h | +1.38 | — | 5.79 | — |
| gfs_seamless | J+6 | 201 | 9.78 km/h | -7.97 | — | 9.78 | — |
| icon_eu | J+1 | 202 | 11.15 km/h | -11.15 | — | 11.15 | — |
| icon_eu | J+3 | 201 | 12.67 km/h | -12.67 | — | 12.67 | — |
| icon_eu | J+6 | 0 | — | — | — | — | — |
| italia_meteo_arpae_icon_2i | J+1 | 202 | 11.66 km/h | -11.66 | — | 11.66 | — |
| italia_meteo_arpae_icon_2i | J+3 | 11 | 14.82 km/h | -14.82 | — | 14.82 | — |
| italia_meteo_arpae_icon_2i | J+6 | 0 | — | — | — | — | — |

## Houle
Arbitre : analyse Copernicus MEDSEA cmems_mod_med_wav_anfc_4.2km_PT1H-i, jours passes, aux 8 points (assimile l'altimetrie, vents ECMWF : independance partielle ; copernicus_houle score pour information, non designable), 13824 heures observees dont **9001** au-dessus du seuil.
**Verdict : ecmwf_wam025** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| copernicus_houle | J+1 | 8870 | 0.11 m | -0.00 | 0.12 | 0.11 | 0.11 |
| copernicus_houle | J+3 | 8852 | 0.17 m | -0.07 | 0.18 | 0.16 | 0.18 |
| copernicus_houle | J+6 | 8805 | 0.40 m | -0.19 | 0.39 | 0.36 | 0.44 |
| ecmwf_wam025 | J+1 | 8870 | 0.19 m | -0.00 | 0.22 | 0.19 | 0.15 |
| ecmwf_wam025 | J+3 | 8852 | 0.21 m | -0.06 | 0.24 | 0.21 | 0.19 |
| ecmwf_wam025 | J+6 | 8805 | 0.39 m | -0.18 | 0.41 | 0.35 | 0.40 |
| meteofrance_wave | J+1 | 8870 | 0.19 m | -0.04 | 0.21 | 0.21 | 0.17 |
| meteofrance_wave | J+3 | 8852 | 0.24 m | -0.08 | 0.24 | 0.25 | 0.22 |
| meteofrance_wave | J+6 | 8805 | 0.41 m | -0.20 | 0.42 | 0.37 | 0.43 |
| ncep_gfswave016 | J+1 | 8870 | 0.22 m | -0.05 | 0.20 | 0.22 | 0.22 |
| ncep_gfswave016 | J+3 | 8852 | 0.29 m | -0.13 | 0.29 | 0.29 | 0.29 |
| ncep_gfswave016 | J+6 | 8805 | 0.45 m | -0.28 | 0.45 | 0.43 | 0.47 |

Au seuil 0.8 m (publie, ne pese pas) : meilleur ecmwf_wam025.

### Controle independant : altimetrie satellite (< 25 km d'un point)
68 heure(s) observee(s) dont 64 au-dessus du seuil ; colonnes lues : VAVH. Meilleur ecmwf_wam025 ; concordance avec le verdict : OUI.

| modele | echeance | heures | MAE | biais |
|---|---|---|---|---|
| copernicus_houle | J+1 | 64 | 0.30 m | -0.23 |
| copernicus_houle | J+3 | 64 | 0.33 m | -0.23 |
| copernicus_houle | J+6 | 64 | 0.48 m | -0.32 |
| ecmwf_wam025 | J+1 | 64 | 0.25 m | -0.22 |
| ecmwf_wam025 | J+3 | 64 | 0.27 m | -0.22 |
| ecmwf_wam025 | J+6 | 64 | 0.44 m | -0.26 |
| meteofrance_wave | J+1 | 64 | 0.25 m | -0.20 |
| meteofrance_wave | J+3 | 64 | 0.28 m | -0.20 |
| meteofrance_wave | J+6 | 64 | 0.48 m | -0.23 |
| ncep_gfswave016 | J+1 | 64 | 0.34 m | -0.29 |
| ncep_gfswave016 | J+3 | 64 | 0.41 m | -0.27 |
| ncep_gfswave016 | J+6 | 64 | 0.60 m | -0.53 |

## Courant
Arbitre : CALYPSO radar HF, mailles a E-Delimara 0.8 km, N-Comino 1.2 km, N-Gozo 1.2 km, N-Qawra 1.4 km, N-Valletta 0.9 km, S-Gozo 1.1 km, S-Lapsi 1.9 km, S-Zurrieq 1.2 km, 6419 heures observees dont **2059** au-dessus du seuil.
**Verdict : meteofrance_currents** (28 jours et 30 h atteints).

| modele | echeance | heures | MAE | biais | nord | est | sud |
|---|---|---|---|---|---|---|---|
| copernicus_courant | J+1 | 1981 | 0.44 m/s | -0.44 | 0.37 | 0.59 | 0.27 |
| copernicus_courant | J+3 | 1913 | 0.45 m/s | -0.45 | 0.37 | 0.61 | 0.27 |
| copernicus_courant | J+6 | 1804 | 0.44 m/s | -0.44 | 0.36 | 0.61 | 0.27 |
| meteofrance_currents | J+1 | 1981 | 0.41 m/s | -0.41 | 0.33 | 0.55 | 0.26 |
| meteofrance_currents | J+3 | 1913 | 0.42 m/s | -0.42 | 0.33 | 0.57 | 0.27 |
| meteofrance_currents | J+6 | 1782 | 0.42 m/s | -0.42 | 0.32 | 0.58 | 0.29 |

## Lecture
Le verdict designe un modele par variable pour tout l'archipel ; les colonnes nord, est, sud
donnent le MAE par facade, pour information. Un score ne dit rien sans son nombre d'heures.
Ce fichier est reecrit chaque jour ; METHODE.md de l'atlas reprend le verdict une fois par mois.
