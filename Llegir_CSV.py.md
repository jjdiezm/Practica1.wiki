Fitxer bàsic per a obrir els csv amb pandas i poder revisar els fitxers, aporta dues funcions:
* **print_csv(file)** Imprimeix una vista prèvia a una taula feta amb Pandas
* **print_filtered_csv(file)** Imprimeix les dades agrupades per una columna (per exemple equip...)

Exemples:

```Python
file_stats = "estadistiques_jugadors.csv"
print_csv(file_stats)
```  

Torna:  

```
                 jug_id              nom  ... ranking_gols_ok promig_gols_ok
0    01_0101_2018_19054            Messi  ...             170           0,74
1    01_0101_2018_39336           Suárez  ...             123           0,86
2    01_0101_2018_49464           Stuani  ...              51           1,23
3    01_0101_2018_83912       Ben Yedder  ...             135           0,88
4    01_0101_2018_19927          Benzema  ...              69           1,03
5   01_0101_2018_109270             Mata  ...             198           0,69
6    01_0101_2018_40270            Aspas  ...              85           1,47
7    01_0101_2018_86349          Charles  ...             225           0,62
8   01_0101_2018_119403         De Tomás  ...              11           1,62
9    01_0101_2018_76650        Griezmann  ...             186           0,66
10  01_0101_2018_202044   Borja Iglesias  ...              27           1,29
11  01_0101_2018_219000        Oyarzabal  ...              76           1,04
12  01_0101_2018_109702            Roger  ...              69            1,2
13  01_0101_2018_215206       Maxi Gómez  ...              20           1,46
14   01_0101_2018_76555        J. Molina  ...             149           0,76
15   01_0101_2018_73314     Willian José  ...             198           0,78
16  01_0101_2018_165811      André Silva  ...              97           1,04
17   01_0101_2018_88484          Sarabia  ...              76           1,12
18  01_0101_2018_165375          Morales  ...               3           1,71
19  01_0101_2018_197334         Williams  ...              76            1,0
20   01_0101_2018_36903             Bale  ...             170           0,87
21  01_0101_2018_234991        En-Nesyri  ...             149           0,92
22  01_0101_2018_219438       O. Dembélé  ...             289            0,5
23   01_0101_2018_51952           Parejo  ...             159           0,78
24  01_0101_2018_193454           Ekambi  ...             135           0,85
25   01_0101_2018_80791           Enrich  ...              51           1,19
26   01_0101_2018_88550            Portu  ...              31            1,4
27   01_0101_2018_18498        R. García  ...             242            0,6
28  01_0101_2018_168287          Calleri  ...             107            1,0
29  01_0101_2018_205992            Ávila  ...             123           0,92
..                  ...              ...  ...             ...            ...
70  01_0101_2018_100868           Araújo  ...              20           1,52
71  01_0101_2018_168636        Enes Ünal  ...             135           0,92
72   01_0101_2018_48854         Orellana  ...              43           1,32
73  01_0101_2018_167199           Thomas  ...             242            0,6
74  01_0101_2018_223757            Óscar  ...             170            0,8
75   01_0101_2018_96785      Óscar Plano  ...              20           1,52
76   01_0101_2018_96771          Alcaraz  ...              39           1,31
77  01_0101_2018_208380          Pedraza  ...              85           1,08
78  01_0101_2018_165682        Álvaro Gª  ...             111           0,96
79   01_0101_2018_49309           Banega  ...              76           1,07
80   01_0101_2018_84471             Ibai  ...             186            0,7
81   01_0101_2018_37055           Modric  ...              97            1,0
82  01_0101_2018_132161          Embarba  ...              51           1,14
83  01_0101_2018_195364           Jordán  ...              51           1,14
84   01_0101_2018_34703          Rakitic  ...             159           0,75
85  01_0101_2018_242831  Peru Nolaskoain  ...             305           1,38
86  01_0101_2018_244363          Cardona  ...             399            0,4
87  01_0101_2018_454317    Enric Gallego  ...             289            1,2
88  01_0101_2018_173219       Leo Suárez  ...             418           0,25
89   01_0101_2018_52117       S. Doumbia  ...             399           0,33
90   01_0101_2018_14464           Aduriz  ...             318           0,77
91  01_0101_2018_169201     Chema Rguez.  ...             217           1,13
92   01_0101_2018_18507      Diego Costa  ...             349           0,53
93  01_0101_2018_103263             Inui  ...             335            0,6
94   01_0101_2018_48832          Rosales  ...             198            1,2
95  01_0101_2018_168598         Sanabria  ...             289            0,8
96  01_0101_2018_246333         Vinícius  ...             318           0,67
97  01_0101_2018_208135         Diakhaby  ...             318           0,63
98   01_0101_2018_39563          Marcelo  ...             149           1,38
99   01_0101_2018_50401       N. Kalinic  ...             399           0,25

[100 rows x 23 columns]
```

```Python
file_players = "jugadors.csv"
print_filtered_csv(file_players, 'Equip')
```  

Torna (Mostra d'un sol equip):  
```
Equip: Villarreal
     Unnamed: 0      idDB                Nom          Funcio Dorsal
569         569       NaN     Javier Calleja      Entrenador      0
570         570   48772.0      Sergio Asenjo         Portero      1
571         571   51792.0   Andrés Fernández         Portero     13
572         572   20694.0    Mariano Barbosa         Portero     25
573         573   76610.0       Mario Gaspar         Defensa      2
574         574   96084.0    Álvaro González         Defensa      3
575         575  121221.0  Ramiro Funes Mori         Defensa      4
576         576   51948.0        Víctor Ruiz         Defensa      6
577         577   58792.0        Jaume Costa         Defensa     11
578         578  220162.0           Miguelón         Defensa     15
579         579    7261.0     Daniele Bonera         Defensa     23
580         580       NaN       Pepe Castaño         Defensa     33
581         581       NaN   Xavier Quintillá         Defensa     39
582         582  241160.0   Santiago Cáseres  Centrocampista      5
583         583  217593.0      Pablo Fornals  Centrocampista      8
584         584   54513.0     Vicente Iborra  Centrocampista     10
585         585   98961.0     Manu Trigueros  Centrocampista     14
586         586  208380.0    Alfonso Pedraza  Centrocampista     16
587         587   21250.0         Javi Fuego  Centrocampista     18
588         588   19524.0      Santi Cazorla  Centrocampista     19
589         589   39817.0      Bruno Soriano  Centrocampista     21
590         590  227164.0    Manuel Morlanes  Centrocampista     28
591         591  218328.0   Samuel Chukwueze  Centrocampista     30
592         592       NaN        Iván Martín  Centrocampista     37
593         593       NaN       Andrei Ratiu  Centrocampista     42
594         594   93721.0      Gerard Moreno       Delantero      7
595         595  111274.0       Carlos Bacca       Delantero      9
596         596  193454.0   Karl Toko Ekambi       Delantero     17
597         597  240071.0               Raba       Delantero     22
```