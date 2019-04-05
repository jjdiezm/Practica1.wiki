# WebScraping1.py

Obté les plantilles de la lliga de Primera Divisió del Futbol Espanyol - Temporada 2018-2019. Les dades obtingudes queden emmatgazemades en dos fitxers segons el tipus de continguts:

1. **Jugadors.csv** Conté les dades alfanumèriques:
** 'idDB': codi assignat al jugador en la base de dades.
** 'Nom': nom del jugador.
** 'Equip': equip en el que juga.
** 'Funcio': funció al camp, posició de joc.
** 'Dorsal': número que porta a la samarreta.

2. **fotos.pickle** Conté en format binari les fotografies de tots els 595 jugadors inscrits. En el cas de no disposar de fotografia se li assigna una imatge per defecte de color fosc, i per cada fotografia les dades alfanumèriques identificatives en format: nomEquip_dorsal_nomJugador
