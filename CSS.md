# Comment trouver la page css général:
**Ce CSS devrait être utilisée pour modifier des classes qui sont utilisées dans différentes pages, telles que : body ou btn-primary (une classe de Bootstrap).**

Pour les futurs programmeurs de l'équipe maintenance, si possible, essayé de ranger toutes les classes qui sont utilisées seulement dans une seule page et qui va être utilisées seulement dans une page dans le css de leur page. Les programmeurs qui ont initié le projet n'ont pas respecté l'objectif initial de site.css

La css du projet est un peu "spécial", la plus part du css de l'application est dans: StimulusFrontEnd/wwwroot/css/site.css

![csslien](https://github.com/LouisSeranne/DICJ_Stimulus_A23/assets/89397648/5cbe283a-5ba3-436e-a6de-9516085b48ad)

Il existe d'autre page css, la plus part possède des classes différentes

## Comment lire et changer les classes css:

Site.css ce présente comme ca:

![exemplecss](https://github.com/LouisSeranne/DICJ_Stimulus_A23/assets/89397648/7d32d399-d795-4046-a982-0c0b1a596fa0)

* /*////////////////////////////////////////////////////////*/
* /*NOM DE LA PAGE OU AUTRE CHOSE*/
* /*////////////////////////////////////////////////////////*/

permet de ranger les classes css, les regrouper ensemble

**Il est obligatoire de regrouper toute les classes d'une page ensemble**


A la fin de la classes mettez une autre "barrière" comme ca: 
/*////////////////////////////////////////////////////////*/