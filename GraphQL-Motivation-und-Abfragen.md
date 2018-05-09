# GraphQL Motivation und Abfragen
## Grundlagen
GraphQL ist eine Abfragesprache für beliebige Schnittstellen, die es dem Anwender erlaubt, seine eigene Typisierung zu erstellen. Dazu baut GraphQL auf eine oder mehrere bestehende Datenbanken und Schnittstellen auf stellt dem Client eine einheitliche und flexible Möglichkeit zur Verfügung, auf diese Daten zuzugreifen.
GraphQL wurde als mächtigere, flexiblere Alternative zur weit verbreiteten REST-Schnittstelle entwickelt und kommt daher hauptsächlich dort zum Einsatz, wo bisher REST verwendet wurde.
Der Name _Graph_QL leitet sich aus der Tatsache ab, dass Schemata sich als Graphen mit einem Ursprung, Knoten und Beziehungen visualisieren lassen. So lassen sich Beziehungen zwischen Objekten für den Benutzer intuitiv nachvollziehen.

Durch die Verwendung einer eigenen Typisierung kann der Client mit GraphQL im Gegensatz zu REST eigene Anfragen generieren und diese alle an den selben Endpoint schicken. Daraus ergibt sich sowohl Client- als auch Serverseitig eine Reihe von Vorteilen: Der Client kann insbesondere bei komplexeren Datenstrukturen einfach selbst eine Anfrage zusammenstellen, welche exakt die benötigten Daten liefert ohne Over- oder Underfetching. Außerdem muss der Client dafür keine verschiedenen Endpoints kennen und auch die Struktur der Datenbanken welche hinter dem GraphQL-Endpoint stehen und die Daten ursprünglich bereit stellen, sind für den Client irrelevant. So kann der Frontend-Entwickler wesentlich schneller und effizienter arbeiten und der Koordinationsaufwand zwischen Front- und Backend sinkt.
Der Backend-Entwickler muss dank GraphQL keine vielzahl Endpoints mehr verwalten und diese immer wieder an die Anforderungen des Frontends anpassen, sofern diese sich ändern. Ein bestehendes Schema kann leicht und schnell erweitert und kann so mit geringem Aufwand aktuell gehalten werden. Bei grundlegenden Änderungen des Backends, wie Einführung einer neuen Datenbank oder Zuführung neuer Daten aus verschiedenen Quellen, bleibt das Schema und somit die gesamte Arbeit des Frontends unangetastet, es müssen lediglich einmalig backendseitig neue Resolverfunktionen für die hinzugekommenen Daten geschrieben werden.

Wichtigstes Entwicklertool für GraphQL ist Graph_i_QL, die von Facebook open Source zur Verfügung gestellte grafische Entwickleroberfläche für GraphQL, welche mit allen gängigen Browsern ausgeführt werden kann. Hier können Abfragen abgeschickt werden wobei Graph_i_QL die Möglichkeit bietet, das komplette Schema und alle implementierten Queries und Mutationen direkt parallel anzeigen zu lassen. Das macht Testen schnell und einfach und erlaubt einen schnellen, vollständigen Überblick über das gesamte Schema ohne dafür Code analysieren zu müssen.

Für das Projekt GrafNews ergaben sich insbesondere bezüglich des Einsatzes im mobilen Bereich, d.h. mit begrenzten Datenmengen und Bandbreite, Vorteile durch die Verwendung von GraphQL. Während Serverseitig stets die Artikel mit sämtlichen zugehörigen Metainformationen gespeichert werden, kann clientseitig je nach View genau die relevante Teilmenge abgefragt werden, welche gerade benötigt wird. So werden Datenverkehr und Ladezeiten minimiert, wobei Änderungen im Laufe des Projekts, wie die Einführung von Geodaten, problemlos und mit wenigen Codezeilen in das Schema eingefügt werden konnten.

## Abfragen (Queries)
Die einfachste Form der Abfrage ohne Modifikation von Daten in GraphQL ist ein Query.
Ein Query beschreibt die Daten, die man von einem Server anfordert, wobei vereinfacht gesagt Felder von einem Objekt ausgewählt werden. Die Antwort des Servers ist dann ein JSON Objekt, welches nach genau dem selben Schema aufgebaut st, wie die Abfrage und so das Verarbeiten von Daten stark vereinfacht. Felder können auch Referenzen auf andere Objekte beinhalten, wodurch sich Beziehungen darstellen lassen. So kann beispielsweise ein Feld `friends` eine Liste von Objekten vom Typ `Person` beinhalten, auf welche der Client dann in der nächsten Ebene zugreifen kann.

Eine Sonderform der Query ist die Mutation, mit der sich Daten auf der Serverseite verändern und/oder löschen lassen.
Diese Unterscheidung ist notwendig, um in der Praxis Verwechselungen zu vermeiden, damit Daten nicht unbewusst manipuliert werden.
### Praxisbeispiel in unserem Anwendungsfall
![Example GraphQL Query](https://9p6iua.by.files.1drv.com/y4m40Lvz98UFnAGzQL7aCkvpd0s3ttfRLq-mhv00G7o_5lmIViC0fFuAfYrFRPdeh8svIrdOdQ1sXIjZ0TyWepWn-efMe8s3k4bL98rzdexGx2WvmRPVBTRBsPWVa-fLp84Q9DzIpPkMiCE3mxS3mkWK295Et6PrUvZ_4HE0SmJFvamBGS8rVgFW1Yuh8KxpMo-r3VESuKURKmaUQderMSP_g?width=3200&height=1538&cropmode=none)
Das folgende ist ein Beispielquery in GraphQL, der unserem Schema entspricht. Hier werden die ersten 100 Artikel angezeigt, die nach dem `2018-05-04` nach `18:49:00.000` veröffentlicht wurden, der Kategorie `general` zugeordnet sind, die Sprache `de` deutsch besitzen, in Deutschland `de` geschrieben und nicht von einem User verfasst wurden.

Eine sog. "Resolver"-Funktion nimmt dann die Parameter dieses Querys entgegen, schickt eine Anfrage an die Datenbank und liefert das Ergebnis der Abfrage wieder zurück. GraphQL führt ihr eine weitere Abstraktionsebene ein. Anstatt eine Datenbankanfrage zu tätigen, kann man beispielsweise auch direkt externe Nachrichten APIs aufrufen, diese aufbereiten und zurückgeben. In der Praxis haben wir uns gegen diese direkte Art der Abfrage entschieden, da der Nutzer so bei jedem Refresh bzw. dem neu Laden der Applikation die API des Drittanbieters benutzt hätte. Oft sind nur begrenzte Abfragekontingente pro Tag verfügbar. Daher haben wir uns bewusst dafür entschieden, einen Server zentrale Abfragen an die NewsAPI in regelmäßigen Abständen schicken zu lassen und diese Daten zwischenzuspeichern. Ein weiterer Nebeneffekt ist die Möglichkeit auf dem so zur Laufzeit des Servers entstehenden Datenbestand Analysen zu fahren. Nutzergenerierte Nachrichten werden einfach gemeinsam mit denen der externen APIs im gleichen Format gespeichert und können damit genau so behandelt werden.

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

## Mutationen (Mutations)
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