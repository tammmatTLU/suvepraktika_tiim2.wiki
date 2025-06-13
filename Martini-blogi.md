## Esmaspäev - 09.06.2025
Täna oli praktikasse sissejuhatav päev, mis algas loenguga praktika korralduse kohta ja lisaks toimus ka loeng SCRUM raamistiku kohta, mis mõlemad aitasid meil meeskonnana ja mul meeskonnaliikmena paremini aru saada, kuidas hakkavad siin asjad järgmised kaks nädalat kulgema. Võtsime kasutusele Jira backlog-i loomiseks ja veetsime suure osa esmaspäevast Jira-t täites kasutajalugudega ja üldisemate taskidega. Kustutasime oma vana andmebaasi, mis oli loodud Hi-Fi prototüübi testimiseks ja alustasime suvepraktika projekti püstipanekuga. Meie meeskonnle tuli õnneks appi härra Peter, kes saab näidata meile, kuidas backendi tegemine PHP-s käib. Samuti tutvustas ta meile Docker-it, mida ta aitab meil rakendada meie projektis, et meil oleks lihtsam tööd teha. Tegime symfony-ga backendile php frameworki valmis, et homme oleks alustades see juba olemas. Samuti päeva jooksul arutasime Peteriga ja õppejõud Jaagupiga meie projekti arendusest ning tegime andmebaasi mudelile paar muudatust. Üldiselt sai pilt eesolevast arendusest selgemaks.

## Teisipäev - 10.06.2025
Päeva alguses tutvusin ma Symfony dokumentatsiooniga ja lugesin täpsemalt routingu, URL-ide genereerimise ja controllerite kohta. Mulle määrasime backendi meeskonnana ülesande implementeerida algeline API, nii et hakkasin sellega tegelema. Õnneks OOP kursusel tehtud backend Javas järgis ülesehituselt sarnaseid reegleid nagu php backend, siis failistruktuuri suhtes oli palju tuttavat - samamoodi controllerid, entityd, routerid ja repositoryd. Peter tegeles terve päeva Dockeri püstipanemisega ja selgitas mulle, kuidas see kogu asi töötab. Siis kui mõned routerid ja controllerid olin paika pannud ja töötasid, tegi Armin API dokumentatsiooni minu tehtud API otspunktide kohta (../api/docs). 
Samal ajal kui API implementeerimisega tegelesin, genereeris Armin migratsioonid ja lõi uue andmebaasi MariaDB-s.
Üldiselt jäin tänase päeva progressiga rahule, kuna sain palju uusi teadmisi nii php, symfony kui ka dockeri kohta.

## Kolmapäev - 11.06.2025
Täna ma arendustöös ei osalenud, kuna olin isiklikel põhjustel eemal. Küll aga vaatasin üle kõik päevalõpuks tehtud commitid ülejäänud meeskonna poolt ja uurisin neilt, et mida nad targemaks said pärast kliendiga suhtlemist. Docker on nüüd püsti ja edaspidine arendustöö on mugavam. Samuti andsid nad mulle ülevaate sellest, mis veel tehtud sai ja mis ootab meid ees homme.

## Neljapäev - 12.06.2025
Hommikul jooksutasin ka mina enda arvutis esmakordselt dockeris meie projekti. Hakkasime tegelema testandmete genereerimisega ja alguses tekkis selline olukord, kus igal kirjel oli 2 id-d (nt room_id_id), kuid lõuna paiku sai see probleem lahendatud. Pärast seda suhtlesime frontendi poistega ja küsisime neilt, et milliseid andmeid oleks kõige kiiremini vaja andmebaasist kätte saada, et neid frontendis kuvada olemasolevate lehtedega testimiseks. Palju läks aega raisku dockeri jamadega ja ma möllasin kokku mingi 4 tundi probleemidega, mis ei lasknud mul isiklikus arvutis dockerit käimagi saada. Tegime algsed custom repo päringuid nagu getById kasutajatele, et authentication-i osaga saaks edasi liikuda.

## Reede - 13.06.2025
Täna hilinesin arendusele u. 3h ja enesetunne on selle koha pealt halb, kuna oleksin võinud täna arendusse rohkem panustada. Kui kooli jõudsin, siis aitasin Peteril backendis autentimiseks vajalikke muudatusi sisse viia - lõin uue tabeli Token (mille sidusin User kasutajaga, millega saab rakendus checkida lehtede vahel liikumisel, kas kasutajal on valid token olemas ehk nad on sisse logitud või mitte). Samuti kirjutasin tokeni genereerimiseks vajaliku faili, mida Peter autentimise controlleris rakendas.

## Esmaspäev - 16.06.2025

## Teisipäev - 17.06.2025

## Kolmapäev - 18.06.2025

## Neljapäev - 19.06.2025

## Reede ja reflekteeriv kokkuvõte - 20.06.2025