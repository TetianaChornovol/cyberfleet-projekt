1. Eesmärk ja ulatus
Käesolev dokument kirjeldab NordicTech OÜ projekti „CyberFleet 2026“ virtuaalse klientseadmete pargi arhitektuuri. Dokument keskendub taristu topoloogiale, kolmele võrgutsoonile, IP-aadresside plaanile, kaheksa konteineri rollidele ning võrkudevahelise ligipääsu põhimõtetele.
Keskkond ehitatakse ühe Docker Compose’i konfiguratsiooni abil. Taristu koosneb kaheksast eri rolliga konteinerist, mis kasutavad nelja Linuxi operatsioonisüsteemi: Ubuntu 24.04, Debian 12, Rocky Linux 9 ja Alpine Linux. Keskne haldussõlm hq-controller ühendatakse kõigi kolme võrgutsooniga, et võimaldada Ansible’i kaudu hallatavate seadmete administreerimist.
See dokument on projekti arhitektuuri- ja võrgudokument. Ansible’i playbook’ide detailne kirjeldus, Osquery päringud, kasutajaprofiilide seadistus, varunduse käsud ning intsidentide käsitlemise protseduurid kuuluvad vastavalt tehnilisse spetsifikatsiooni ja administraatori käsiraamatusse.

2. Võrgu- ja süsteemitopoloogia
Taristu on jaotatud kolmeks loogiliseks võrgutsooniks. Tsoonid toimivad VLAN-ide analoogina ning eraldavad haldusfunktsioonid ettevõtte tööjaamadest ja piiratud usaldustasemega IoT-/kioskiseadmetest.
Joonisel on näidatud sihtarhitektuur: hq-controller on ühendatud kõigi tsoonidega; ülejäänud konteinerid kuuluvad ainult oma rollile vastavasse võrku.

 
2.1. Haldustsoon – mgmt_net
Alamvõrk 172.30.10.0/24 on ette nähtud keskseks halduseks ja varundamiseks. Selles tsoonis paiknevad hq-controller ning backup-vault. Hq-controller on haldusliides teiste tsoonide seadmeteni; backup-vault säilitab klientseadmetest saadetud krüpteeritud varukoopiaid.
2.2. Kontoritsoon – corp_net
Alamvõrk 172.30.20.0/24 sisaldab ettevõtte tööjaamu ja sisemist ärirakenduse serverit. Ws-dev-01 on arendaja tööjaam, ws-fin-01 raamatupidaja tööjaam ning srv-app-01 Rocky Linuxil põhinev sisemine server. Finantsandmete ja lähtekoodi kaitseks ei tohi piiratud tsooni seadmetel olla neile süsteemidele otsest ligipääsu.
2.3. Piiratud tsoon – dmz_iot
Alamvõrk 172.30.30.0/24 sisaldab avaliku kasutusega infokioskit ning IoT-seadmeid. Kiosk-lobby on piiratud kasutajaprofiiliga Debian 12 süsteem. Iot-sensor-1 on Alpine Linuxil töötav tehaseanduri simulaator ning iot-cam-1 Debian 12 Slimil põhinev IP-kaamera simulaator. Tsooni seadmeid käsitletakse madalama usaldustasemega kui kontori- ja haldussüsteeme.
2.4. Tsoonidevahelise liikluse põhimõte
Tsoonide eraldamise eesmärk on takistada IoT-seadmete ja avaliku kioski otsest ligipääsu ettevõtte tööjaamadele ning haldus- ja varundustaristule. Hq-controller on erand, sest see peab saama algatada hallatavate seadmetega vajalikud haldusühendused. Erand ei tähenda, et dmz_iot seadmetele antakse üldine ligipääs mgmt_net või corp_net võrgule.
Oluline rakendusnõue: Docker bridge-võrkude loomine ja konteinerite ühendamine eri alamvõrkudega loob loogilise segmenteerimise, kuid ei asenda iseenesest tulemüürireegleid ega tõenda täielikku võrkudevahelist isolatsiooni. Soovitud Zero Trust käitumise saavutamiseks tuleb rakendada ja testida liikluse filtreerimise reeglid. Käesolevas dokumendis kirjeldatud reeglid on arhitektuurne sihtpoliitika; nende tegelik jõustatus tuleb kinnitada docker-compose.yml ja hosti tulemüüri seadistuste põhjal.


 3. IP-aadresside plaan
Kõigile konteineritele määratakse püsivad aadressid vastavalt nende võrgutsoonile. Hq-controlleril on igas kolmes võrgus oma aadress, et keskne halduskomponent saaks suhelda kõigi segmentidega.

