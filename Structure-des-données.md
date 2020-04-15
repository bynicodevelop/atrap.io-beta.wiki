```json
{
  "users": {
     "$user_id": {
       "links": {
         "$link_id": {
            "status": "String",
            "url": "String",
            "shortUrl": "$link_id",
            "data": {
              "clicks": "Number",
              "views": "Number",
              "conversions": "Number"
            },
            "popin": {
              "popin_id": "$popin_id",
              "name": "String",
              "content": "String",
              "fields": [
                {
                  "label": "String",
                  "type": "String",
                }
              ],
              "button_text": "String"
            }
         }
       },
       "popins": {
         "$popin_id": {
           "status": "String",
           "name": "String",
           "content": "String",
           "fields": [
             {
               "label": "String",
               "type": "String",
             }
           ],
           "button_text": "String",
           "links": {
             "$link_id": {
               "status": "String",
               "$link_id": {
                 "url": "String",
                 "shortUrl": "$link_id",
                 "data": {
                   "clicks": "Number",
                   "views": "Number",
                   "conversions": "Number"
                 }
               }
             }
           }
         }
       }
     }
  },
  "links": {
    "$link_id": {
      "status": "String",
      "url": "String",
      "shortUrl": "$link_id",
      "data": {
        "clicks": "Number",
        "views": "Number",
        "conversions": "Number"
      },
      "popin": {
        "name": "String",
        "content": "String",
        "fields": [
          {
            "label": "String",
            "type": "String",
          }
        ],
        "button_text": "String"
      }
    }
  }
}
```