# Objectifs
![](assets/Pasted%20image%2020240326105704.png)
![image](https://github.com/CrazyKarpet/we-fist/assets/48351164/4d002e12-6793-4bb5-8f11-016f753d355f)

```
Thèmes
## Wifi PSK
## DistributionCertAuto
## Autentification 802.1x
## CalculInfra
## PortailCaptif
## Type de VPN 
## Topologie WIFI
## SSID ? BSSID? etc
## Chiffrement WPA WPA-2 WEP
## CSMA/CA
## Fréquence 2,4Ghz, 5Ghz 60Ghz
## Cannaux
## Largeur de bande
## Débit 
## Nb d'antenne Tx/Rx 3x3 2x2 
## Flux spatiaux Spatial Stream
## Puissance
## Interférence
```

---
### Utilisation Wifi
- Permanente (Bureau, Atelier, Liaison entre Sites, etc.)
- Temporaire (Maison, Salle de conférence, Aéroport)

- Avantages
	- Souplesse, déplacements, etc.
- Inconvénients
	- Moins de sécurité, débit variable selon emplacement

---
### Topologie

- Adoc (sans AP)
- Point à multipoint (AP ou Bridge)
- Point à point (Bridgé ou routé)
- Mesh

> Détails a ajouter ?

---
### Paramètres d'un Wifi:

- SSID (peut ne pas être unique)
	- Exemple: 2 bornes wifi peuvent avoir le même SSID
- BSSID (unique)
	- Exemple: 2 borne wifi peuvent avoir le même SSID mais pas le même BSSID
- ESSID (SSID etendue, même ESSID sur toutes les bornes)
	- Il faut avoir un contrôleur pour ne pas perdre de packets  
- Cryptage
	- WEP à bannir (méthode de challenge avec un vecteur d’initialisation qui reste constant tout du long de la session)
- WPA méthode de challenge avec le vecteur hashé
- WPA2-Personal WPA-PSK (pre-shared key)
- WPA2-TKIP ou AES
- WPA2-Enterprise (802.1X)
- WPA3 et WPA3 entreprise (isolation automatique)

#### SSID et BSSID
SSID = Service Set Identifier 
BSSID = Basic Service Set Identifier 
##### SSID 
Le SSID est un identifiant de couche 3 qui est utilisé pour identifier un réseau sans fil. 
- Il est généralement constitué d'une chaîne de caractères alphanumériques qui est configurée par l'administrateur du réseau. 
Le SSID permet aux dispositifs sans fil de se connecter à un réseau spécifique. Lorsqu'un dispositif sans fil se connecte à un réseau, il utilise le SSID pour identifier le réseau. 
Un seul AP peut avoir différents SSID, ce n'est pas un identifiant unique.

##### BSSID
Le BSSID, en revanche, est un identifiant de couche 2 qui est utilisé pour identifier de manière unique un point d'accès sans fil (AP) au sein d'un réseau sans fil.
Le BSSID est déterminé par l'adresse MAC de l'AP. Chaque AP a un BSSID unique qui est utilisé pour permettre aux dispositifs sans fil de se connecter et de communiquer avec l'AP.

##### Différences
La principale différence entre le SSID et le BSSID est leur fonction dans les réseaux sans fil. 
Le SSID est utilisé pour identifier un réseau sans fil, le SSID est un identifiant de couche 3
Le BSSID est utilisé pour identifier de manière unique un AP dans un réseau sans fil. Le BSSID est un identifiant de couche 2.

Le SSID est utilisé par les dispositifs sans fil pour se connecter à un réseau, tandis que le BSSID est utilisé pour permettre aux dispositifs sans fil de communiquer avec l'AP.

Une autre différence importante entre le SSID et le BSSID est leur portée. Le SSID est diffusé à tous les dispositifs sans fil à portée du réseau, tandis que le BSSID est uniquement visible par les dispositifs sans fil qui sont à portée de l'AP. Cela signifie que le SSID peut être utilisé pour identifier un réseau sans fil à distance, tandis que le BSSID ne peut être utilisé que pour identifier un AP à proximité.

Enfin, le SSID et le BSSID ont des implications différentes en termes de sécurité. Bien que le SSID puisse être caché pour empêcher les dispositifs non autorisés de détecter le réseau, il est facilement visible par les dispositifs qui ont déjà été autorisés à se connecter au réseau. Le BSSID, en revanche, est plus difficile à intercepter et peut être utilisé pour renforcer la sécurité du réseau.
###### Exemple 
![](assets/Pasted%20image%2020240326131641.png)

#### ESSID
Un ESSID (Extended Service Set IDentifier) est un ensemble de points d'accès (ou de points d'accès virtuels) partageant le même SSID.
Un réseau sans fil typique comprend plus d'un point d'accès afin de couvrir des zones géographiques plus étendues que celles pouvant être desservies par un seul point d'accès. 

