Ici seront référencé les erreurs communes pouvant être rencontrées lors de la manipulation de la Raspberry Pi 4

# Erreurs Communes
## Erreur node-gyp
Cette erreur peut être rencontrée lors de l'installation des modules du projet ou lors de son lancement. Ceci signifie que les Build-Essential n'ont pas été correctement installés. Pour ce faire, il faut les installer :
```bash
apt install build-essential
```

## npm Permission denied
Cette erreur signifie que le script du projet n'a pas les permissions nécessaires pour se lancer. Pour ce faire il faut lui donner les permissions : 
```bash
chmod -R 777 node_modules
chmod -R 777 /root/.nvm
```
Désormais vous pouvez lancer votre script sans problèmes