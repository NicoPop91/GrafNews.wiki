# GraphQL Abfragen erklärt
## Grundlagen
Ein Query beschreibt die Daten, die man anfordert.
Mit Hilfe von Mutationen verändert man Daten.
Diese Unterscheidung ist notwendig, um in der Praxis Verwechselungen zu vermeiden, damit Daten nicht unbewusst verändert werden.
## Abfragen (queries)
### Praxisbeispiel in unserem Anwendungsfall
![Example GraphQL Query](https://9p6iua.by.files.1drv.com/y4m40Lvz98UFnAGzQL7aCkvpd0s3ttfRLq-mhv00G7o_5lmIViC0fFuAfYrFRPdeh8svIrdOdQ1sXIjZ0TyWepWn-efMe8s3k4bL98rzdexGx2WvmRPVBTRBsPWVa-fLp84Q9DzIpPkMiCE3mxS3mkWK295Et6PrUvZ_4HE0SmJFvamBGS8rVgFW1Yuh8KxpMo-r3VESuKURKmaUQderMSP_g?width=3200&height=1538&cropmode=none)

`{
  articles(date: "2018-05-04T18:49:00.000Z", category: "general", language: "de", country: "de") {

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