_**Rapport du Projet informatique**_

21 Octobre 2020

_Moutereau Ulysse et Belin Lolane_

	Pour commencer notre projet, nous avons d’abord travaillé ensemble pour partir sur les mêmes bases.
	Il s’agissait d’avoir la même lecture du document à l’aide du module panda. La lecture s’est fait facilement et en utilisant le ; comme séparateur. Un print de l’objet que la lecture nous renvoyait nous a permis de comprendre la nature de cet objet pour ensuite pouvoir le traiter. La première chose à faire a été de séparer les différents attributs des données : c’est-à-dire créer une liste contenant toutes les valeurs d’un même attribut (ID, temp, lum etc.). 
	Une fonction capable de répartir les valeurs de chacune de ces listes dans un tableau en les classant par leurs numéros de capteur (ID), s’est révélée nécessaire. Cette fonction de séparation de capteurs nous renvoie alors un tableau dans lequel les colonnes représentes les différents capteurs et les lignes les relevés de données de ces capteurs comme suit Tableau = [Capteur1 = [premier jeu de valeur du capteur 1 = [noiseA, tempA,..], [noiseB, tempB,…]], Capteur 2 = […],…].

	À partir de là, nous nous sommes séparé le travail lors de sessions communes où l’on pouvait s’entre aider facilement. Chaque session était alors ponctuée par une mise en commun du travail grâce à une sauvegarde github en utilisant github desktop. 

Légende : Lolane en __italique __et Ulysse en **gras**

28 Octobre 2020

_Implémentation de la fonction fonction heure_nouveau() : affichage des courbes de plusieurs capteurs pour une même donnée (temp, co2…) :_
_Prend en entrée une liste de nombre (pour les capteurs à corréler) (Problème : va de 0 à 4 et non de 1 à 6) et un numéro (pour la donnée à corréler : Problème : ne prend pas son nom)_
_Prend jusqu’à 5 capteurs (j’avais oublié le 6 ème)_
_Problème à partir de 4 capteurs (très long : boucle qui tourne à l’infini car j’ai oublié l’incrémentation)_
_Principe de la fonction pour la corrélation : _
_-Créer une liste vide pour les dates ainsi qu’une liste vide de plus pour chaque capteur. _
_-Principe : compare les valeurs en date pour chacun des capteurs et prends la date la plus petite, la date la plus petite s’inscrit dans la liste vierge des dates et la valeur correspondant à la plus petite date en train d’être comparée est ajoutée à la liste du capteur correspondant. Pour les autres capteurs, une fonction d’interpolation linéaire entre la valeur correspondant à la date comparée et la valeur suivante est utilisée pour créer un point intermédiaire se situant à la plus petite date. Le capteur à laquelle la plus petite date correspond passe alors à sa valeur/date suivante._
_Problème d’interpolation : J’avais collé année, mois, jour, heure, minute, seconde en un entier, l’entier date ne suivait donc pas  une évolution linéaire à la vraie évolution, du coup les données incrémentées étaient complètement fausse._
_Implémentation d’une fonction, nommée def_time, capable de transformer une liste de dates sous forme de string en liste de date au format datetime.datetime() compréhensible sous python et plus facile à manipulé. _

**Implémentation d’une fonction Trace capable de tracer une donnée d’un capteur sur toute l’étendue de temps qui est proposé par le fichier csv en convertissant les date au format datetime.datime(). **
**Amélioration de la fonction Trace pour qu’elle puisse se restreindre au tracé d’une donnée d’un capteur entre deux dates arguments. La complexité finale de Trace sera en O(n).**
**Difficulté rencontrée avec les abscisses : l’écriture des dates ne permettait pas une bonne visibilité. **
**Décision prise de convertir les dates en jour depuis le premier jour de mesure du capteur pour une meilleure lisibilité du temps.**

11 novembre 2020

