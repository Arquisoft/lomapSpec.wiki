This is the structure followed using JSON format:

````
{
  "maps":[
  {
    "id":"(generación aleatoria de carácteres, default map is 1)",
    "name":"Mapa vuelta al mundo",
    "author": "(webId of the creator)",
    "locations":[
      {
        "id":"(generación aleatoria de carácteres)",
        "name":"Parque de invierno",
        "category":"park"
        "latitude":"43.35302550278352",
        "longitude":"-5.849442050492078",
        "description":"A beautiful place I found when i went for a walk",
        "comments":[
          {
            "author":"webId of the person who comments",
            "comment":"I've been there with my dog !",
            "date": "1679832611",//timestamp of the comment
          },
          (..more comments)
         ],
        "reviewScores":[
          {
            "author":"webId of the person who comments",
            "score":"from 0-10",
            "date": "1679832611",//timesamp of the comment
          }
        ],
        "pictures":[
          {
            "author":"webId of the person who take the photo",
            "pictureUrl":"pictures's URL",
	  },
          (..more pictures)
        ],
        "date": "timestamp of the time the user placed the pin/landmark..."
     ],
    (..more locations)
   },
   (..more maps)
  }  
 ]
}
````
