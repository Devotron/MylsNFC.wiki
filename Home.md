# Wiki du projet MylsNFC

## Archi :  
* Application Web,
* Application Android,
* API REST,
* BDD : FireBase.


***

* **Application Web :**

Pour ce lot du projet, nous avons décider de le développer avec Angular 5.
Angular est un framework pour le développement d'application web.  
Au niveau de l'interface utilisateur, la librairie graphique [Clarity](https://vmware.github.io/clarity/) est utilisée.

* **API REST :**

Une API REST développée en JEE avec le framework JERSEY.

## Cas d'utilisation :  

Saisie des informations du colis sur l'application;
Envoi des informations à l'API REST;
Persistance des données sur FireBase;
Inscription des informations sur le tag NFC;
Lecture des informations par un livreur (Scan du tag NFC) -> Mise à jour de l'état du colis dans la BDD;


**_[...Livraison en cours...]_**  
Application : toute les 1min, mise à jour de la position du colis;
  
**_[...Fin de livraison..]_**  
- Le livreur valide la livraison,
- Détection du tag NFC par la boîte au lettre connectée (facultatif).



