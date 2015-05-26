## Introduction

Cette page decrit :
  * le modele de calcul des signaux d'allumage et d'injection en fonction des entrees
  * le programme permettant d'appliquer ce modele
 Les entrees de ce modele sont : 
  * les tables d'avance et de remplissage
  * temperature moteur et air
  * position de l'accelerateur
  * pression d'admission
  * tension de la batterie
  * regime moteur

Ce meme modele tourne dans le microcontroleur, ce programme permet de la debugger et de l'affiner "confortablement" (avec des sorties graphiques, des conditions stables, pas de contraintes de vitesse/taille de code...).

## Modele
### Injection
En ce qui concerne l'injection, il y a 2 valeurs à determiner à chaque rotation du moteur :
  * la durée d'injection
  * la phase de l'injection (ou temps de démarrage de l'injection par rapport au PMH)

En effet, on réalise ici une injection phasée ou synchrone qui consiste à envoyer le carburant sur une période précise (au moment où le moteur aspire de l'air).  

Pour déterminer le temps d'injection *tInj*, il faut avoir :
  * la quantité de carburant nécessaire : *Qfuel* (en gramme)
  * le débit de l'injecteur : *InjRate* (typiquement en cc/min dans les caracteristiques d'injecteur, sera convertit en g/ms en interne)
  * le temps mort d'ouverture de l'injecteur : *InjDeadStart* (en us)
 
Le débit de l'injecteur est considéré constant (dépends de l'injecteur lui-même et de la pression d'essence), le temps d'ouverture dépends de la tension de la batterie.
La quantité de carburant à injecter dépends de la formule suivante :
*QFuel* = *QAir* / *AFR*

  * *AFR* est le rapport Air/essence (en masse, pas en volume !). Le rapport idéal est de 14.7 pour l'essence pure.
   * une valeur plus élevée appauvrit le mélange, on consomme moins (mais la puissance baisse, on risque la surchauffe)
   * une valeur plus faible enrichit le mélange, on consomme plus. La puissance augmente (jusqu'à être vraiment trop riche)
   * Pour solextronic, on va viser une valeur constante de 12.0 qui donne la meilleure puissance d'après [http://www.megamanual.com/begintuning.htm#chemistry]. Au diable la conso ! 
   * Cette valeur est tout de même réglable.
  * *QAir* est la quantitée d'air admise à chaque tour de moteur.
  
*QAir* dépends de plusieurs paramètres et se calcule à travers [la loi des gaz parfaits](http://fr.wikipedia.org/wiki/Gaz_parfait) :
*PV = nRT*

*n = PV / RT *
avec 
  * n la quantitée d'air en mole
  * P la pression de l'air : sera déduit du capteur de pression MAP (kPa)
  * V le volume absorbé à chaque tour, donc la cylindrée (m3)
  * R la constante des gaz parfaits (8,3144621 J.mol-1.K-1)
  * T la temperature d'admission, mesurée avec le capteur IAT (en °kelvin)

Tout parait simple ! Sauf qu'il y a quelques "détails":
  * 

*QAir* se déduit de *n* à travers la masse molaire de l'air 
*MMair* la masse molaire de l'air 


Pour une explication tres detaillee (mais en anglais et avec des unites americaines) : [http://www.megamanual.com/v22manual/mfuel.htm#law](Megasquirt How controllers work).

## Logiciel
### Fonctionnalites

  * calcul de la taille d'injecteur optimal
  * calcul des timings d'avance à l'allumage pour comparaison avec la simulation
  * calcul des timings d'injection pour comparaison avec la simulation

### Compilation
Ce logiciel fonctionne sous Linux avec les bibliotheques suivantes :
  * [http://ndevilla.free.fr/iniparser/index.html](iniparser.md) et [http://ndevilla.free.fr/gnuplot/index.html](gnuplot_i.md) de Nicolas Devillard
  * [http://www.gnuplot.info/](GNUplot.md) installé

La compilation se fait avec la commande suivante :
```
cd model/
make
```

### Utilisation
#### Fichier de configuration
Le fichier model.ini contient l'ensemble des parametres nécessaires au calcul

#### Tables
Les tables sont typiquement stockées dans les fichiers ignition.csv et injection.csv.
Il doit y avoir exactement 11 lignes (1 par RPM + 1 d'en-tete) et 11 colonnes (1 par charge + 1 d'en-tete).
Le fichier ignition.csv doit comporter le keyword "Ignition" sur la 1ere ligne, 1ere colonne. Pareil pour le fichier injection.csv avec le keyword "Injection".

#### Lancement

```

solextronic/solextronic/model} ./model.exe -h
usage : ./model.exe [options]
Les options valides sont :
-h             affiche ce message
-g             affichage des graphes (avec gnuplot)
-v             affichage des traces de debug
-f             calcul du debit de l'injecteur (calcul des tables de timings par default)
-i <inifile>   utilisation du fichier <inifile> a la place de model.ini
```
