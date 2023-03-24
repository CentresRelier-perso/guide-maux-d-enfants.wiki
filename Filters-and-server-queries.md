Le filtrage est effectué côté serveur, en fonction des filtres sélectionnés par l'utilisateur (et du contenu de la barre de recherche textuelle).

### Exemples:

- http://guide-maux-d-enfants.centresrelier.org/api/organismes?populate=*
-> renvoie tous les organismes présents dans la base de données.

- http://guide-maux-d-enfants.centresrelier.org/api/organismes?populate=*&filters[ages][age][$eq]=Coll%C3%A8ge
-> renvoie tous les organismes dont l'âge correspond à "Collège".

- http://guide-maux-d-enfants.centresrelier.org/api/organismes?populate=*&filters[$and][0][ages][age][$eq]=Coll%C3%A8ge&filters[$and][1][ages][age][$eq]=Lyc%C3%A9e
-> renvoie tous les organismes dont l'âge correspond à "Collège" et "Lycée".

- http://guide-maux-d-enfants.centresrelier.org/api/organismes?populate=*&filters[%24and][0][thematiques][thematiques][%24contains]=Addiction&filters[%24and][1][thematiques][thematiques][%24contains]=Violence
-> renvoie tous les organismes qui ont pour thématique "Addiction" et "Violence".

- http://guide-maux-d-enfants.centresrelier.org/api/organismes?populate=*&filters[$or][0][commune][$eqi]=Grenoble&filters[$or][1][code_postal][$eqi]=Grenoble
-> renvoie tous les organismes dont la commune correspond à "Grenoble" ou dont le code postal correspond à "Grenoble".
(Input unique pour le filtre commune et code postal, c'est la barre de recherche textuelle)

- http://guide-maux-d-enfants.centresrelier.org/api/organismes?populate=*&filters[$or][0][commune][$eqi]=Lyon&filters[$or][1][code_postal][$startsWith]=69
-> renvoie tous les organismes dont la commune vaut "Lyon" ou dont le code postal commence par "69".

### Ressources:
- https://docs.strapi.io/dev-docs/api/rest/parameters
- https://docs.strapi.io/dev-docs/api/rest/filters-locale-publication#filtering