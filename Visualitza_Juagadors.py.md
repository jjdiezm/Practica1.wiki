Fitxer amb dues funcions per a obtenir les imatges dels jugadors. Llegeix el fitxer 'Fotos.pickle' que conté, en format binari, les imatges de cada jugador.

* **team_photos(team_list)** Espera una llista d'equips i carrega les imatges dels jugadors a un plot d'una en una. Exemple:
```Python
full_team_list = ['Alavés', 'Athletic', 'Atlético', 'Barça', 'Betis', 'Celta', 
                  'Eibar', 'Espanyol', 'Getafe', 'Girona', 'Huesca', 'Leganés', 
                  'Levante', 'Rayo', 'Real Madrid', 'Real Sociedad',
                  'Sevilla FC', 'Valencia', 'Valladolid', 'Villarreal']
team_photos(full_team_list[17:])
```
 
![Exemple de imatge de jugador](https://raw.githubusercontent.com/jjdiezm/Practica1/master/img_informe/jugador.jpg)  

* **team_facebook(team_list, cols=5)** Espera una llista d'equips i carrega les imatges montant una visualització tipus anuari de cada equip:
```Python
full_team_list = ['Alavés', 'Athletic', 'Atlético', 'Barça', 'Betis', 'Celta', 
                  'Eibar', 'Espanyol', 'Getafe', 'Girona', 'Huesca', 'Leganés', 
                  'Levante', 'Rayo', 'Real Madrid', 'Real Sociedad',
                  'Sevilla FC', 'Valencia', 'Valladolid', 'Villarreal']
team_facebook(full_team_list[i] for i in [2, 3, 8, 14, 16, 17])
```
![Exemple de visualització tipus anuari](https://raw.githubusercontent.com/jjdiezm/Practica1/master/img_informe/equip_facebook.jpg)