Lorsque les clients se déplacent dans le réseau sans fil, la puissance de leur connexion sans fil diminue à mesure qu'ils s'éloignent d'un point d'accès (AP1) et augmente à mesure qu'ils se rapprochent d'un autre point d'accès (AP2). 

Si AP1 et AP2 se trouvent sur le même ESSID et que les (V)AP partagent le même SSID et les mêmes configurations de sécurité, le client peut passer de l'un à l'autre. Ce processus d'itinérance est contrôlé par le matériel et le pilote du client sans fil, de sorte que le comportement d'itinérance peut varier d'un client à l'autre, mais il dépend généralement de la puissance du signal de chaque AP au sein d'un ESSID.

### 802.1X

- Utilisable en Wifi (WPA2-Enterprise) Authentification de l’utilisateur et/ou de la machine

![](assets/image-20240124120124423.png)

### Paramètres WIFI

Manuel ou par GPO
- SSID
- Chiffrement

Automatique
- Bande de fréquance
- Largeur de bande
- Puissance
- Etc.

#### CSMA/CA - Mode de fonctionnement du hub 
![image-20240209134708465](./assets/image-20240209134708465.png)
> Vieux Hub

Wifi est comme un hub, 1 personne discute a la fois, l'une après l'autre
Exemple : 
- Wifi 10 Mb/s
	- 1 user - 10Mb/s
	- 2 user - 5Mb/s/user
	- 3 user - 3 Mb/s/user

### Paramètres physiques d'un WIFI
> Niveau 1 Modèle OSI

- Fréquence, porteuse ou band (2.4GHz, 5GHz, 60GHz)
- Canal (subdivision de la bande)
- Largueur de bande (20, 22, 40, 80, 160, 5000MHz), comparaison par le diamètre du tuyau
- Débit (54Mbits/s, 160Mbits/s), débit du tuyau qui va dépendre de la compression
- Nb d’antenne Tx/Rx 3x3, 2x2 (Mimo) • Flux spatiaux (Spatial Stream ou SS)
- Puissance 100mW 20dBm, 1W 30dBm
- Interférences, perturbations

Plus on monte en fréquence, moins on peut aller loin
=> 2.4GHz va plus loin que 5GHz

MIMO = Multiple Input Multiple Output

![image-20240209135043951](./assets/image-20240209135043951.png)

#### EXO : Calcul de bandes et fréquences
![](assets/WFI.png)
Si on a des canaux qui ce chevauchent on a des interférences = perte de vitesse

#### Grandeurs
- Gain sortie de l’AP (référence 1mW)
  - dBm = 10 log (puissance sortie en W/1mW)

- Perte dans les câbles
  - dB/m négatif, donnée du constructeur

- Amplification d’une antenne
  - dBi en référence à une antenne isotropique
  - isotropique = antenne théorique

- Affaiblissement dans un milieu (généralement l’air)
  - dB négatif, formule de Friis

- Sensibilité
  - dB généralement négatif (niveau du signal reçu)

100 / 1 = 100
20 dbm = 100mW

#### Antennes

![image-20240209140220096](./assets/image-20240209140220096.png)

#### Atténuation dans les différents types murs

![image-20240209141418768](./assets/image-20240209141418768.png)

Site pour effectuer les différents calculs, atténuation dans l'air sur le site web (Formule de Friss)
http://www.swisswireless.org/wlan_calc_fr.html

#### Sensibilité au niveau du signal reçu
![image-20240209141451453](./assets/image-20240209141451453.png)

##### Performance d'une antenne Unifi
![image-20240209141522989](./assets/image-20240209141522989.png)

![image-20240209141547897](./assets/image-20240209141547897.png)

#### EXO : Premiers Calculs
![](assets/Pasted%20image%2020240209145204.png)

#### Bilan Questions

##### Quel niveau en dBm trouve-t-on à la sortie de l'AP :
200mW = 0.200 W
**=> 23.01 dBm**
(dBm= 10*log10(P/ 0.001)) : http://www.swisswireless.org/wlan_calc_fr.html

##### Quelle perte en dB avons-nous dans les câbles et parafoudres uniquement d'un côté de l'installation.
Câble de 1m + Parafoudre

Câble RG58 = 1m = -1dB
Parafoudre = -1dB
Câble a la terre(pas sur mby 2ème câble RG58 same) = -1dB

**Total pertes : -3dB**
=>23.01-3 = 20.01

##### Quelles gain l'antenne directionnel du schéma apporte-elle par rapport à une antenne isotropique.
Angle de 20 degrés
+12 dB

