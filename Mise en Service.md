### Calcul des murs

![](assets/Plan.png)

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


