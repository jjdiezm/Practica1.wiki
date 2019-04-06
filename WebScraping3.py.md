Obté les dades estadístiques dels millors jugadors (Trofeu Pichichi), millors porters (Trofeu Zamora) i millors entrenadors (Trofeu Miguel Muñoz). Els resultats queden emmagatzemats a tres fitxers de tipus csv:

1. **pichichi_stats.csv** Conté les dades dels 50  millors goletjadors:  

| Camp | Descripció | Exemple | 
|------|------------|---------| 
| ranking | Posició ordinal al Trofeu | 1 |
| nom | Nom del jugador | Messi |
| nomEquip | Nom del seu equip | Barcelona |
| golsTotals | Nombre total de gols marcats | 32 |
| GolsPeu | Gols fets amb el peu | 22 |
| GolsCap | Gols fets amb el cap | 0 |
| GolsPenal | Gols fets de penalty | 4 |
| GolsFalta | Gols fets de falta | 6 |

2. **zamora_stats.csv** Conté les dades tots els porters que han jugat enguany:  

| Camp | Descripció | Exemple | 
|------|------------|---------| 
| ranking | Posició ordinal al Trofeu | 1 |
| nom | Nom del jugador | Oblak |
| nomEquip | Nom del seu equip | Atlético |
| Coeficient | Gols/Partits | "0,63" |
| GolsRebuts | Total de gols encaixats | 19 |
| Partits jugats | Total de partits jugats | 30 |

3. **miguel-munoz_stats.csv** Conté el ranking de tots els entrenadors (cesats o en actiu) segons la valoració de Marca que s'acumula a cada partit:  

| Camp | Descripció | Exemple | 
|------|------------|---------| 
| ranking | Posició ordinal al Trofeu | 1 |
| nom | Nom del entrenador | Diego Simeone |
| nomEquip | Nom del seu equip | Atlético |
| Valoració | Valoració que ha rebut | 53 |
