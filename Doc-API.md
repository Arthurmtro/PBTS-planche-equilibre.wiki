# Documentation API V1

Connexion à l'api via l'url de connexion à rasberry et le **port 8080**
ex: `http://pied.local:8080/api/...`


***


# Routes

## Initialisation Planches

url: `/api/fetchCylindersInfos`

Cette url sert à initialiser les planche à l'etat initial, tous les verrins redescendes

## Run Profile

url: `/api/run-profile?profileId=id_du_profile`

On run un profile via son id, passé par param

## Fetch Profiles

url: `/api/fetch-profiles`

Recuperation des profiles stockés sur la rasberry

## Fetch Cylidners

url: `/api/fetch-cylinders`

Recuperation des informations liées au rasberry

