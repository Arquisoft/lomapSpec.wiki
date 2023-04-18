# JSON-LD Format Structure

This is the structure followed when using JSON-LD format and Schema:

```json
{
  "@context": "https://schema.org",
  "@type": "Map",
  "identifier": "_UUID_",
  "name": "_Map-Name_",
  "author": {
    "@type": "Person",
    "identifier": "_WebId_"
  },
  "spatialCoverage": [
    {
      "@type": "Place",
      "identifier": "_UUID_",
      "name": "_Marker-Name_",
      "author": {
        "@type": "Person",
        "identifier": "_WebId_"
      },
      "additionalType": "_Marker-Category_",
      "geo": {
        "@type": "GeoCoordinates",
        "latitude": "43.35302550278352",
        "longitude": "-5.849442050492078"
      },
      "description": "_Marker-Description_",
      "review": [
        {
          "@type": "Review",
          "author": {
            "@type": "Person",
            "identifier": "_WebId_"
          },
          "reviewRating": {
            "@type": "Rating",
            "ratingValue": "from 0-5"
          },
          "datePublished": "_Date-of-Review_",
          "reviewBody": "_Comment-Example_"
        }
      ],
      "image": [
        {
          "@type": "ImageObject",
          "author": {
            "@type": "Person",
            "identifier": "_WebId_"
          },
          "contentUrl": "_URL-Imagen_"
        }
      ],
      "dateCreated": "_Marker's-Creation-Date_"
    }
  ]
}
```

[©Arquisoft - UNIOVI](https://arquisoft.github.io/)