| Konteiner     | IP-aadress   | Võrgutsoon | Roll                           |
| ------------- | ------------ | ---------- | ------------------------------ |
| hq-controller | 172.30.10.10 | mgmt_net   | Keskne halduskontroller        |
| hq-controller | 172.30.20.10 | corp_net   | Haldusühendus kontoritsooni    |
| hq-controller | 172.30.30.10 | dmz_iot    | Haldusühendus piiratud tsooni  |
| backup-vault  | 172.30.10.20 | mgmt_net   | Krüpteeritud varunduste hoidla |
| ws-dev-01     | 172.30.20.20 | corp_net   | Arendaja tööjaam               |
| ws-fin-01     | 172.30.20.30 | corp_net   | Raamatupidaja tööjaam          |
| srv-app-01    | 172.30.20.40 | corp_net   | Sisemine ärirakendusserver     |
| iot-sensor-1  | 172.30.30.20 | dmz_iot    | Tehaseandur                    |
| iot-cam-1     | 172.30.30.30 | dmz_iot    | IP-kaamera simulaator          |
| kiosk-lobby   | 172.30.30.40 | dmz_iot    | Avalik infokiosk               |


 4. Seadmepargi komponendid
Virtuaalne seadmepark koosneb kaheksast konteinerist. Iga konteineri roll on määratud vastavalt ettevõtte töövajadusele ja projekti nõuetele.
| Nr | Seade         | Operatsioonisüsteem | Võrk / IP                         | Funktsioon ja arhitektuurne roll                                                                                                       |
| -- | ------------- | ------------------- | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| 1  | hq-controller | Ubuntu 24.04        | Kõik tsoonid, .10 igas alamvõrgus | Juhtsõlm. Käitab Ansible’it, hoiab halduse SSH-võtmeid ning majutab Nginxi veebiliidest CMDB ja turvaseire armatuurlauale (port 8080). |
| 2  | backup-vault  | Debian 12           | mgmt_net, 172.30.10.20            | Eraldi varundusserver, kuhu salvestatakse klientseadmete krüpteeritud varukoopiad.                                                     |
| 3  | ws-dev-01     | Ubuntu 24.04        | corp_net, 172.30.20.20            | Arendaja tööjaam. Projektis kasutatakse arendustööriistu ning lähtekoodi, mida tuleb varundada.                                        |
| 4  | ws-fin-01     | Ubuntu 24.04        | corp_net, 172.30.20.30            | Raamatupidaja tööjaam. Hoiab tundlikke finantsdokumente ning vajab ranget ligipääsu- ja varunduskaitset.                               |
| 5  | srv-app-01    | Rocky Linux 9       | corp_net, 172.30.20.40            | Red Hat Enterprise Linuxi perekonda kuuluv sisemine server, mis esindab siseveebi ja ärirakendust.                                     |
| 6  | kiosk-lobby   | Debian 12           | dmz_iot, 172.30.30.40             | Fuajee kliendikiosk. Kasutab lukustatud kasutajaprofiili; sudo ei ole lubatud ning võrguühendused peavad olema piiratud.               |
| 7  | iot-sensor-1  | Alpine Linux        | dmz_iot, 172.30.30.20             | Tehaseanduri simulaator. Genereerib iga minuti järel temperatuurinäite logifaili `/var/log/sensor.log`.                                |
| 8  | iot-cam-1     | Debian 12 Slim      | dmz_iot, 172.30.30.30             | IP-valvekaamera simulaator. Algne nõrgem konfiguratsioon on mõeldud keskhalduse abil turvamiseks.                                      |

 4.1. Keskne haldussõlm
Hq-controller on arhitektuuri ainus komponent, mis on ühendatud kõigi kolme võrgutsooniga. See võimaldab hallata seitset ülejäänud sõlme tsentraalselt. Haldussõlme kaudu käivitatakse Ansible’i toimingud, kogutakse süsteemiinfot ning esitatakse CMDB ja turvaseire tulemused Nginxi veebiliideses. Kuna kontrolleril on ligipääs kõigile tsoonidele, tuleb selle SSH-võtmeid, kasutajakontosid ja teenuseid kaitsta eriti rangelt.

4.2. Tundlikud varad
Arhitektuuris on erilise kaitsevajadusega varad raamatupidaja tööjaamas paiknevad finantsdokumendid, arendaja tööjaama lähtekood, sisemise ärirakenduse konfiguratsioon ning backup-vault serveris hoitavad varukoopiad. Halduskontroller on samuti kriitiline vara, sest selle kompromiteerimine võib mõjutada kogu seadmeparki.

