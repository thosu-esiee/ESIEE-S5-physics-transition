# IOT

Groupe : Théo Constant; Etienne Kita;

## Partie 1 : Simulateur de traffic en ligne

### 1

Les couleurs des véhicules correspondent à leur vitesse. De rouge, le plus lent, à violet, le plus rapide (le code couleur suit le spectre visible).

Sur les routes, il y a des endroits où l'on peut mesurer les métriques de débit, vitesse et densité.

- Débit : Nombre de véhicule par here
- Vitesse : Vitesse moyenne de voitures en km/h
- Densité : Nombre de véhicule au kilomètre

### 2

Notre critère de congestion est la suivante, on considère qu'en dessous de 30km/h juste avant l'arrivée de la bretelle, il y a une congestion.

Avec 300 secondes de simulation, on trouve qu'en moyenne, les bouchons selon notre critère apparraissent vers 100 secondes, au niveau de la bretelle, et se propage en arrière, dans le sens inverse de la circulation.

### 3

|  | Entrée | Sortie |
|:-|:-|:-| 
| Vitesse (km/h) | 70-80 | 70-80 |
| Débit (veh/km) | 50-60 | 45-50 |

Ce n'est pas une solution d'enlever la bretelle, car elle n'existe plus. Les personnes ne peuvent plus aller sur l'autoroute.

Oui, une file peut être déplacée hors de la zone observé, par exemple, si on permet aux voitures de sortir avec une grande vitesse, il se peut que le bouchon arrive chez le voisin et qu'on reporte le problème sur quelqu'un d'autre.

### 4

critère : > 30km/h
temps d'observation
100 veh/h => pas de bouchon 
200 veh/h => pas de bouchon
300 veh/h => pas de bouchon
400 veh/h => pas de bouchon
500 veh/h => pas de bouchon
600 veh/h => pas de bouchon
700 veh/h => BOUCHONS (à partir de 200 secondes)
650 veh/h => pas de bouchon
680 veh/h => BOUCHONS (des fois)

On remarque qu'entre 650 et 700, il peut avoir des bouchons avec de la malchance, au dessus de 700, il y aura toujours des bouchons.

### 5

Modifier la vitesse maximale ne permet pas efficacement de débloquer un bouchon.

En augmentant l'accélération, il devient difficile de créer un bouchon, et s'il y a déjà un bouchon, avec 2m/s^2, on remarque que le traffic est fluide même s'il reste en dessous de 30km/h. Avec une meilleur accélération, il y a toujours des bouchons, mais il n'y a presque plus de file d'attente sur la bretelle.

Avec le time gap, quand on le met trop bas, les véhicules à l'entrée se rentre dedans et se stack entre eux. Ce n'est pas très réaliste, dans la vraie vie, ce serait plus un accident.

### 6

En ajoutant, une 4e voie, il est beaucoup plus difficile d'avoir des bouchons. On peut essayer d'augmenter le nombre de véhicules par heure pour voir quand est-ce qu'un bouchon se créer avec 4 voies. On remarque qu'à partir de 800 veh/h, des bouchons se créer (assez difficilement, parfois il faut 11 minutes pour que le bouchon se créer)

### Bilan 

...

## Partie 2: SUMO

SUMO version : 1.28.0 
Scénario BadHerfeld
### Exercice 1:

Si on compte 600 steps à 0.5s, on fait une simulation de 300s. Un compteur de tours n'est pas la bonne solution car ça dépend de la durée d'un tour. Il faut 1200 tours à 0.5s/t pour avoir la même simulation que 600 steps à 1s/t

### Exercice 2:

Pour nos tests, on commence à 0 jusqu'à 25000, on obtiens 2200 départs mais que 21 arrivées en utilisant respectivement "getDepartedIDList" et "getArrivedIDList". On suppose que les véhicules qui s'arrêtent ne sont pas forcément considéré comme arrivés, mais en pause. Une arrivée est peut être après un aller-retour.

### Exercice 3:

On a suivi une voiture (all_all_5409), et avec le "show parameter" on a pu voir qu'elle était partie à 15648 et arrivée à 15855 dans "stop info".
On a pu vérifier qu'on ne voit pas le compteur d'arrivées augmenter à 15855:

```
t=15852.0s ; departs=0 ; arrivees=0 ; vehicles=7
t=15853.0s ; departs=0 ; arrivees=0 ; vehicles=7
t=15854.0s ; departs=0 ; arrivees=0 ; vehicles=7
t=15855.0s ; departs=0 ; arrivees=0 ; vehicles=7
t=15856.0s ; departs=0 ; arrivees=0 ; vehicles=7
t=15857.0s ; departs=0 ; arrivees=0 ; vehicles=7
```


### Exercice 4:

Comme getWaitingTime() se reset quand le véhicule redémarre, on enregistre constamment sa valeur dans une variable, et quand le véhicule roule, on ajoute cette valeur au cumul de waiting time, et on reset cette variable.

```python
if tracking_id in vehicules:
  speed = traci.vehicle.getSpeed(tracking_id)
  if speed < 0.1:
    tracking_dt += dt;
    waiting_time = traci.vehicle.getWaitingTime(tracking_id)
  else:
    total_waiting_time += waiting_time
    waiting_time = 0
print(f"\t{tracking_id}: v={speed:.2f}m/s={speed*3.6:.2f}km/h ; dt={tracking_dt} ; total_waiting_time={total_waiting_time}")
```

Le résultat dans tracking_dt et total_waiting_time est le même après que le véhicule redémarre, sauf quand le véhicule s'arrête pour de bon à sa place de parking où le tracking_dt continue d'augmenter (car il est pas en train d'attendre).
