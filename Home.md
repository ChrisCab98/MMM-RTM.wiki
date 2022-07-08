Welcome to the MMM-RTM wiki!

# Configuration
Utilisez l'argument "line" sous forme de JSON suivant ce format : 

```
line : [
    {"pointRef" : "00003493", "linePublicCode" : "M1"}
]
```

Vous pouvez renseigner plusieurs lines a afficher de cette marnière : 

```
line : [
    {"pointRef" : "00003493", "linePublicCode" : "M1"},
    {"pointRef" : "00003424", "linePublicCode" : "M2"}
]
```


## Trouvez le "pointRef" de votre arrêt 
1. Rendez-vous sur la page : https://www.lepilote.com
2. Cliquez sur "Horaire"
3. Sélectionnez "RTM" dans le champs "Réseau de transport" et renseignez la ligne souhaiter dans "Numéro ou nom de la ligne"
4. Verifier que la direction prise est la bonne, sinon modifiez la en cliquant sur "Modifier" et "Changer de direction"
5.Ouvrez l'inspecteur web, et cherchez le fichier "GetAllItinary" dans la section "Réseau" (vous pouvez filtrez par XHR / Récupérer)
6. Cherchez votre arrêt par sont nom et récupérez le "pointRef" associé.