=> 20.01+12 = 32.01 dB
A la sortie de l'antenne


2km entre les 2 antennes, pertes avec la distance

![](assets/Pasted%20image%2020240221121337.png)

Sortie : 32,01
Perte 2km : -113,221
Amplification : +12dB
Pertes câble : -3
=> -72dB

Marge : -3db
=> -75dB

![image-20240209141451453](./assets/image-20240209141451453.png)

Data Rate = 18

Réglementation = Pas légal plus que 1W (30dB)

Sortie : 32,01
Max 30 donc non

Solution : Ajouter + de câble et retirer -3dB a la sortie / arrivée
Mais mauvaise solution car on ajoute des pertes volontairement, pas recommandé 

Solution idéale : Diminuer la puissance de sortie de l'AP

#### EXO : Murs

![](assets/Pasted%20image%2020240223140646.png)

![](assets/Pasted%20image%2020240223142214.png)

![](assets/Pasted%20image%2020240223143227.png)

```
- 2,4 GHz

Rate : 450Mbps
Power : 22 dBm
-> Pour causes légal ; Descendu à 20db

MAX
100mW Interne
1W Externe

PC Receiver Sensitivity

Heavy Wall : 22.792
DryWall : 5,388
Air : -58,462

20-22,792-5,388-58,462= -66,642

54+ Mbs a l'arrivée

**Correction**

Sortie AP : 20dBm
Pertes air : -55dBm
Mur 1 : -23
Mur 2 : -5
Total : -66
Marge : -3
Final : -69dbm
```

Specs du PC HP
![](assets/Pasted%20image%2020240223154207.png)

```
Donc : -69dBm => 150 Mbits/sec

C'est OK comme connexion

- 5 GHz

Sortie AP : 20dBm
Pertes air : -65dBm
Mur 1 : -44
Mur 2 : -10
Total : -95
Marge : -3
Final : -98dbm

ça passe pas, min -90dBm

Règle génerale 
-> 2,4 GHz : Passe max 3 murs ~
-> 5 GHz : Passe max 1 mur ~
```
## Infrastructure
### Contrôleur Wifi
Modes : 
- Rogue
- Roaming
- Multi SSID
- Beam forming

- Standalone ?
- Ad hoc ?

Permet de manager différentes antennes Wifi

![image-20240209145208823](./assets/image-20240209145208823.png)

![image-20240301135926068](./assets/image-20240301135926068.png)

##### Avantages / Inconvénients ?

Souvent modifications, new SSIDs ? Vlan a refaire sur tout les ports
Si trop de trafic au même endroit, goulot d'étranglement

CAPWAP ? C'est quoi ?

Examen : Pourquoi l'un et pas l'autre selon situation
Actuellement les contrôleurs ont les 2, mais comprendre a quel moment c'est idéal

##### Avantages

| VLAN                                                                                                                                                                                                                                                          | VPN(CPAWAP)                                                                                                                                                                                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sécurité renforcée** : En utilisant des VLAN, vous pouvez segmenter votre réseau en fonction des besoins et des autorisations, ce qui permet de limiter l'accès aux ressources sensibles et de réduire les risques de violations de sécurité.               | **Gestion centralisée** : Avec CAPWAP, vous pouvez centraliser la gestion de tous vos points d'accès Wi-Fi à partir d'un seul emplacement, ce qui facilite la configuration, le dépannage et la surveillance du réseau.                 |
| **Optimisation des performances** : En segmentant le trafic en fonction des besoins, les VLAN permettent d'optimiser les performances du réseau en réduisant le trafic superflu et en améliorant la qualité de service (QoS) pour les applications critiques. | **Mobilité accrue** : Les utilisateurs peuvent se déplacer tout en restant connectés au réseau Wi-Fi, car le contrôleur VPN (CAPWAP) permet une itinérance transparente entre les différents points d'accès sans perte de connectivité. |
| N/A                                                                                                                                                                                                                                                           | **Réduction de la complexité réseau** : En centralisant la gestion du réseau Wi-Fi, les organisations peuvent réduire la complexité de leur infrastructure réseau, ce qui facilite la maintenance et la gestion à long terme.           |
##### Inconvénient

| VLAN                                                                                                                                                                                                                                                               | VPN(CAPWAP)                                                                                                                                                                                                                                |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Complexité de configuration** : La configuration et la gestion des VLAN peuvent être complexes, surtout pour les utilisateurs inexpérimentés. Une planification minutieuse et une expertise technique sont nécessaires pour garantir une mise en œuvre correcte. | **Latence potentielle** : L'utilisation d'un VPN peut introduire une certaine latence dans le réseau en raison du chiffrement et du décryptage des données, ce qui peut affecter les performances des applications sensibles à la latence. |

