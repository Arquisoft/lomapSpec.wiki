# JSON-LD Format Structure

This is the structure followed when using JSON-LD format and Schema:

## Structure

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
      "latitude": "43.35302550278352",
      "longitude": "-5.849442050492078",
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
          "datePublished": "_Date-of-Review_", __This would be a TimeStamp__
          "reviewBody": "_Comment-Example_"
        },
        __More reviews...__
      ],
      "image": [
        {
          "@type": "ImageObject",
          "author": {
            "@type": "Person",
            "identifier": "_WebId_"
          },
          "contentUrl": "_URL-Imagen_"
        },
        __More images...__
      ],
      "dateCreated": "_Marker's-Creation-Date_" __This would be a TimeStamp__
    }
  ]
}
```

## Used Schema Types

1. [Map](https://schema.org/Map)
2. [Person](https://schema.org/Person)
3. [Place](https://schema.org/Place)
4. [GeoCoordinates](https://schema.org/GeoCoordinates)
5. [Review](https://schema.org/Review)
6. [Rating](https://schema.org/Rating)
7. [ImageObject](https://schema.org/ImageObject)