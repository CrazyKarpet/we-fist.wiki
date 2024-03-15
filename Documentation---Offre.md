> Documentation faite en collaboration entre les groupes : Yan-David R.-Bassi et David G. et Dylan  
### Introduction

Nous avons été mandatés pour mettre en place une couverture Wifi efficace pour le bâtiment des Habitants. Cette initiative vise à offrir une connectivité sans fil fiable et performante à tous les occupants, améliorant ainsi leur expérience utilisateur et leur productivité.

Dans le cadre de ce projet, votre mission consistera à analyser la situation actuelle, proposer une infrastructure Wifi adaptée, déterminer les emplacements optimaux pour les bornes, mettre en place l'infrastructure contrôleur, monter deux antennes tests et documenter l'ensemble de l'infrastructure pour faciliter sa maintenance ultérieure.

### Schéma logique

![image](https://github.com/CrazyKarpet/we-fist/assets/70370923/51757b56-972c-4188-9761-d90e5c3615e0)

### Schéma physique

![](assets/Plan.png)
#### Détails
Puissance de sortie de l'AP :
[Source Web Ubiquiti](https://store.ui.com/us/en/collections/unifi-wifi-flagship-high-capacity/products/uap-ac-pro)

![](assets/Pasted%20image%2020240308143446.png)

Power : 22 dBm
> Pour des causes légal, on les à descendu à 20dBm

Nos données :
- Heavy Wall : 22.792
- DryWall : 5,388
- Air : Max ~10m > -60,4 

#### Calcul
Ce calcul est représenté par la flèche rouge sur le schéma
```
Sortie AP : 20dBm
Pertes air :  ~ 60
Mur 1 : 23
Mur 2 : 5
Mur 3 : 5
Marge : 3
Pertes totales : 60 + 23 + 5 + 5 + 3 = 96 dBm
Final : 20 - 96 = -76 
```

#### Sensibilité
```
Data Rate : 18 Mbps = -77 dbm
Data Rate : 24 Mbps = -74 dbm

=> Data Rate 24 pour notre installation
```

#### Câblage
4x10m, 40m de câbles pour connecter a l'AP puis ensuite connecter a la console de jeu

![image](https://github.com/CrazyKarpet/we-fist/assets/70370923/6d92c73c-c82b-46ef-84c9-571122ee2efe)

### Prix

#### AP et Câbles
![](assets/Pasted%20image%2020240308153025.png)
![](assets/image.png)

Total : 396,3 CHF, a la date du 08.03.2024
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

## Users Stories

### U1 - Accès Wifi, 13 (poids)
En tant qu’utilisateur Je veux pouvoir connecter en Wifi mes équipements dans tout le bâtiment, salle de billard comprise, sur un seul SSID en donnant une seul fois mes identifiants de connexion (login-pass ou password uniquement). Les résidents arrivent et partent à des moments différents de l’année Dans le but d’accéder à Internet et aux ressources du NAS.

### U2 - Equipement filaire, 2
En tant que résidant Je veux pouvoir brancher ma console en filaire dans le salon Dans le but de pouvoir jouer ;-) avec un ping régulier

> Câble a tirer depuis l'AP dans les salons, pas besoin d'ajouter de prise

### U3 - Installation, 3
En tant que propriétaire du bâtiment Je veux ne pas avoir à rajouter des prises informatiques et des prises électriques dans les salons pour brancher les antennes à un emplacement optimum Dans un but esthétique, financier et de manière à couvrir au mieux les zones nécessaires

> Ubiquiti placés de manière stratégique dans le couloir afin de couvrir le plus de zone possible

![](assets/Pasted%20image%2020240315144508.png)

### U4 - Supervision, 5
En tant qu’éducateur, Je veux pouvoir accéder en lecture en tout temps et tout lieu à la console de management des antennes Dans le but de vérifier le bon fonctionnement de l’infrastructure

### U5 - Accès, 5
En tant qu’éducateur, Je veux que l’accès au Wifi ne soit pas possible entre minuit et 6 du matin, hormis les éducateurs Dans le but de favoriser le sommeil des résidants

### U6 - Log, 5

En tant qu’administrateur, Je veux pouvoir en cas d’abus de la connexion obtenir des logs qui a fait quoi quand. Tableau de bord utilisation de la bande passante par utilisateurs. Dans un but légal en cas de litige et dans le cas de troubleshooting

> Mettre un place un serveur proxy afin de garder une trace des accès de tout le monde

![image](https://github.com/CrazyKarpet/we-fist/assets/70370923/034dabd2-e9a0-42b1-9192-b54231e194dd)


### U7 - Contrôle de bande passante, 3
En tant qu’administrateur, Je veux pouvoir garantir que les accès au wifi soient faits avec les mêmes restrictions de bande passante que le filaire (Limitation en download et uplaod) Dans un but de garantir un accès à internet optimum.

> Limité à 10 Mb/s

