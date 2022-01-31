# Documentation API V1

Connexion à l'api via l'url de connexion à rasberry et le **port 8080**
ex: `http://pied.local:8080/api/...`


***


# Routes

## Initialisation Planches

url: `api_url/api/fetchCylindersInfos`

Cette url sert à initialiser les planche à l'etat initial, tous les verrins redescendes

## Run Profile

url: `api_url/api/run-profile?profileId=id_du_profile`

On run un profile via son id, passé par param

