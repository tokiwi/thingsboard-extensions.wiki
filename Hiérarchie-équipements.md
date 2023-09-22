* Ajouter les relations de type `Sectors`, `Sites` (les `Contains` peuvent rester si c'est souhaitable)
  * corrigé manuellement pour les secteurs et sites de _Téléverbier SA (Testing Weble)_
* attributs `BLD-LAT` et `BLD-LONG` sur les bâtiments
  * utiliser un type double et pas un string
  * de préférence utiliser les noms génériques `latitude` et `longitude` (défaut ThingsBoard pour les widgets map)
  * Latitude et longitude étaient inversés sur les exemples.
    * corrigé manuellement
* hiérarchie étrange sur certains équipements
  * Un équipement contient un autre équipement qui est similaire et contient les mêmes devices.
  * ![image](https://github.com/tokiwi/thingsboard-extensions/assets/3709037/9a56e7cf-63a9-48bd-94bd-14bdd942f9ce)
* Il manque les zones (Floor et Space) avec les relations `Zones` avec le bâtiment.
* Il faudrait également quelques équipements affichable sur un étage avec la position pour validation
  * attributs `POS_X` et `POS_Y`
    * de préférence utiliser les noms par défaut pour les widgets Map `xPos` et `yPos`

Pour le cas spécifique des télécabines avec les cabanons, je réfléchis encore à comment organiser les cabanons en assets enfant et les relations qu'ils doivent avoir pour l'affichage sur la carte.



