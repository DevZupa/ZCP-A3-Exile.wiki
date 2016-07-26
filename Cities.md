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

##Other cities

Execute the following code server or client side. It will put the names in the corresponding RPT.

```sqf
_loc = nearestLocations [position player, ["NameVillage","NameCity","NameCityCapital"], 55000];
_all='';  { _all = _all + ',' + (text _x);}count _loc; 
diag_log text _all;
```