5. Zero Trust segmenteerimise reeglid
CyberFleet 2026 kasutab Zero Trust põhimõtet, mille kohaselt ei usaldata seadet automaatselt ainult selle võrku kuulumise tõttu. Ligipääs sõltub seadme rollist ja selle funktsionaalsest vajadusest.
Võrgusegmentimine põhineb Docker Compose'is määratletud kolmel eraldi bridge-võrgul: mgmt_net, corp_net ja dmz_iot. Iga seade kuulub ainult talle määratud võrku, välja arvatud hq-controller, mis on ühendatud kõigi kolme võrguga.
Docker rakendab eri bridge-võrkude vahel automaatse liikluse isolatsiooni. Seetõttu puudub seadmetel vaikimisi otsene ühendus teiste võrgusegmentide seadmetega.
| Lähtekoht        | Sihtkoht     | Ligipääsupoliitika      |
| ---------------- | ------------ | ----------------------- |
| dmz_iot seadmed  | corp_net     | Otsene ühendus keelatud |
| dmz_iot seadmed  | mgmt_net     | Otsene ühendus keelatud |
| hq-controller    | corp_net     | Otsene ühendus keelatud |
| hq-controller    | dmz_iot      | Lubatud haldusühendused |
| hq-controller    | backup-vault | Lubatud haldusühendused |
| corp_net seadmed | mgmt_net     | Lubatud haldusühendused |

Hq-controller on arhitektuurne erand, kuna keskhaldus vajab ligipääsu kõigile hallatavatele võrgusegmentidele. See ei tähenda, et seade toimib üldise marsruuterina teiste võrkude vahel.

 5.2. Arhitektuuri piirangud
Praegusel võrgulahendusel on järgmised piirangud:
•	Sama Docker'i võrgusegmendi seadmed saavad omavahel suhelda, kuna võrgusisene liiklus ei ole täiendavalt piiratud.
•	SSH-ühendused hallatavatele sõlmedele ei ole praegu piiratud ainult hq-controller lähteaadressiga.
•	dmz_iot võrgul on Docker'i NAT-i kaudu internetiühendus.
•	hq-controller on keskne usalduspunkt ning selle kompromiteerimine võib mõjutada kõiki võrgusegmente.
Täiendava kaitse saavutamiseks on ette nähtud SSH-ligipääsu piiramine haldussõlmega, dmz_iot välisühenduste piiramine ning vajaduse korral võrgusisese liikluse filtreerimine.
Need meetmed on arhitektuuri edasiarenduse eesmärgid, mitte kõik juba rakendatud turvafunktsioonid.

5.3. Segmenteerimise kontroll
Arhitektuuri võrguisolatsiooni kontrollimiseks tuleb tagada järgmised tingimused:
•	dmz_iot seade ei saa luua otsest ühendust ws-fin-01 seadmega.
•	dmz_iot seade ei saa luua otsest ühendust backup-vault hoidlaga.
•	hq-controller saab luua haldusühendusi kõigi seitsme hallatava sõlmega.
•	Erinevate võrgusegmentide vahel puudub otsene ühendus, välja arvatud arhitektuuris määratletud haldusühendused.
Praegune võrguisolatsioon põhineb Docker'i automaatsetel bridge-võrkude reeglitel. Täiendavad liiklusfiltreerimise meetmed tuleb rakendada ja testida eraldi.

6. Arhitektuuri sõltuvused ja piirid
Arhitektuur tugineb Docker Compose’ile, mis määratleb konteinerid, nende võrgud ja püsivad köited. Haldussõlm sõltub SSH-võtmete korrektsest levitamisest ja Ansible’i inventari ajakohasusest. Varunduse toimimine sõltub backup-vault kättesaadavusest ning krüpteeritud varukoopiate edukast edastamisest.
Lahenduse tegelik turvatase sõltub sellest, kas kirjeldatud võrgureeglid, kasutajaprofiilid, SSH-poliitika ja seirekontrollid on konfiguratsioonis rakendatud ning testidega tõendatud.
7. Kokkuvõte
CyberFleet 2026 virtuaalne seadmepark koosneb kaheksast konteinerist ja kolmest võrgutsoonist. Mgmt_net koondab keskse halduse ja varundamise, corp_net ettevõtte tööjaamad ning sisemise serveri, dmz_iot aga piiratud usaldustasemega kioski ja IoT-seadmed. Hq-controller on ühendatud kõigi tsoonidega, et võimaldada tsentraalset administreerimist.

Arhitektuuri turvamudel põhineb vähima vajaliku ligipääsu põhimõttel: dmz_iot seadmetel ei ole otsest ligipääsu ettevõtte sisevõrku ega haldustsooni, samal ajal kui hq-controllerile lubatakse üksnes halduseks vajalikud ühendused. Selle põhimõtte tegelik jõustamine eeldab selgesõnalisi tulemüüri- ja liiklusfiltreerimise reegleid ning nende kontrollimist praktiliste ühendustestidega.