_Pour régler mes problèmes d’interpolation rencontré précédemment, je transforme le format temps en nombre de seconde depuis 1970 (utilisation datetime et calendar)_
_Réglage de petits problèmes de code (correction de 0 en 1 …)_
_Autre problème d’interpolation : Les dernières valeurs implémentées sont complètement fausses car elles ne se retrouvent pas entre deux valeurs mais bien après et donc créer des pics aberrant en fin de courbe. Je demande donc de ne pas faire d’interpolation pour les dernières valeurs des listes mais de répéter les dernières ‘’vraies’’ valeurs à la place._

**Création, après recherches, de fonctions permettant le calcul de l’indice humidex. **
**La fonction Trace ne permettait alors pas de tracer l’indice humidex dans le temps. L’ajout d’une nouvelle colonne contenant à la liste des données du capteurs contenant les indices humidex calculés à chaque date a permis de pallier à ce problème.**

12 novembre 2020

_Peut désormais prendre jusqu’à 6 capteurs (encore des problèmes de code avant l’affichage)_
_Prend en entrée de 0 à 5 pour les capteurs (et toujours pas 1 à 6)_
_Essaie de labéliser les courbes sur l’affichage (sans grand succès)_
_Prend en entrée le nom de la valeur et plus un numéro_

**Implémentation de fonctions permettant de calculer les moyennes, médianes, variance et écart type des jeux de données des capteurs.**
**Création d’une fonction All_stats permettant d’afficher toutes ces valeurs sous forme de texte pour mieux les comparer. Ajout d’un arrondi à deux chiffres après la virgule pour toutes ses valeurs et les rendre plus lisibles.**
**Une relecture des consignes a révélé l’impossibilité d’utiliser les fonctions de python. Il a fallu alors réimplanter les fonctions de moyennes de liste, de médiane et de variance. **

17 novembre 2020

_Réussi à labéliser les courbes ainsi que l’axe des abscisses et des ordonnées_
_Prend en entrée la liste de capteur de 1 à 6 pour les capteurs_
_Règle les problèmes d’incrémentation (ferme enfin les boucles while pour les affichages de plus de 4_
_capteurs)_
_Problème rencontré : La fonction lors de plus de 4 capteurs à corréler mais énormément de temps à se finir, en effet ma fonction a une complexité en temps de O(n^(nombre de capteur)). J’essaie donc de transformer les whiles imbriqués les whiles en if mais n’y arrive pas et abandonne l’idée._
_Problème rencontré : Toujours des problèmes avec ma fonction d’interpolation (fait des pics bizarres toujours au même endroit dès que le capteur 5 est impliqué et fait beaucoup de bruits)_

**Implémentations d’une fonction de covariance.**
**Utilisation de la covariance pour créer une fonction renvoyant l’indice de corrélation entre deux données.**
**Début d’implémentation d’une fonction de détection d’anomalie. Première anomalie traitée : l’arrêt de fonctionnement d’un capteur. **
**Travailler à partir de la fonction Trace était plus facile pour mettre en évidence les anomalies. Modification et copie de la fonction Trace renommée Detection_anomalie pour qu’elle puisse surligner en rouge les passage d’arrêt du capteur.**

24 novembre 2020

_Remplace ma fonction d’interpolation par une fonction qui répète juste les valeurs précédentes à la place d’en créer une intermédiaire : Plus de pics bizarres ni de bruit_
_Fonction toujours très longue. Sa complexité finale est en O(n^6)._

**Fin de l’implémentation de la détection d’anomalies. Ajout d’une vérification des valeurs. La fonction repasse en jaunes les valeurs situées à une distance à la moyenne de plus de trois fois l’écart-type. Ces valeurs peuvent être considérés comme aberrantes.**
**Création d’une interaction avec l’utilisateur pour rendre le code plus vivant. Lancer le code fait apparaitre des dialogues guidant l’utilisateur en fonction de ce qu’il souhaite réaliser avec ces données.**

	Enfin il nous a fallu comprendre comment lancer ce programme depuis le power Shell de Windows. Pour cela il a fallu réinstaller les différents modules de python et en particulier trouver le moyen de revenir sur une version de pyplot antérieure capable d’être lue par le power Shell. 



