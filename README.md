# Czech Republic — OpenStreetMap places and cities

The named places and the cities of **Czech Republic** (CZ), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 928,449 places in 74 part(s) of this repository
- 58,699 cities, towns, villages and hamlets in 5 file(s) under `cities/`
- 88,922 transport stops and 5,034 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **13 cities**, **525 towns** and 58,161 smaller settlements, 58,699 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Brno | city | 49.1922 | 16.6113 |
| Hradec Králové | city | 50.2092 | 15.8328 |
| Jihlava | city | 49.3961 | 15.5903 |
| Karlovy Vary | city | 50.2306 | 12.8701 |
| Liberec | city | 50.7703 | 15.0584 |
| Olomouc | city | 49.5941 | 17.2511 |
| Ostrava | city | 49.8354 | 18.2930 |
| Pardubice | city | 50.0386 | 15.7791 |
| Plzeň | city | 49.7477 | 13.3775 |
| Praha | city | 50.0875 | 14.4213 |
| Zlín | city | 49.2268 | 17.6667 |
| Ústí nad Labem | city | 50.6603 | 14.0381 |
| České Budějovice | city | 48.9747 | 14.4743 |
| Adamov | town | 49.3009 | 16.6545 |
| Aš | town | 50.2216 | 12.1896 |
| Bakov nad Jizerou | town | 50.4801 | 14.9388 |
| Bavorov | town | 49.1215 | 14.0786 |
| Bechyně | town | 49.2954 | 14.4688 |
| Benešov | town | 49.7829 | 14.6876 |
| Benešov nad Ploučnicí | town | 50.7413 | 14.3112 |
| Benátky nad Jizerou | town | 50.2918 | 14.8260 |
| Beroun | town | 49.9640 | 14.0734 |
| Bezdružice | town | 49.9072 | 12.9711 |
| Blansko | town | 49.3636 | 16.6442 |
| Blatná | town | 49.4240 | 13.8841 |
| Blovice | town | 49.5822 | 13.5404 |
| Bohumín | town | 49.9042 | 18.3574 |
| Bojkovice | town | 49.0389 | 17.8148 |
| Bor | town | 49.7117 | 12.7752 |
| Borohrádek | town | 50.0978 | 16.0933 |
| Borovany | town | 48.8999 | 14.6420 |
| Boskovice | town | 49.4878 | 16.6602 |
| Brandýs nad Labem-Stará Boleslav | town | 50.1912 | 14.6650 |
| Brandýs nad Orlicí | town | 50.0019 | 16.2853 |
| Broumov | town | 50.5855 | 16.3323 |
| Brtnice | town | 49.3068 | 15.6767 |
| Brumov-Bylnice | town | 49.0915 | 18.0227 |
| Bruntál | town | 49.9885 | 17.4653 |
| Brušperk | town | 49.7004 | 18.2216 |
| Budišov nad Budišovkou | town | 49.7950 | 17.6289 |
| Budyně nad Ohří | town | 50.4043 | 14.1259 |
| Bučovice | town | 49.1492 | 17.0019 |
| Buštěhrad | town | 50.1558 | 14.1888 |
| Bystřice | town | 49.7321 | 14.6674 |
| Bystřice nad Pernštejnem | town | 49.5230 | 16.2611 |
| Bystřice pod Hostýnem | town | 49.3995 | 17.6738 |
| Bzenec | town | 48.9736 | 17.2668 |
| Bílina | town | 50.5486 | 13.7747 |
| Bílovec | town | 49.7568 | 18.0162 |
| Bělá nad Radbuzou | town | 49.5913 | 12.7175 |
| Bělá pod Bezdězem | town | 50.5015 | 14.8041 |
| Břeclav | town | 48.7594 | 16.8813 |
| Březnice | town | 49.5573 | 13.9509 |
| Březová | town | 50.1473 | 12.6468 |
| Březová nad Svitavou | town | 49.6448 | 16.5174 |
| Břidličná | town | 49.9117 | 17.3711 |
| Cheb | town | 50.0794 | 12.3704 |
| Chlumec | town | 50.7000 | 13.9398 |
| Chlumec nad Cidlinou | town | 50.1544 | 15.4603 |
| Choceň | town | 50.0011 | 16.2240 |
| Chodov | town | 50.2391 | 12.7489 |
| Chomutov | town | 50.4607 | 13.4178 |
| Chotěboř | town | 49.7202 | 15.6704 |
| Chrast | town | 49.9019 | 15.9340 |
| Chrastava | town | 50.8173 | 14.9689 |
| Chropyně | town | 49.3567 | 17.3645 |
| Chrudim | town | 49.9511 | 15.7948 |
| Chvaletice | town | 50.0349 | 15.4184 |
| Chýnov | town | 49.4068 | 14.8112 |
| Chýně | town | 50.0607 | 14.2273 |
| Cvikov | town | 50.7767 | 14.6330 |
| Dačice | town | 49.0818 | 15.4372 |
| Desná | town | 50.7601 | 15.3028 |
| Deštná | town | 49.2652 | 14.9238 |
| Dobrovice | town | 50.3693 | 14.9623 |
| Dobruška | town | 50.2921 | 16.1606 |
| Dobřany | town | 49.6554 | 13.2908 |
| Dobřichovice | town | 49.9275 | 14.2743 |
| Dobříš | town | 49.7814 | 14.1704 |
| Doksy | town | 50.5643 | 14.6553 |
| Dolní Benešov | town | 49.9210 | 18.1084 |
| Dolní Bousov | town | 50.4384 | 15.1276 |
| Dolní Kounice | town | 49.0703 | 16.4650 |
| Domažlice | town | 49.4404 | 12.9298 |
| Dubí | town | 50.6813 | 13.7888 |
| Dubňany | town | 48.9175 | 17.0955 |
| Duchcov | town | 50.6040 | 13.7462 |
| Dvůr Králové nad Labem | town | 50.4319 | 15.8140 |
| Děčín | town | 50.7824 | 14.2147 |
| Františkovy Lázně | town | 50.1224 | 12.3489 |
| Frenštát pod Radhoštěm | town | 49.5474 | 18.2117 |
| Fryšták | town | 49.2852 | 17.6835 |
| Frýdek-Místek | town | 49.6856 | 18.3483 |
| Frýdlant | town | 50.9217 | 15.0795 |
| Frýdlant nad Ostravicí | town | 49.5931 | 18.3596 |
| Fulnek | town | 49.7126 | 17.9032 |
| Gmünd | town | 48.7729 | 14.9862 |
| Golčův Jeníkov | town | 49.8160 | 15.4773 |
| Habartov | town | 50.1826 | 12.5502 |
| Hanušovice | town | 50.0784 | 16.9347 |
| Harrachov | town | 50.7720 | 15.4315 |
| Hartmanice | town | 49.1703 | 13.4548 |
| Havlíčkův Brod | town | 49.6069 | 15.5796 |
| Havířov | town | 49.7801 | 18.4368 |
| Hejnice | town | 50.8781 | 15.1820 |
| Heřmanův Městec | town | 49.9470 | 15.6647 |
| Hlinsko | town | 49.7626 | 15.9073 |
| Hluboká nad Vltavou | town | 49.0523 | 14.4343 |
| Hluk | town | 48.9883 | 17.5269 |
| Hlučín | town | 49.8967 | 18.1870 |
| Hodkovice nad Mohelkou | town | 50.6656 | 15.0901 |
| Hodonín | town | 48.8564 | 17.1235 |
| Hohenberg an der Eger | town | 50.0969 | 12.2231 |
| Holešov | town | 49.3337 | 17.5787 |
| Holice | town | 50.0663 | 15.9858 |
| Holýšov | town | 49.5936 | 13.1013 |
| Horažďovice | town | 49.3210 | 13.7004 |
| Horní Bříza | town | 49.8411 | 13.3574 |
| Horní Cerekev | town | 49.3193 | 15.3292 |
| Horní Planá | town | 48.7673 | 14.0322 |
| Horní Slavkov | town | 50.1391 | 12.8078 |
| Horšovský Týn | town | 49.5299 | 12.9437 |
| Hostinné | town | 50.5409 | 15.7233 |
| Hostivice | town | 50.0815 | 14.2586 |
| Hostomice | town | 49.8253 | 14.0456 |
| Hořice | town | 50.3682 | 15.6323 |
| Hořovice | town | 49.8363 | 13.9029 |
| Hradec nad Moravicí | town | 49.8709 | 17.8755 |
| Hranice | town | 49.5482 | 17.7347 |
| Hrob | town | 50.6591 | 13.7255 |
| Hronov | town | 50.4800 | 16.1820 |
| Hrotovice | town | 49.1077 | 16.0607 |
| Hrušovany nad Jevišovkou | town | 48.8299 | 16.4022 |
| Hrádek | town | 49.7099 | 13.6541 |
| Hrádek nad Nisou | town | 50.8522 | 14.8437 |
| Hulín | town | 49.3170 | 17.4635 |
| Humpolec | town | 49.5419 | 15.3587 |
| Husinec | town | 49.0550 | 13.9870 |
| Hustopeče | town | 48.9400 | 16.7370 |
| Ivančice | town | 49.1016 | 16.3776 |
| Jablonec nad Jizerou | town | 50.7034 | 15.4296 |
| Jablonec nad Nisou | town | 50.7241 | 15.1711 |
| Jablonné nad Orlicí | town | 50.0296 | 16.6002 |
| Jablonné v Podještědí | town | 50.7658 | 14.7614 |
| Jablunkov | town | 49.5767 | 18.7646 |
| Janovice nad Úhlavou | town | 49.3453 | 13.2176 |
| Janské Lázně | town | 50.6306 | 15.7807 |
| Jaroměř | town | 50.3555 | 15.9189 |
| Jaroměřice nad Rokytnou | town | 49.0943 | 15.8933 |
| Javorník | town | 50.3908 | 17.0018 |
| Jemnice | town | 49.0192 | 15.5699 |
| Jesenice | town | 49.9688 | 14.5158 |
| Jeseník | town | 50.2296 | 17.2046 |
| Jevišovice | town | 48.9875 | 15.9897 |
| Jevíčko | town | 49.6325 | 16.7118 |
| Jilemnice | town | 50.6092 | 15.5065 |
| Jindřichův Hradec | town | 49.1443 | 15.0033 |
| Jirkov | town | 50.5001 | 13.4476 |
| Jistebnice | town | 49.4856 | 14.5277 |
| Jičín | town | 50.4370 | 15.3516 |
| Jiříkov | town | 50.9951 | 14.5691 |
| Jílové | town | 50.7611 | 14.1042 |
| Jílové u Prahy | town | 49.8953 | 14.4933 |
| Kadaň | town | 50.3762 | 13.2710 |
| Kamenice nad Lipou | town | 49.3031 | 15.0755 |
| Kamenický Šenov | town | 50.7736 | 14.4729 |
| Kaplice | town | 48.7389 | 14.4937 |
| Kardašova Řečice | town | 49.1848 | 14.8531 |
| Karviná | town | 49.8543 | 18.5417 |
| Kasejovice | town | 49.4625 | 13.7407 |
| Kaznějov | town | 49.8931 | 13.3829 |
| Kašperské Hory | town | 49.1435 | 13.5561 |
| Kdyně | town | 49.3910 | 13.0393 |
| Kladno | town | 50.1466 | 14.1026 |
| Kladruby | town | 49.7153 | 12.9800 |
| Klatovy | town | 49.3951 | 13.2936 |
| Klecany | town | 50.1757 | 14.4117 |
| Klimkovice | town | 49.7884 | 18.1254 |
| Klingenthal | town | 50.3581 | 12.4679 |
| Klobouky u Brna | town | 48.9952 | 16.8597 |
| Klášterec nad Ohří | town | 50.3843 | 13.1710 |
| Kojetín | town | 49.3523 | 17.3026 |
| Kolín | town | 50.0289 | 15.2012 |
| Konice | town | 49.5905 | 16.8894 |
| Kopřivnice | town | 49.5989 | 18.1452 |
| Kosmonosy | town | 50.4390 | 14.9305 |
| Kostelec na Hané | town | 49.5140 | 17.0582 |
| Kostelec nad Labem | town | 50.2265 | 14.5855 |
| Kostelec nad Orlicí | town | 50.1228 | 16.2122 |
| Kostelec nad Černými lesy | town | 49.9919 | 14.8558 |
| Kouřim | town | 50.0034 | 14.9770 |
| Košťany | town | 50.6550 | 13.7546 |
| Kožlany | town | 49.9939 | 13.5411 |
| Kralovice | town | 49.9821 | 13.4867 |
| Kralupy nad Vltavou | town | 50.2415 | 14.3107 |
| Kraslice | town | 50.3288 | 12.5086 |
| Kravaře | town | 49.9321 | 18.0044 |
| Krnov | town | 50.0899 | 17.7041 |
| Kroměříž | town | 49.2984 | 17.3930 |
| Krupka | town | 50.6847 | 13.8577 |
| Králíky | town | 50.0843 | 16.7604 |
| Králův Dvůr | town | 49.9475 | 14.0395 |
| Krásná Hora nad Vltavou | town | 49.6046 | 14.2774 |
| Krásná Lípa | town | 50.9146 | 14.5063 |
| Kudowa-Zdrój | town | 50.4420 | 16.2416 |
| Kunovice | town | 49.0419 | 17.4662 |
| Kunštát | town | 49.5072 | 16.5185 |
| Kurort Oberwiesenthal | town | 50.4194 | 12.9710 |
| Kutná Hora | town | 49.9487 | 15.2681 |
| Kuřim | town | 49.2988 | 16.5314 |
| Kyjov | town | 49.0104 | 17.1225 |
| Kynšperk nad Ohří | town | 50.1183 | 12.5311 |
| Lanškroun | town | 49.9124 | 16.6119 |
| Lanžhot | town | 48.7246 | 16.9667 |
| Ledeč nad Sázavou | town | 49.6950 | 15.2778 |
| Letohrad | town | 50.0361 | 16.4986 |
| Letovice | town | 49.5467 | 16.5739 |
| Libochovice | town | 50.4061 | 14.0422 |
| Libušín | town | 50.1682 | 14.0546 |
| Libčice nad Vltavou | town | 50.1989 | 14.3624 |
| Liběchov | town | 50.4078 | 14.4467 |
| Lipník nad Bečvou | town | 49.5273 | 17.5861 |
| Litomyšl | town | 49.8725 | 16.3101 |
| Litoměřice | town | 50.5341 | 14.1318 |
| Litovel | town | 49.7013 | 17.0759 |
| Litvínov | town | 50.6009 | 13.6111 |
| Lišov | town | 49.0159 | 14.6083 |
| Loket | town | 50.1860 | 12.7540 |
| Lom | town | 50.5933 | 13.6573 |
| Lomnice nad Lužnicí | town | 49.0815 | 14.7181 |
| Lomnice nad Popelkou | town | 50.5311 | 15.3729 |
| Louny | town | 50.3573 | 13.7969 |
| Lovosice | town | 50.5150 | 14.0518 |
| Loštice | town | 49.7449 | 16.9281 |
| Luhačovice | town | 49.0997 | 17.7577 |
| Luže | town | 49.8934 | 16.0284 |
| Lysá nad Labem | town | 50.2017 | 14.8328 |
| Lázně Bohdaneč | town | 50.0764 | 15.6798 |
| Lázně Bělohrad | town | 50.4290 | 15.5828 |
| Manětín | town | 49.9917 | 13.2323 |
| Mariánské Lázně | town | 49.9740 | 12.7033 |
| Meziboří | town | 50.6203 | 13.6071 |
| Meziměstí | town | 50.6257 | 16.2395 |
| Mikulov | town | 48.8069 | 16.6384 |
| Milevsko | town | 49.4503 | 14.3595 |
| Milovice | town | 50.2260 | 14.8886 |
| Mimoň | town | 50.6589 | 14.7244 |
| Miroslav | town | 48.9473 | 16.3134 |
| Mirotice | town | 49.4290 | 14.0369 |
| Mirovice | town | 49.5158 | 14.0366 |
| Mirošov | town | 49.6879 | 13.6581 |
| Mladá Boleslav | town | 50.4116 | 14.9031 |
| Mladá Vožice | town | 49.5332 | 14.8089 |
| Mnichovo Hradiště | town | 50.5230 | 14.9741 |
| Mníšek pod Brdy | town | 49.8664 | 14.2609 |
| Modřice | town | 49.1289 | 16.6137 |
| Mohelnice | town | 49.7769 | 16.9196 |
| Moravská Třebová | town | 49.7582 | 16.6641 |
| Moravské Budějovice | town | 49.0526 | 15.8093 |
| Moravský Beroun | town | 49.7939 | 17.4427 |
| Moravský Krumlov | town | 49.0493 | 16.3115 |
| Most | town | 50.5033 | 13.6361 |
| Mýto | town | 49.7890 | 13.7347 |
| Mělník | town | 50.3521 | 14.4748 |
| Město Albrechtice | town | 50.1631 | 17.5750 |
| Město Touškov | town | 49.7758 | 13.2509 |
| Měčín | town | 49.4796 | 13.4049 |
| Mšeno | town | 50.4382 | 14.6326 |
| Nalžovské Hory | town | 49.3336 | 13.5496 |
| Napajedla | town | 49.1716 | 17.5114 |
| Nechanice | town | 50.2374 | 15.6328 |
| Nejdek | town | 50.3248 | 12.7333 |
| Nepomuk | town | 49.4859 | 13.5821 |
| Neratovice | town | 50.2599 | 14.5175 |
| Netolice | town | 49.0494 | 14.1960 |
| Neveklov | town | 49.7535 | 14.5334 |
| Novosedly | town | 48.8369 | 16.4934 |
| Nová Bystřice | town | 49.0193 | 15.1029 |
| Nová Paka | town | 50.4948 | 15.5150 |
| Nová Role | town | 50.2709 | 12.7842 |
| Nová Včelnice | town | 49.2394 | 15.0726 |
| Nové Hrady | town | 48.7897 | 14.7784 |
| Nové Město na Moravě | town | 49.5617 | 16.0744 |
| Nové Město nad Metují | town | 50.3442 | 16.1513 |
| Nové Město pod Smrkem | town | 50.9255 | 15.2300 |
| Nové Strašecí | town | 50.1533 | 13.8998 |
| Nový Bor | town | 50.7579 | 14.5555 |
| Nový Bydžov | town | 50.2418 | 15.4908 |
| Nový Jičín | town | 49.5949 | 18.0103 |
| Nový Knín | town | 49.7871 | 14.2908 |
| Nymburk | town | 50.1853 | 15.0414 |
| Náchod | town | 50.4167 | 16.1623 |
| Náměšť nad Oslavou | town | 49.2074 | 16.1578 |
| Nýrsko | town | 49.2936 | 13.1435 |
| Nýřany | town | 49.7131 | 13.2075 |
| Odolena Voda | town | 50.2334 | 14.4108 |
| Odry | town | 49.6622 | 17.8303 |
| Olešnice | town | 49.5577 | 16.4223 |
| Opava | town | 49.9389 | 17.9024 |
| Opočno | town | 50.2677 | 16.1145 |
| Orlová | town | 49.8459 | 18.4309 |
| Osek | town | 50.6231 | 13.6861 |
| Oslavany | town | 49.1236 | 16.3365 |
| Ostrov | town | 50.3062 | 12.9390 |
| Otrokovice | town | 49.2088 | 17.5354 |
| Pacov | town | 49.4707 | 15.0036 |
| Paskov | town | 49.7318 | 18.2904 |
| Pec pod Sněžkou | town | 50.6936 | 15.7336 |
| Pelhřimov | town | 49.4309 | 15.2232 |
| Petřvald | town | 49.8311 | 18.3898 |
| Pečky | town | 50.0898 | 15.0292 |
| Planá | town | 49.8684 | 12.7382 |
| Planá nad Lužnicí | town | 49.3511 | 14.7047 |
| Plasy | town | 49.9341 | 13.3889 |
| Plesná | town | 50.2208 | 12.3467 |
| Plumlov | town | 49.4661 | 17.0149 |
| Plánice | town | 49.3899 | 13.4711 |
| Poběžovice | town | 49.5107 | 12.8028 |
| Podbořany | town | 50.2292 | 13.4114 |
| Poděbrady | town | 50.1430 | 15.1191 |
| Pohořelice | town | 48.9817 | 16.5242 |
| Police nad Metují | town | 50.5369 | 16.2335 |
| Polička | town | 49.7149 | 16.2654 |
| Polná | town | 49.4873 | 15.7188 |
| Postoloprty | town | 50.3601 | 13.7028 |
| Počátky | town | 49.2602 | 15.2404 |
| Prachatice | town | 49.0129 | 13.9978 |
| Proseč | town | 49.8059 | 16.1165 |
| Prostějov | town | 49.4721 | 17.1118 |
| Protivín | town | 49.1982 | 14.2175 |
| Pyšely | town | 49.8768 | 14.6770 |
| Písek | town | 49.3088 | 14.1477 |
| Přelouč | town | 50.0394 | 15.5607 |
| Přerov | town | 49.4554 | 17.4509 |
| Přeštice | town | 49.5726 | 13.3296 |
| Přibyslav | town | 49.5768 | 15.7386 |
| Přimda | town | 49.6746 | 12.6763 |
| Příbor | town | 49.6401 | 18.1438 |
| Příbram | town | 49.6901 | 14.0104 |
| Rabí | town | 49.2809 | 13.6189 |
| Radnice | town | 49.8571 | 13.6063 |
| Rajhrad | town | 49.0891 | 16.6030 |
| Rakovník | town | 50.1041 | 13.7310 |
| Ralsko | town | 50.5858 | 14.8041 |
| Rejštejn | town | 49.1405 | 13.5152 |
| Rokycany | town | 49.7429 | 13.5948 |
| Rokytnice nad Jizerou | town | 50.7272 | 15.4639 |
| Rokytnice v Orlických horách | town | 50.1647 | 16.4657 |
| Ronov nad Doubravou | town | 49.8882 | 15.5315 |
| Rosice | town | 49.1826 | 16.3878 |
| Rotava | town | 50.3059 | 12.5611 |
| Roudnice nad Labem | town | 50.4245 | 14.2604 |
| Rousínov | town | 49.2015 | 16.8821 |
| Roztoky | town | 50.1608 | 14.3824 |
| Rožmberk nad Vltavou | town | 48.6547 | 14.3666 |
| Rožmitál pod Třemšínem | town | 49.6022 | 13.8640 |
| Rožnov pod Radhoštěm | town | 49.4588 | 18.1430 |
| Rtyně v Podkrkonoší | town | 50.5055 | 16.0712 |
| Rudná | town | 50.0338 | 14.2312 |
| Rudolfov | town | 48.9936 | 14.5412 |
| Rumburk | town | 50.9518 | 14.5569 |
| Rychnov nad Kněžnou | town | 50.1632 | 16.2748 |
| Rychvald | town | 49.8663 | 18.3764 |
| Rájec-Jestřebí | town | 49.4091 | 16.6270 |
| Rýmařov | town | 49.9320 | 17.2715 |
| Sadská | town | 50.1361 | 14.9860 |
| Sedlec-Prčice | town | 49.5726 | 14.5327 |
| Sedlice | town | 49.3772 | 13.9395 |
| Sedlčany | town | 49.6582 | 14.4255 |
| Semily | town | 50.6022 | 15.3353 |
| Sezemice | town | 50.0663 | 15.8526 |
| Sezimovo Ústí | town | 49.3854 | 14.6844 |
| Seč | town | 49.8473 | 15.6571 |
| Skuteč | town | 49.8434 | 15.9962 |
| Slaný | town | 50.2307 | 14.0869 |
| Slatiňany | town | 49.9213 | 15.8133 |
| Slavičín | town | 49.0890 | 17.8748 |
| Slavkov u Brna | town | 49.1536 | 16.8764 |
| Slavonice | town | 48.9975 | 15.3515 |
| Smečno | town | 50.1884 | 14.0404 |
| Smiřice | town | 50.2996 | 15.8646 |
| Smržovka | town | 50.7385 | 15.2463 |
| Soběslav | town | 49.2594 | 14.7193 |
| Sokolov | town | 50.1809 | 12.6395 |
| Solnice | town | 50.2030 | 16.2383 |
| Spálené Poříčí | town | 49.6145 | 13.6043 |
| Staré Město | town | 49.0757 | 17.4392 |
| Staré Město | town | 50.1617 | 16.9473 |
| Starý Plzenec | town | 49.6979 | 13.4736 |
| Staňkov | town | 49.5537 | 13.0697 |
| Stochov | town | 50.1481 | 13.9629 |
| Stod | town | 49.6391 | 13.1647 |
| Strakonice | town | 49.2613 | 13.9025 |
| Strmilov | town | 49.1591 | 15.2014 |
| Stráž nad Nežárkou | town | 49.0697 | 14.9055 |
| Stráž pod Ralskem | town | 50.7030 | 14.8010 |
| Strážnice | town | 48.9019 | 17.3144 |
| Strážov | town | 49.3035 | 13.2483 |
| Studénka | town | 49.7137 | 18.0611 |
| Stříbro | town | 49.7530 | 13.0049 |
| Suchdol nad Lužnicí | town | 48.8881 | 14.8747 |
| Sušice | town | 49.2314 | 13.5204 |
| Svitavy | town | 49.7562 | 16.4689 |
| Svoboda nad Úpou | town | 50.6262 | 15.8164 |
| Svratka | town | 49.7111 | 16.0316 |
| Světlá nad Sázavou | town | 49.6680 | 15.4039 |
| Sázava | town | 49.8718 | 14.8967 |
| Tachov | town | 49.7955 | 12.6331 |
| Tanvald | town | 50.7380 | 15.3038 |
| Telč | town | 49.1848 | 15.4525 |
| Teplice | town | 50.6407 | 13.8245 |
| Teplice nad Metují | town | 50.5939 | 16.1708 |
| Teplá | town | 49.9821 | 12.8633 |
| Terezín | town | 50.5107 | 14.1497 |
| Tišnov | town | 49.3488 | 16.4245 |
| Toužim | town | 50.0608 | 12.9850 |
| Tovačov | town | 49.4305 | 17.2881 |
| Trhové Sviny | town | 48.8426 | 14.6392 |
| Trhový Štěpánov | town | 49.7117 | 15.0135 |
| Trutnov | town | 50.5608 | 15.9129 |
| Turnov | town | 50.5874 | 15.1574 |
| Tábor | town | 49.4141 | 14.6587 |
| Týn nad Vltavou | town | 49.2234 | 14.4211 |
| Týnec nad Labem | town | 50.0419 | 15.3581 |
| Týnec nad Sázavou | town | 49.8335 | 14.5899 |
| Týniště nad Orlicí | town | 50.1514 | 16.0777 |
| Třebechovice pod Orebem | town | 50.2008 | 15.9931 |
| Třebenice | town | 50.4763 | 13.9901 |
| Třeboň | town | 49.0040 | 14.7714 |
| Třebíč | town | 49.2159 | 15.8811 |
| Třemošnice | town | 49.8693 | 15.5804 |
| Třemošná | town | 49.8167 | 13.3952 |
| Třešť | town | 49.2912 | 15.4830 |
| Třinec | town | 49.6779 | 18.6712 |
| Uherské Hradiště | town | 49.0681 | 17.4664 |
| Uherský Brod | town | 49.0253 | 17.6464 |
| Uherský Ostroh | town | 48.9856 | 17.3898 |
| Uhlířské Janovice | town | 49.8808 | 15.0645 |
| Unhošť | town | 50.0850 | 14.1319 |
| Uničov | town | 49.7712 | 17.1214 |
| Valašské Klobouky | town | 49.1409 | 18.0076 |
| Valašské Meziříčí | town | 49.4716 | 17.9716 |
| Valtice | town | 48.7413 | 16.7558 |
| Vamberk | town | 50.1179 | 16.2904 |
| Varnsdorf | town | 50.9124 | 14.6194 |
| Vejprty | town | 50.4923 | 13.0321 |
| Velešín | town | 48.8293 | 14.4635 |
| Velká Bystřice | town | 49.5948 | 17.3654 |
| Velká Bíteš | town | 49.2884 | 16.2271 |
| Velká nad Veličkou | town | 48.8809 | 17.5204 |
| Velké Bílovice | town | 48.8494 | 16.8921 |
| Velké Meziříčí | town | 49.3555 | 16.0121 |
| Velké Opatovice | town | 49.6126 | 16.6794 |
| Velké Pavlovice | town | 48.9044 | 16.8165 |
| Veltrusy | town | 50.2711 | 14.3277 |
| Velvary | town | 50.2819 | 14.2362 |
| Veselí nad Lužnicí | town | 49.1867 | 14.6989 |
| Veselí nad Moravou | town | 48.9541 | 17.3790 |
| Veverská Bítýška | town | 49.2756 | 16.4370 |
| Vidnava | town | 50.3724 | 17.1861 |
| Vimperk | town | 49.0527 | 13.7742 |
| Vizovice | town | 49.2231 | 17.8545 |
| Vlachovo Březí | town | 49.0818 | 13.9588 |
| Vlašim | town | 49.7066 | 14.8987 |
| Vodňany | town | 49.1479 | 14.1755 |
| Volary | town | 48.9096 | 13.8884 |
| Volyně | town | 49.1664 | 13.8867 |
| Votice | town | 49.6404 | 14.6380 |
| Vracov | town | 48.9739 | 17.2121 |
| Vratimov | town | 49.7698 | 18.3102 |
| Vrbno pod Pradědem | town | 50.1210 | 17.3832 |
| Vrchlabí | town | 50.6272 | 15.6096 |
| Vsetín | town | 49.3390 | 17.9962 |
| Vysoké Mýto | town | 49.9535 | 16.1617 |
| Vysoké nad Jizerou | town | 50.6858 | 15.4015 |
| Vyškov | town | 49.2778 | 16.9994 |
| Vyšší Brod | town | 48.6154 | 14.3120 |
| Vítkov | town | 49.7758 | 17.7518 |
| Větřní | town | 48.7743 | 14.2862 |
| Všeruby | town | 49.8418 | 13.2292 |
| Zawidów | town | 51.0258 | 15.0610 |
| Zbiroh | town | 49.8592 | 13.7712 |
| Zbýšov | town | 49.1552 | 16.3495 |
| Zdice | town | 49.9119 | 13.9780 |
| Zlaté Hory | town | 50.2638 | 17.3954 |
| Zliv | town | 49.0663 | 14.3661 |
| Znojmo | town | 48.8554 | 16.0490 |
| Zruč nad Sázavou | town | 49.7403 | 15.1061 |
| Zubří | town | 49.4661 | 18.0923 |
| Zábřeh | town | 49.8829 | 16.8725 |
| Zásmuky | town | 49.9545 | 15.0302 |
| Złoty Stok | town | 50.4429 | 16.8747 |
| Újezd u Brna | town | 49.1043 | 16.7574 |
| Úpice | town | 50.5125 | 16.0154 |
| Úsov | town | 49.7983 | 17.0105 |
| Ústí nad Orlicí | town | 49.9738 | 16.3942 |
| Úterý | town | 49.9400 | 13.0038 |
| Úvaly | town | 50.0740 | 14.7305 |
| Úštěk | town | 50.5847 | 14.3433 |
| Čelákovice | town | 50.1608 | 14.7500 |
| Černovice | town | 49.3726 | 14.9600 |
| Černošice | town | 49.9570 | 14.3193 |
| Černošín | town | 49.8162 | 12.8838 |
| Červená Voda | town | 50.0403 | 16.7429 |
| Červená Řečice | town | 49.5116 | 15.1792 |
| Červený Kostelec | town | 50.4765 | 16.0926 |
| Česká Kamenice | town | 50.7994 | 14.4166 |
| Česká Lípa | town | 50.6865 | 14.5373 |
| Česká Skalice | town | 50.3946 | 16.0436 |
| Česká Třebová | town | 49.9022 | 16.4472 |
| Český Brod | town | 50.0740 | 14.8606 |
| Český Dub | town | 50.6607 | 14.9958 |
| Český Krumlov | town | 48.8107 | 14.3151 |
| Český Těšín | town | 49.7464 | 18.6261 |
| Čáslav | town | 49.9109 | 15.3913 |
| Řevnice | town | 49.9143 | 14.2361 |
| Říčany | town | 49.9919 | 14.6542 |
| Šenov | town | 49.7932 | 18.3756 |
| Šlapanice | town | 49.1689 | 16.7273 |
| Šluknov | town | 51.0032 | 14.4530 |
| Špindlerův Mlýn | town | 50.7256 | 15.6068 |
| Šternberk | town | 49.7307 | 17.2989 |
| Štramberk | town | 49.5912 | 18.1170 |
| Štěpánov | town | 49.6850 | 17.2169 |
| Štětí | town | 50.4529 | 14.3747 |
| Šumperk | town | 49.9656 | 16.9706 |
| Švihov | town | 49.4814 | 13.2838 |
| Žacléř | town | 50.6586 | 15.9078 |
| Žamberk | town | 50.0871 | 16.4651 |
| Žatec | town | 50.3274 | 13.5459 |
| Ždánice | town | 49.0673 | 17.0275 |
| Ždírec nad Doubravou | town | 49.6964 | 15.8133 |
| Železná Ruda | town | 49.1374 | 13.2350 |
| Železný Brod | town | 50.6431 | 15.2540 |
| Židlochovice | town | 49.0380 | 16.6172 |
| Žirovnice | town | 49.2532 | 15.1882 |
| Žulová | town | 50.3093 | 17.0982 |
| Žďár nad Sázavou | town | 49.5629 | 15.9392 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
