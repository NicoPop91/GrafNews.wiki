# GraphQL Abfragen erklärt
## Grundlagen
Ein Query beschreibt die Daten, die man anfordert.
Mit Hilfe von Mutationen verändert man Daten.
Diese Unterscheidung ist notwendig, um in der Praxis Verwechselungen zu vermeiden, damit Daten nicht unbewusst verändert werden.
## Abfragen (queries)
### Praxisbeispiel in unserem Anwendungsfall
![Example GraphQL Query](https://9p6iua.by.files.1drv.com/y4m40Lvz98UFnAGzQL7aCkvpd0s3ttfRLq-mhv00G7o_5lmIViC0fFuAfYrFRPdeh8svIrdOdQ1sXIjZ0TyWepWn-efMe8s3k4bL98rzdexGx2WvmRPVBTRBsPWVa-fLp84Q9DzIpPkMiCE3mxS3mkWK295Et6PrUvZ_4HE0SmJFvamBGS8rVgFW1Yuh8KxpMo-r3VESuKURKmaUQderMSP_g?width=3200&height=1538&cropmode=none)
Das folgende ist ein Beispielquery in GraphQL, der unserem Schema entspricht. Hier werden die ersten 100 Artikel angezeigt, die nach dem `2018-05-04` nach `18:49:00.000` veröffentlicht wurden, der Kategorie `general` zugeordnet sind, die Sprache `de` deutsch besitzen, in Deutschland `de` und nicht von einem User verfasst wurden.

Eine sog. "Resolver"-Funktion nimmt dann die Parameter dieses Querys entgegen, schickt eine Anfrage an die Datenbank und liefert das Ergebnis der Abfrage wieder zurück. GraphQL führt ihr eine weitere Abstraktionsebene ein. Anstatt eine Datenbankanfrage zu tätigen kann man beispielsweise auch direkt externe Nachrichten APIs aufrufen, diese aufbereiten und zurückgeben. In der Praxis haben wir uns gegen diese direkte Art der Abfrage entschieden, da der Nutzer so bei jedem Refresh bzw. dem neu laden der Applikation die API des Drittanbieters benutzt hätte. Oft sind nur begrenzte Abfragekontingente pro Tag verfügbar. Daher haben wir uns bewusst dafür entschieden, einen Server zentrale Abfragen an die NewsAPI in regelmäßigen Abständen schicken zu lassen und diese Daten zwischenzuspeichern. Ein weiterer Nebeneffekt ist die Möglichkeit auf dem so zur Laufzeit des Servers entstehenden Datenbestand Analysen zu fahren.

Potenzielle Übergabeparameter, die der Query `articles` derzeit unterstützt sind `date`, `category`, `language`, `country`, `publishedByUser`, `lat` und  `lng`.

Hinweis: die Angaben zu Latitude und Longitude sind mit einem Punkt anstatt einem Komma zu trennen.

`
{articles(date: "2018-05-04T18:49:00.000Z", category: "general", language: "de", country: "de", publishedByUser: false) {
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
## Mutationen (mutations)
### Praxisbeispiel in unserem Anwendungsfall

## Quellen
[Queries & Mutations](http://graphql.org/learn/queries/)