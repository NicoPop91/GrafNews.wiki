# HowTo: Datenbank und GraphQLServer starten
## Vorraussetzungen
### Docker
Um unsere Anwendung unabhängiger von der jeweiligen zugrunde liegenden Hard- und Software lauffähig zu halten, haben wir uns für Docker als Virtualisierungstechnologie auf Anwendungsebene entschieden. Des Weiteren ist dadurch ein einfaches Setup möglich.

#### Hinweis zu docker-compose auf dem Raspberry Pie
Wie sich im Laufe unseres Projektes herausgestellt hat, enthält die von uns genutzte Dockerversion für einen Raspberry 3 Model B standardmäßig keine Unterstützung für docker-compose. 
Ein potenzieller Fix zur Installation des fehlenden Docker Compose ist hier zu finden: [How to get docker-compose (fig) up and running on Raspberry Pi 2](https://gist.github.com/oysteinjakobsen/e59cdd38a688ee8a418a)

oder unter folgendem Link: [Getting docker-compose on Raspberry Pi (ARM) the easy way (updated)](https://www.berthon.eu/2017/getting-docker-compose-on-raspberry-pi-arm-the-easy-way)

## Starten der Anwendung
Wenn das Githubverzeichnis local vorliegt und Docker auf dem Zielsystem installiert ist, öffnen Sie ein Commandlinefenster im entsprechenden Ordner. Mit folgendem Befehl downloaden sie alle notwendigen Dockerimages und bauen den Container für die Anwendung.

`docker-compose build`

Führen sie danach folgenden Befehl aus, um die Datenbank und den GraphQL Server zu starten

`docker-compose up`

So sollte es dann etwa aussehen: [Dockerlog](https://onedrive.live.com/embed?cid=B401CEF594579341&resid=B401CEF594579341%21111339&authkey=ABpFBjvMdICbyVM)

Nun sollten die Datenbank und der GraphQL Server gestartet sein.
Der GraphQL Server ist nun unter der folgender Adresse erreichbar:
> localhost:4000/graphql

![GraphiQL Playground](https://kujxqq.by.files.1drv.com/y4mpIb83UeuTC2iibqUr3IKGg8Fobgo_3uOK8KhzRbNot4RH_1-OyIpCUjc0YJ5HX94HnWEeFfCQxEiTITjdzSByyczjqDuwgRVrJbKB3AvdFogOxDMYq48Z1U9f39gUXrhzMkP2Pt45FE48orzJ_BlJTli6-ZhmymlefgV4TGb30JQ2VV4CjORDkFXVOe988fjvSmABQUSVNjPdHxKhBjVTg?width=3200&height=1700&cropmode=none)
Ein `GET` an diese Adresse öffnet dieses Entwicklertool zum Testen des GraphQL Schemas.

Die Datenbank ist über ein anderes Tool (MongoClient bzw. NoSqlClient) erreichbar.
Die grafische Oberfläche, bereitgestellt durch den NoSqlClient, ist unter der Url
> localhost:3000

zu finden.

![NoSqlClient Startseite](https://9p6dua.by.files.1drv.com/y4mkXKkiQllhXK89CHP6unI5k0iKE_6WqtpYcOTQvrAFxtQpeWzlrxEhGLL85M9DnUKoWZnaoP3vPUwndav9Gf2B6jOqjzSwyn0VYnbEGZhD0THRMYwiCWHPPZzA6cchbePFmY2nrwrI4C96imc0OSgkrRYHjZaVYPDbsBDwzeinZqNiKau3_xkp6yd70DTTxMVndrCG5tQ5gTbkkG3lX9woQ?width=3200&height=1700&cropmode=none)

Angekommen auf der grafischen Oberfläche kann man die Url der Datenbank
> mongodb://db:27017/MyDatabase

eingeben und den Datenbestand an Artikeln verwalten.

![NoSql Client Add Connection Screen](https://kujsqq.by.files.1drv.com/y4mWzLhZXib0N2GLWqGviN3h2X0TTUmG975f4oiojEr7eK48lDKIM5maEvbbnaesLWuunB_PuX8O0hbIQEGWIka6pvcMlczKEcvq-li_wtfWoLt2i3i5Wdy30y9GLIrJrU5svt8BSVCjDuVD8zrW5cnbs4IAFdB0RiyDEgE0u-DLpjpvfiYRIIIJRUakFfC5I1IbsN52vU7UYEL88ZECF6XGA?width=3200&height=1538&cropmode=none)
Bildschirm zur Eingabe der Datenbankurl

![Startseite, wenn man mit der Datenbank verbunden ist](https://lrpwia.by.files.1drv.com/y4mbL86uXM-GSlCKWs69zrySuBbmiN7vGSgT594qPxOLXuhtGcAyDBljFezsDaxvwFnj-7bmYK6m5rlOuCPY0QbSEcLp8v8cXq4qrJIi5zSHofOiovmPVIb3fQCv5L5ORbPK-JeDE2TX0lV1aF3IH5S5AQgbOhpDkOXVrqrphjZJAYHqLS-8Ppsi-RHLn0QDg-5tNmH5kF6zbF2-OlVbesbqA?width=3200&height=1538&cropmode=none)
Startseite der grafischen Oberfläche, wenn eine Verbindung zur Datenbank etabliert ist.

![Grafische Oberfläche zum Absenden von Datenbankanfragen](https://zxhnca.by.files.1drv.com/y4m63Hq5Kbj0BkynivTXFWMK43auXG1nRu7iPbex6RkfPE8Ec8-aiK8vMC_axZX2z51lWV9-m0wA3QaLDDSc9XTnokE6JG3ZJhbq2x8ZpPWefazLNSf15OQxpWaNnRU79nmH5f0xlzg6x2Y8okglijU1JirfVLgGz3PU4yNv4TBc27AS6sbc8s3aLSw4Rdn2TUJK5yso2NA8fwJwsVupNIZDg?width=3200&height=1538&cropmode=none)
Grafische Oberfläche zum Absenden von Datenbankanfragen

## Beenden der Anwendung
Durch das Drücken von `Strg+C` im geöffneten Konsolenfenster wird Datenbank gestoppt und der GraphQL Server beendet.
Der Datenbestand der Datenbank bleibt erhalten, d.h. bisherige Artikel sind beim nächsten Start in der Datenbank wieder verfügbar. 

## Deinstallieren der Anwendung
Mit dem folgenden Befehl lässt sich die Anwendung wieder rückstandslos entfernen.

`docker-compose down`

## Sonstiges
Neue Artikel werden aktuell im Abstand von 13 Minuten geladen.

