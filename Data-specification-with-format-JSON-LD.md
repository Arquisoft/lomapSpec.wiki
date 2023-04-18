# JSON-LD Format Structure

This is the structure followed using JSON-LD format:

```json
{
    "@context": "https://schema.org",
    "@type": "Map",
    "id": "_UUID_",
    "name": "_Map-Name_",
    "author": {
        "@context": "https://schema.org/",
        "@type": "Person",
        "identifier": "_WebId_"
    },
    "locations":[
        {
            "@context": "https://schema.org",
            "@type": "Place",            
            "id": "_UUID_",
            "name":"_Marker-Name_",
            "author": {
                "@context": "https://schema.org/",
                "@type": "Person",
                "identifier": "_WebId_"
            },
            "category":"_Marker-Category_",
            "latitude":"43.35302550278352",
            "longitude":"-5.849442050492078",
            "description":"_Marker-Description_",        
            "reviewScores":[
                {
                    "author":"_Review-Author-WebId_",
                    "score":"from 0-10",
                    "date": "1679832611",
                    "comment": "_Comment-Example_"
                }              
            ],
            "pictures":[
                {
                    "author":"_Photo-Author-WebId",
                    "pictureUrl":"_Pictures-URL_"
                }              
            ],
            "date": "_Marker's-Creation-Date_"
        }          
    ]
}
```

[©Arquisoft - UNIOVI](https://arquisoft.github.io/)