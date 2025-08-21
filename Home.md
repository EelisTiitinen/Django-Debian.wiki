# Django-sovelluksen tuotantoympäristö Debianille

Django-sovelluksen tuotantoympäristö poikkeaa sovelluskehityksen aikaisesta ympäristöstä, jossa ei ole riittävää
suojausta vihamielistä käyttäjää ajatellen. Seuraavassa kuvassa on periaatekaavio tuotantoympäristössä käytettävistä palvelimista ja palveluista.

![tuotantoympäristön periaatekaavio](https://github.com/EelisTiitinen/Django-Debian/blob/main/docs/pictures/periaatekaavio.png)

**NGINX** on web-palvelu, joka toimii edustapalvelimena ja näkyy sekä internet-käyttäjille, että lähiverkon ja langattoman verkon käyttäjille. Django-sovelluksen tietokanta on **PostgreSQL**-tietokantapalvelu, jossa säilytetään sovelluksen muuttuvia tietoja. **Gunicorn** on web-palvelu, joka luo WebSocket-yhteyden Django-sovellukseen. Käyttä