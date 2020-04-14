```json
{
  "users": {
     "$user_id": {
       "links": {
         "$link_id": {
            "user_id": "$user_id",
            "url": "String",
            "shortUrl": "$link_id",
            "data": {
              "clicks": "Number",
              "views": "Number",
              "conversions": "Number",
            },
            "popins": {
              "user_id": "$user_id",
              "name": "String",
              "content": "String",
              "fields": [
                {
                  "label": "String",
                  "type": "String",
                }
              ],
              "button_text": "String",
            }
         }
       },
       "popins": {
         "$popin_id": {
           "user_id": "$user_id",
           "name": "String",
           "content": "String",
           "fields": [
             {
               "label": "String",
               "type": "String",
             }
           ],
           "button_text": "String",
         }
       }
     }
  }
}
```