Welcome to the guide-maux-d-enfants wiki!

Commit #8057b52898537aed42561163e7dbcbc111dd5ded only adds ~ in front of each image from src/assets.

Commit #c38b05afcbffe580c1e3d0ae8b4a8dccc1f93a8c switched all images from assets to public/statics in order to use Quasar static assets handling

https://quasar.dev/quasar-cli-webpack/handling-assets

https://v0-14.quasar-framework.org/guide/app-handling-static-assets.html

------------------------------------------------------------------
TODO

Pagination:
https://www.bezkoder.com/vue-pagination-axios/

https://quasar.dev/vue-components/pagination

https://axios-http.com/docs/handling_errors

https://quasar.dev/quasar-cli-vite/developing-spa/deploying

const dataOrganismes = await axios.get('http://localhost:1337/api/organismes?populate=*&pagination[pageSize]=25');

http://guide-maux-d-enfants.centresrelier.org/api/organismes?populate=*

Problème avec les images:

[2023-03-07 16:24:14.339] http: GET /src/assets/thematique-icons/addiction.png (3 ms) 404

[2023-03-07 16:24:14.341] http: GET /src/assets/thematique-icons/violence.png (3 ms) 404

[2023-03-07 16:24:14.342] http: GET /src/assets/thematique-icons/discrimination.png (2 ms) 404

[2023-03-07 16:24:14.344] http: GET /src/assets/thematique-icons/harc%C3%A8lement.png (1 ms) 404

[2023-03-07 16:24:14.346] http: GET /src/assets/thematique-icons/sant%C3%A9mentale.png (1 ms) 404

[2023-03-07 16:24:14.428] http: GET /src/assets/age-icons/primaire.png (6 ms) 404

[2023-03-07 16:24:14.432] http: GET /src/assets/thematique-icons/sexualit%C3%A9.png (7 ms) 404

[2023-03-07 16:24:14.434] http: GET /src/assets/age-icons/petiteenfance.png (1 ms) 404

[2023-03-07 16:24:14.436] http: GET /src/assets/age-icons/coll%C3%A8ge2.png (1 ms) 404

résoudre le problème des images
-> 2 solutions :
- préfixer les url (absolues) du symbole ~
- transformer les assets en assets statics (public/statics), éventuellement remove les autres si useless ;

exporter le basePath dans un fichier config -> ou dans routes ? ou faire quelque chose comme ça ? ;

installer un serveur pour pouvoir tester les builds sans passer par Quasar ;

passer les propriétés de l'objet organismes en français pour éviter les confusions ;
