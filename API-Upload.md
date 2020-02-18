## Description
Once an access token is attained, this URL can be used to upload a model to OurBricks on behalf of the authenticated user.

## Resource URL
http://ourbricks.com/api/upload

## BODY
> { 
   "claim_id":"04-001121353415",
   "account_id":"6f9945d7-227f-47c4-8004-464df45153cc",
   "workshop":{ 
      "id":"3",
      "name":"name3",
      "phone_number":"323456789022",
      "address":"vedia 2237, CABA",
      "inspection_date":"2020-07-15"
   },
   "pictures":[ 
      { 
         "id":"1",
         "url":"https://iunigo-front.s3.amazonaws.com/static/images/Kelman.png"
      }
   ]
}

Nota: En el caso del taller tenemos 2 formas, cuando es un taller red hay que mandar solamente el id y inspection_date y cuando es un taller no red hay que mandar name, phone_number, address y inspection_date.