### Portail Captif Wifi

**Définition** : Un portail captif est un élément matériel ou software qui vient s’intégrer dans votre réseau et qui, pour chaque nouvelle connexion va rediriger les utilisateurs vers une page d’accueil ou ils devront entrer un nom d’utilisateur et un mot de passe.

### Différence entre Portail Captif et SSO ?
> Réponse chatgpt

Un portail captif et un SSO (Single Sign-On) sont deux concepts différents mais souvent utilisés dans des contextes similaires pour simplifier l'accès aux ressources numériques. Voici les différences principales :

1. **Portail Captif :**
    
    - Un portail captif est un système utilisé dans les réseaux sans fil où, lorsqu'un utilisateur se connecte à un réseau Wi-Fi ou filaire, il est redirigé vers une page d'authentification où il doit saisir ses informations d'identification (nom d'utilisateur, mot de passe, etc.) ou accepter des conditions d'utilisation avant d'accéder à Internet.
    - Il est souvent utilisé dans les environnements publics comme les cafés, les hôtels, les aéroports, etc., pour contrôler l'accès à Internet et pour des raisons de sécurité et de gestion du réseau.
2. **SSO (Single Sign-On) :**
    
    - Le SSO est une méthode d'authentification qui permet à un utilisateur de se connecter une seule fois avec ses identifiants (nom d'utilisateur et mot de passe) et d'accéder à plusieurs systèmes ou applications sans avoir à se reconnecter à chaque fois.
    - Il est utilisé dans les entreprises et les organisations pour simplifier l'accès aux divers systèmes et applications auxquels les utilisateurs ont besoin d'accéder dans le cadre de leurs activités quotidiennes.
    - Le SSO peut être mis en œuvre à l'aide de protocoles tels que SAML (Security Assertion Markup Language), OAuth, OpenID Connect, etc.

En résumé, un portail captif est généralement utilisé pour contrôler l'accès à un réseau, tandis que le SSO est utilisé pour simplifier l'authentification des utilisateurs à travers différents systèmes et applications.


### VPN

Différents VPN
- Remote Access
	- Un utilisateur se connecte depuis l’extérieur sur des ressources de l’infrastructure (PPTP) 
- Tunnel entre routeurs entre LAN
	- Deux LAN avec des IP privées sont interconnecté et peuvent partager des ressources au travers un LAN sécurisé (IPSec)
- Transport
	 - Création d’un tunnel pour sécuriser l’usage d’une application ou d’un protocole (https)
- Proxy VPN
	- Connexion de machine à machine à travers le réseau même derrière le NAT (Direct Access, TeamViewer, AnyDesk)

### Niveau d'encapsulation

- Layer 2
	- Transmission des domaines de broadcast, même adresse IP de part et d’autre du LAN
- Layer 3
	- Routage entre les LAN mais transmission sécurisée et pas d’utilisation d’adresses IP publiques.
- Layer 4 ou plus
	- Accès à une application ou un service depuis un client

![](assets/OSI_Model_v1.svg.png)


### Les protocoles
- Layer 2
	- L2TP (pas de sécurité, rarement utilisé seul)
	- Ethernet over IP (EoIP) Encapsulation de trame Ethernet
	- PPPoE PPPoA

- Layer 3
	- PPTP
	- IPSec (tunnel)
	- IPv6

- Layer 4
	- SSL - TLS
	- IPSec (mode transport)

### Sécurité
> Toujours les mêmes problématiques que dans d'autres points de la sécurité
  - Authentification
  - Encryptions

Pour assurer les deux, plusieurs protocoles sont combinés
L2TP/IPSec
GRE/PPTP (Attention niveau de cryptage assez faible)

Fonctionnement VPN![image-20240306111625522](./assets/image-20240306111625522.png)

### IPSec et NAT
Problème de passage de l’IPSec et du NAT
Utiliser les équipements IPSec pass-through

### Direct Access IPv4 ou IPv6

Utilisation de VPN de manière totalement transparente pour l’utilisateur
Pas de configuration particulière dans les firewalls et/ou proxy
![image-20240306112458388](./assets/image-20240306112458388.png)

### Inspection profonde
```
Problème : https n'est pas visible quand il passe dans un proxy 

Solution : Inspection profonde 

Avoir une Root-CA locale qui genère un certificat pour le site web que on essaye d'accéder pour que quand il passe dans le router/proxy il soit dechiffré
Il y a donc un échange de clés qui ce fait des 2 côtés du proxy

Ce certificat local est generé a chaque fois que l'utilisateur accéde a un nouveau site web/change d'url
```

![](assets/20240320_122503.jpg)
