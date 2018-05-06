# GraphQL Abfragen erklärt
## Grundlagen
Ein Query beschreibt die Daten, die man von einem Server anfordert.
Mit Hilfe von Mutationen verändert man Daten auf der Serverseite.
Diese Unterscheidung ist notwendig, um in der Praxis Verwechselungen zu vermeiden, damit Daten nicht unbewusst verändert werden.
## Abfragen (queries)
### Praxisbeispiel in unserem Anwendungsfall
![Example GraphQL Query](https://9p6iua.by.files.1drv.com/y4m40Lvz98UFnAGzQL7aCkvpd0s3ttfRLq-mhv00G7o_5lmIViC0fFuAfYrFRPdeh8svIrdOdQ1sXIjZ0TyWepWn-efMe8s3k4bL98rzdexGx2WvmRPVBTRBsPWVa-fLp84Q9DzIpPkMiCE3mxS3mkWK295Et6PrUvZ_4HE0SmJFvamBGS8rVgFW1Yuh8KxpMo-r3VESuKURKmaUQderMSP_g?width=3200&height=1538&cropmode=none)
Das folgende ist ein Beispielquery in GraphQL, der unserem Schema entspricht. Hier werden die ersten 100 Artikel angezeigt, die nach dem `2018-05-04` nach `18:49:00.000` veröffentlicht wurden, der Kategorie `general` zugeordnet sind, die Sprache `de` deutsch besitzen, in Deutschland `de` geschrieben und nicht von einem User verfasst wurden.

Eine sog. "Resolver"-Funktion nimmt dann die Parameter dieses Querys entgegen, schickt eine Anfrage an die Datenbank und liefert das Ergebnis der Abfrage wieder zurück. GraphQL führt ihr eine weitere Abstraktionsebene ein. Anstatt eine Datenbankanfrage zu tätigen kann man beispielsweise auch direkt externe Nachrichten APIs aufrufen, diese aufbereiten und zurückgeben. In der Praxis haben wir uns gegen diese direkte Art der Abfrage entschieden, da der Nutzer so bei jedem Refresh bzw. dem neu laden der Applikation die API des Drittanbieters benutzt hätte. Oft sind nur begrenzte Abfragekontingente pro Tag verfügbar. Daher haben wir uns bewusst dafür entschieden, einen Server zentrale Abfragen an die NewsAPI in regelmäßigen Abständen schicken zu lassen und diese Daten zwischenzuspeichern. Ein weiterer Nebeneffekt ist die Möglichkeit auf dem so zur Laufzeit des Servers entstehenden Datenbestand Analysen zu fahren.

#### Aufbau eines Querys
`
query{articles(date: "2018-05-04T18:49:00.000Z", category: "general", language: "de", country: "de", publishedByUser: false) {
    id
    author
    title
    description
    url
    urlToImage
    category
    language
    country
    publishedAt
    publishedByUser
    location{
      coordinates
    }
  }
}
`

Zuerst steht optional das Schlüsselwort `query` gefolgt von geschweiften Klammern. Darin ist wiederum der Name des Querys, um die passende Resolverfunction zuzuordnen. Danach folgen in Runden Klammern die Übergabeparameter, die optional mit Komma zur besseren Übersichtlichkeit getrennt werden können. Im Anschluss folgen lediglich in geschweiften Klammern eine Beschreibung der Form der Objekte, die zurückgegeben werden sollen. Hier wird festgelegt welche Attribute bzw. Informationen die zurückgegeben Objekte enthalten sollen. Ist ein Attribut hier nicht vorhanden, ist es in der Antwort auch nicht enthalten. Dadurch ist es beispielsweise möglich bei mobilen Anwendungen zielorientiert Daten zu laden, je nach aktueller Verbindungsqualität zum Internet. 

> Potenzielle Übergabeparameter, die der Query `articles` derzeit unterstützt sind `date`, `category`, `language`, `country`, `publishedByUser`, `lat` und  `lng`.

Hinweis: die Angaben zu Latitude und Longitude sind mit einem Punkt anstatt einem Komma zu trennen.

> Mögliche Attribute der Rückgabeobjekte sind: 
* `id` Die eindeutige ID des Objektes in der Datenbank
* `author` Ein String mit dem Namen der Quelle
* `title` Der Titel des Artikels
* `description` Eine kurze Beschreibung des Artikels
* `url` Die Url zum jeweiligen Artikel
* `urlToImage` Ein Link zu einem Titelbild des Artikels
* `category` Die jeweilige Kategorie eines Artikels
* `language` Die Sprache eines Textes
* `country` Das Land in dem der Artikel veröffentlicht wurde
* `publishedAt` Das Veröffentlichungsdatum des Artikels
* `publishedByUser` Ein Boolean Wert, der die Unterscheidung zwischen von Nutzern der App erstellten Artikeln und 'echten' Artikeln der NewsAPI ermöglicht.
* `location` Der Veröffentlichungsort. Dieses Attribut ist nur bei Artikelobjekten vorhanden, die von Usern der App erstellt wurden

## Mutationen (mutations)
### Praxisbeispiel in unserem Anwendungsfall
![Beispiel einer Mutation](https://wyrhfq.by.files.1drv.com/y4mv3RO-G6yPIHYrzWlV2ljQ9c6aH3I42xlpYVNnL7w3xhjReVMNP5BWdeN7LVoR2d_Ph1JTO6lKiFzx9vvG5P7uomju7g30lwFWoVHDQy7JQmV4sPM3rk6f-ChAGmEz3GnbvAmyPoNwCT84GEZ2JTXx6AEJd_pjQuW3Es9DEQJYWjK4y3qrUGpXPS8VS8cac2X34Srn3RlRcfzpb2SpPZxpw?width=3200&height=1538&cropmode=none)

`mutation{
  addArticle(
    author:"Peter Lustig"
    title:"Baustop! Seltene Käfer müssen umgesiedelt werden"
    description:"Wollten Sie auch schon immer ein Eigenheim bauen? Dieser Käfer verhindert es."
    url: "https://de.wikipedia.org/wiki/VW_K%C3%A4fer"
    urlToImage:"https://images.unsplash.com/photo-1467744431200-ec24296954a4?ixlib=rb-0.3.5&ixid=eyJhcHBfaWQiOjEyMDd9&s=0a72d934226f960557e4e511f001becf&auto=format&fit=crop&w=1650&q=80"
    category: "general"
    language: "de"
    country: "de"
    publishedAt: "2018-05-04T18:49:00.000Z"
    publishedByUser: false
    geotype: "Point"
    lat:"50.1685464"
    lng:"8.5683281"
  ){
    id
    author
    title
    description
    url
    urlToImage
    category
    language
    country
    publishedAt
    publishedByUser
    location{
      coordinates
    }
  }
}`


In Rahmen unserer Anwendung verwenden wir Mutationen um neue Artikel hinzufügen.

#### Aufbau einer Mutation
Der Aufbau einer Mutation unterscheidet sich nur im Schlüsselwort `mutation`, das den Operationstyp angibt. Neben Queries und Mutations gibt es in GraphQL zusätzlich noch sogenannte Subscriptions.

Sidenote: Im der Mutation, die ebenfalls im Screenshot zu sehen ist, hat sich leider ein kleiner Fehler eingeschlichen. Das Attribut publishedByUser sollte nicht auf false sondern auf true stehen, damit der erstellte Artikel nicht im 'normalen' Newsfeed auftaucht sondern im separaten Fakenewsbereich. 

## Quellen
[Queries & Mutations](http://graphql.org/learn/queries/)