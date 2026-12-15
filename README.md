# VEAF Open Training — The Channel (WW2)

Mission d'entraînement libre de la VEAF sur la carte The Channel (Manche, 1944), jouée sur les serveurs de dcs.veaf.org.
Elle est construite avec VEAF Mission Creation Tools v6 (VMCT).

## Ce qu'il y a dans la mission

- Des slots de chasseurs et de chasseurs-bombardiers de 1944 des deux camps : Spitfire, P-51D, P-47D, Mosquito, F4U-1D, Bf 109 K-4, Fw 190 A-8 et D-9, I-16, TF-51D.
- Deux QRA rouges, à Saint-Omer et à Étaples : des Bf 109 et des Fw 190 décollent quand des avions bleus entrent dans leur zone, d'autant plus nombreux que les bleus le sont (un groupe pour 1 ou 2 bleus, jusqu'à 5 pour 9 ou 10).
- Quatre zones de combat, dans le menu radio F10 : le champ de tir d'Eastchurch (entraînement), les chars de Cassel, la chasse aux U-Boote près de Douvres et le site de V1 au sud-est de Boulogne.
- Une mission de combat : escorter un raid de B-17 sur Étaples.
- Les commandes VEAF habituelles par marqueur F10 (spawn, alias, météo, points nommés…).
- Le contrôle aérien des aérodromes est coupé.

## Construire la mission

Installez d'abord les outils VEAF dans ce dossier, une fois (puis à chaque mise à jour) :

```powershell
.\veaf-tools-updater.exe
```

Puis construisez :

```powershell
.\veaf-tools.exe mission build                       # le .miz du serveur : sécurité active, logs info
.\veaf-tools.exe mission build --profile LOCAL_TEST  # essais sur un poste : sécurité coupée, logs debug
```

Le build écrit `VEAF_OpenTraining_WW2_TheChannel_ICAO_EGLL_AAAAMMJJ.miz` à la racine du dossier.
`EGLL` (Heathrow) est l'aéroport dont le serveur VEAF lit le METAR pour la météo réelle.

## Fichiers

| Chemin | Rôle |
|---|---|
| `mission.yaml` | Nom, ère, modules VEAF, QRA, zones de combat, mission de combat, profils de build |
| `src/mission/` | La mission DCS éclatée (groupes, zones de déclenchement, aérodromes) ; elle s'édite dans l'éditeur de mission, puis s'extrait |
| `src/presets.yaml` | Préréglages radio des avions, repris tels quels de la v5 |
| `src/spawnables.yaml` | Avions que la commande `_spawn` peut faire apparaître (catalogue VEAF repris de la v5) |
| `src/spawn-groups.yaml` | Alias propres à la mission pour `_spawn unit` et `_spawn group` (aucun pour l'instant : le fichier est tout en commentaires) |
| `src/waypoints.yaml` | Plans de vol des groupes joueurs (vides : repris de la v5, qui n'en injectait aucun) |
| `src/versions.yaml` | Variantes météo et heure de la v5, gardées mais coupées (`pipeline.weather: false`) |
| `src/scripts/mission-script.lua` | Code propre à la mission ; aujourd'hui, la liste des réglages v5 abandonnés et leur raison |

`veaf-tools.exe`, `published/` et les `.miz` sont installés ou produits par les outils : ils ne vont pas dans Git.

## Passage de VMCT v5 à v6 (décembre 2026)

La mission a été convertie avec `veaf-tools convert v5`, puis vérifiée à la main.
Ce qui change pour les joueurs :

- Plus de variantes météo : le serveur VEAF fixe la météo et l'heure, comme sur les autres Open Trainings.
- Ni Skynet, ni CTLD, ni CSAR, ni opérations porte-avions : la v5 les chargeait, mais rien dans la mission ne s'en servait (aucun radar, aucun hélicoptère, aucun porte-avions en 1944).
- Les mots de passe VEAF sont ceux des autres Open Trainings ; le mot de passe de niveau L9 de la v5 n'existe plus en v6.
