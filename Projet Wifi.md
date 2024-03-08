## Description du projet
Votre société de services doit mettre en place un couverture Wifi pour le bâtiment des Habitants. 
## Votre mission
- Analyser la situation et proposer une infrastructure wifi 
- Suite à des calculs et estimations en fonction des plans, proposer un emplacement pour les bornes 
- Mettre en place l’infrastructure contrôleur qui réponde aux contraintes techniques ci-dessous. 
- Monter deux antennes tests afin de démontrer mécaniquement et esthétiquement la faisabilité. 
- Documenter l’infrastructure afin de permettre sa maintenance.

## Détails du projet

- Une infrastructure réseau est déjà en place. Le câblage est de type BKS multimédia. Une prise BKS par salon, la prise est située sur le mur du salon le plus grand qui est perpendiculaire aux fenêtres. Attention BKS multimedia n’est pas du RJ45 https://www.elektromaterial.ch/fr/shop/prise-mmcpro-4p-bks-newline-cat82/p/va1201894 (chaque paire du câble peut être utilisée de manière individuelle). 

- Un équipement de type console de jeux devra pouvoir être mis en série avec l’antenne afin d’économiser une prise. Le nombre de prise ne peut être changé et les prise du salon ont déjà une paire qui est utilisé par les télévisions.

- Le contrôleur ne sera pas hébergé en local, mais sur le Cloud (simulé par l’infra CPNV), La machine sera sous forme de VPS.

- Chaque connexion au réseau Wifi devra être loggée et authentifiée, prévoir (proposer une solution) une rétention des logs durant 6 mois

- L’accès au Wifi doit être coupé entre minuit et six heures du matin. 

- La fréquence à laquelle l’utilisateur doit être authentifié, ne doit pas dépasser deux fois par semaine.

- Le système doit être autonome, si la liaison Antenne – Contrôleur tombe. 

- Le bâtiment est de type industriel et certain mûr sont relativement épais, voir plan

## Schéma 
![](assets/Pasted%20image%2020240301141725.png)

### Matériel et logiciels à disposition
- Des antennes de type Ubiquiti -
- Injecteur POE 
- Vmware

## Documentation
### Contenu de la documentation sous forme d'offre 
- Introduction
- Schémas logique, physique (un seul étage suffit)
- prix, licences, matériel, calcul des heures (projet clé en main)

## Evaluation POC - 30%

| Partie                             | Critères                                                    | %   |
| ---------------------------------- | ----------------------------------------------------------- | --- |
| Respect des contraintes techniques | Tout les points du CdC sont respectés                       | 50  |
| Documentation                      | Respect du contenu de la documentation                      | 20  |
| Tâches terminées                   | Toutes les tâches identifiées dans le sprint sont terminées | 30  |
| Total                              |                                                             | 100 |

## Users Stories

### U1 - Accès Wifi, 13 (poids)
```
En tant qu’utilisateur Je veux pouvoir connecter en Wifi mes équipements dans tout le bâtiment, salle de billard comprise, sur un seul SSID en donnant une seul fois mes identifiants de connexion (login-pass ou password uniquement). Les résidents arrivent et partent à des moments différents de l’année Dans le but d’accéder à Internet et aux ressources du NAS
```
### U2 - Equipement filaire, 2
```
En tant que résidant Je veux pouvoir brancher ma console en filaire dans le salon Dans le but de pouvoir jouer ;-) avec un ping régulier
```

### U3 - Installation, 3
```
En tant que propriétaire du bâtiment Je veux ne pas avoir à rajouter des prises informatiques et des prises électriques dans les salons pour brancher les antennes à un emplacement optimum Dans un but esthétique, financier et de manière à couvrir au mieux les zones nécessaires
```

### U4 - Supervision, 5
```
En tant qu’éducateur, Je veux pouvoir accéder en lecture en tout temps et tout lieu à la console de management des antennes Dans le but de vérifier le bon fonctionnement de l’infrastructure
```

### U5 - Accès, 5
```
En tant qu’éducateur, Je veux que l’accès au Wifi ne soit pas possible entre minuit et 6 du matin, hormis les éducateurs Dans le but de favoriser le sommeil des résidants
```

### U6 - Log, 5
```
En tant qu’administrateur, Je veux pouvoir en cas d’abus de la connexion obtenir des logs qui a fait quoi quand. Tableau de bord utilisation de la bande passante par utilisateurs. Dans un but légal en cas de litige et dans le cas de troubleshooting
```

### U7 - Contrôle de bande passante, 3
```
En tant qu’administrateur, Je veux pouvoir garantir que les accès au wifi soient faits avec les mêmes restrictions de bande passante que le filaire (Limitation en download et uplaod) Dans un but de garantir un accès à internet optimum
```

## Annexes

- Fiche de description du cours WIFI-VPN (CPNV-ES-SYST-WIFI.docx)
- https://community.ui.com/questions/UniFi-Installation-Scripts-orUniFi-Easy-Update-Script-or-UniFi-Lets-Encrypt-or-UniFi-EasyEncrypt-/ccbc7530-dd61-40a7-82ec-22b17f027776 
- Plan du bâtiment

### Pistes pour le projet
- L’installation du controler Unifi ne doit pas prendre plus de 15 min (https://community.ui.com/questions/UniFi-Installation-Scripts-or-UniFiEasy-Update-Script-or-UniFi-Lets-Encrypt-or-UniFi-Easy-Encrypt-/ccbc7530-dd61-40a7-82ec-22b17f027776) 
- Penser à reseter les antennes afin qu’une ancienne configuration ne vienne pas interférer avec la vôtre 
- Vous pouvez vous créer un compte Unifi sur le site afin de configurer le premier contrôleur https://help.ui.com/hc/en-us/articles/204909374-UniFiAccounts-and-Passwords-for-Controller-Cloud-Key-and-Other-Devices