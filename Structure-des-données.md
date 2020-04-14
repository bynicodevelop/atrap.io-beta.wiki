```
{
  "users": {
     "$user_id": {
       "links": {
         "$link_id": {
            "url": String,
            "shortUrl": String, (<= $link_id)
            "data": {
              "clicks": Number,
              "views": Number,
              "conversions": Number,
            }
         }
       },
       "popins": {
         "$popin_id": {
            "links": {
              "$link_id": {
                "url": String,
                "shortUrl": String, (<= $link_id)
                "data": {
                  "clicks": Number,
                  "views": Number,
                  "conversions": Number,
               }
         }
            }
         }
       }
     }
  }
}
```