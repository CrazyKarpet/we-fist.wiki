> Documentation faite en collaboration entre les groupes : Yan-David R.-Bassi et David G. et Dylan  
### Introduction

Nous avons été mandatés pour mettre en place une couverture Wifi efficace pour le bâtiment des Habitants. Cette initiative vise à offrir une connectivité sans fil fiable et performante à tous les occupants, améliorant ainsi leur expérience utilisateur et leur productivité.

Dans le cadre de ce projet, votre mission consistera à analyser la situation actuelle, proposer une infrastructure Wifi adaptée, déterminer les emplacements optimaux pour les bornes, mettre en place l'infrastructure contrôleur, monter deux antennes tests et documenter l'ensemble de l'infrastructure pour faciliter sa maintenance ultérieure.

### Schéma logique 

### Schéma physique

![](assets/Plan.png)

#### Détails
Puissance de sortie de l'AP :
[Source Web Ubiquiti](https://store.ui.com/us/en/collections/unifi-wifi-flagship-high-capacity/products/uap-ac-pro)

![](assets/Pasted%20image%2020240308143446.png)

```
Power : 22 dBm
-> Pour causes légal ; Descendu à 20db

Heavy Wall : 22.792
DryWall : 5,388
Air : Max ~10m > -60,4 
```

#### Calcul
```
Sortie AP : 20dBm
Pertes air :  ~ -60
Mur 1 : -23
Mur 2 : -5
Mur 3 : -5
Total : -73
Marge : -3
Final : -76 dbm
```

#### Sensibilité
```
Data Rate : 18 Mbps = -77 dbm
Data Rate : 24 Mbps = -74 dbm

=> Data Rate 24 pour notre installation
```

#### Câblage
```
4x10m, 40m de câbles pour connecter a l'AP puis ensuite connecter a la console de jeu
```

### Prix

#### AP et Câbles
![](assets/Pasted%20image%2020240308153025.png)
Total : 362.80 CHF, a la date du 08.03.2024
### Licences
- Unifi Ubiquiti n'a pas de licences
### Matériel
- 2 AC Pro Ubiquiti
- 40m câble RJ45
- PC Ubiquiti controller

### Calcul heures
```
1h de travail d'électricien (si besoin)
1h de configuration et tests pour les 2 AP
```