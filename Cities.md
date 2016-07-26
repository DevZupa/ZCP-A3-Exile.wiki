A list of the main maps there actual city names to use for the black or white lists. OR NONE to be totaly random

* [Tanoa](#tanoa)
* [Altis](#altis)
* [Stratis](#stratis)
* [Chernarus](#chernarus)
* [Namalsk](#namalsk)
* [Panthera](#panthera)

##Tanoa

* Momea
* Pénélo
* La Rochelle
* Nasua
* Savu
* Ipota
* Ovau
* Saint-Paul
* Galili
* Imone
* Buawa
* Tanouka
* Blue Pearl industrial port
* Petit Nicolet
* Vagalala
* Nicolet
* Ba
* Oua-Oué
* Lakatoro
* Saint-Julien
* Vatukoulo
* Georgetown
* Nandai
* Lami
* Lifou
* Luganville
* Lobaka
* Ouméré
* Regina
* Kotomo
* Belfort
* Harcourt
* Lösi
* Sosovu
* La Foa
* Nani
* Tuvanaka
* Saioko
* Doodstil
* Moddergat
* Leqa
* Rautake
* Savaka
* Balavu
* Tobakoro
* Muaceba
* Port-Boisé
* Katkoula
* Blerick
* Namuvaka
* Bua Bua
* Lijnhaven
* Tavu
* Laikoro
* Rereki
* Taga
* Cerebu
* Yanukka
* Lailai
* Koumac

##Altis

* Ifestiona
* Koroni
* Athira
* Galati
* Gravia
* Orino
* Frini
* Lakka
* Abdera
* Stavros
* Syrta
* Telos
* Agios Dionysios
* Agia Triada
* Alikampos
* Neochori
* Anthrakia
* Katalaki
* Kalithea
* Poliakko
* Kore
* Topolia
* Charkia
* Rodopoli
* Therisa
* Agios Petros
* Pyrgos
* Zaros
* Nifi
* Negades
* Oreokastro
* Paros
* Agios Konstantinos
* Dorida
* Kalochori
* Ekali
* Aggelochori
* Chalkeia
* Panochori
* Ioannina
* Kavala
* Neri
* Delfinaki
* Panagia
* Sofia
* Feres
* Selakano
* Molos

##Stratis

* Camp Rogain
* Air Station Mike-26
* Kamino Firing Range
* Agia Marina
* Camp Maxwell
* Stratis Air Base
* Camp Tempest
* Girna

##Chernarus

* Pogorevka
* Sosnovka
* Pustoshka
* Rogovo
* Myshkino
* Zelenogorsk
* Pulkovo
* Drozhino
* Vybor
* Kozlovka
* Kabanino
* Stary Sobor
* Bor
* Vyshnoye
* Nadezhdino
* Lopatino
* Pavlovo
* Novy Sobor
* Grishino
* Komarovo
* Mogilevka
* Balota
* Kamenka
* Guglovo
* Chernogorsk
* Prigorodki
* Petrovka
* Shakhovka
* Pusta
* Gorka
* Staroye
* Gvozdno
* Polana
* Dubrovka
* Dolina
* Msta
* Elektrozavodsk
* Orlovets
* Berezino
* Kamyshovo
* Nizhnoye
* Krasnostav
* Tulga
* Khelm
* Solnichniy
* Olsha

##Namalsk

* Vorkuta
* Vorkuta Outskirts
* Jalovisko
* Old Yard
* Nemsk
* Alakit
* Sebjan Field Airport
* Sebjan Chemical Factory
* Sebjan Dam
* Nemsk Factory
* Sebjan
* Old Hospital
* Lubjansk
* Tara Harbor
* Tara Railway Station
* Sebjan Warehouse
* Sebjan Mine
* Object A1
* Norinsk
* Object A2
* Old Sawmill
* Brensk Railway Station
* Brensk

##Panthera

* Porto Pyano
* Citta Rubina
* Tarvisio
* Kobarid
* Eli
* Maribu
* Saval
* Melara
* Zalia
* Banak
* Borovo
* Bazovica
* Rontus
* Arnoldstein
* Arapovo
* Bubinela
* Vatra
* Jesenice
* Koroska Bela
* Bled
* Radovljica
* Porto Ritmo
* Visitor's Center
* Diego's Farm
* Workers Village
* Old Village (Ruins)

##Other cities

Execute the following code server or client side. It will put the names in the corresponding RPT.

```sqf
_loc = nearestLocations [position player, ["NameVillage","NameCity","NameCityCapital"], 55000];
_all='';  { _all = _all + ',' + (text _x);}count _loc; 
diag_log text _all;
```