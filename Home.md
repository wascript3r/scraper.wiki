# Welcome to the "Scrapper" project wiki!

## First introduction
In this project we created 3 simple tools, that are working together to gather information from Ebay website and display that information for user, to analyze data. Those 3 tools are: 
* ### Scrapper
* ### API
* ### Website

Everything start with API which is based on GO programming language, as it is able to store information inside dedicated server, while at the same time, he will be listening to different calls as a regular API server would. 

Of course we definitely need some information passed to API, so we created another tool which is Python 3.6 programming language based Scrapper. Scrapper is responsible from getting a list of required search links from API and then scraping some information form those pages, while also going into the child pages of some products and gathering more information from them. E.G. That days product listing sold items history, their reputation. After all the information is parsed from the website, it is push to our beloved API, which handles all the errors and checks for any mistakes. Only when API is done carefully making sure that information is correct, he places that information into our MySQL database.

When all these processes finish running, we can finally see our results in the website which is based on React, but stylized using bootstrap. Over there for now you are able to check all the active search links, and see their statistical data displayed in different tables and graphs. 

This is our project logic in a nutshel. While it is quite simple, our team of four members are quite happy to achieve our first big goal of this project (working prototype).

***

## API functions

### Get list of all search queries | Python scraper (GET request, body: JSON object) -> API (http://91.225.104.238:3000/api/queries/get)
##### // REQUEST FORMAT
##### // Headers:
##### // Authorization: Bearer {our secret token}

```
 {
         "error": null, // or "Unknown error"
         "data": { // only if error == null
             "queries": [
                 {
                    "id": 1,
                    "name": "Bitcoin",
                    "url": "https://www.ebay.com/sch/i.html?_from=R40&_trksid=p992.m570.l1313&_nkw=bitcoin&_sacat=0"
                },
                {
                    "id": 2,
                    "name": "Litecoin",
                    "url": "https://www.ebay.com/sch/i.html?_from=R40&_trksid=p992.m570.l1313&_nkw=litecoin&_sacat=0"
                },
                {
                    "id": 3,
                    "name": "Dogecoin",
                    "url": "https://www.ebay.com/sch/i.html?_from=R40&_trksid=p992.m570.l1313&_nkw=dogecoin&_sacat=0"
                }
            ]
        }
    }
```

***

### Check if listing is already registered | Python scraper (POST request, body: JSON object) -> API (http://91.225.104.238:3000/api/listing/exists)
##### // REQUEST FORMAT
##### // Headers:
##### // Authorization: Bearer {our secret token}
##### // BODY:
```
{
        "id": "265054315220"
}
```
##### // RESPONSE FORMAT
```
{
     "error": null, // or "Bad request", "Input could not pass the validations", "Unknown error"
     "data": { // only if error == null
          "exists": true // true, false
     }
}
```

***

### Register listing | Python scraper (POST request, body: JSON object) -> API (http://91.225.104.238:3000/api/listing/register) 
##### // REQUEST FORMAT
##### // Headers:
##### // Authorization: Bearer {our secret token}
##### // BODY
```
    {
        "id": "265054315220",
        "searchQueryID": 1,
        "title": "UMIDIGI Uwatch2 SmartWatch For Andriod, IOS Voller Touchscreen-Sportmonitor",
        "currency": "USD", // USD, EUR
        "condition": "new", // new, used
        "sellerID": "lukepwnsall",
        "photos": [
            "https://i.ebayimg.com/thumbs/images/g/ITAAAOSwhkdf2X71/s-l200.jpg",
            "https://i.ebayimg.com/thumbs/images/g/hu4AAOSwonZf6p53/s-l200.jpg",
            "https://i.ebayimg.com/images/g/sl8AAOSw5hVdP-Rq/s-l400.jpg"
        ],
        "location": [
            {
                "country": "Germany",
                "region": "Berlin"
            },
            {
                "country": "United States",
                "region": null
            }
        ],
        "shipping": [
            {
                "country": "European Union",
                "region": null
            }
        ]
    }
```
##### // RESPONSE FORMAT
```
    {
        "error": null, // or "Bad request", "Input could not pass the validations", "Invalid currency error", "Listing already exists", "Search query not found", "Invalid condition", "Unknown error"
        "data": null
    }
```

***

### Add listing history (periodically) | Python scraper (POST request, body: JSON object) -> API (http://91.225.104.238:3000/api/listing/history/add)
##### // REQUEST FORMAT
##### // Headers:
##### // Authorization: Bearer {our secret token}
##### // BODY:
```
    {
        "listingID": "265054315220",
        "price": 25.72,
        "remainingQuantity": 4,
        "parsedDate": "2021-03-14 11:22:22"
    }
```
##### // RESPONSE FORMAT
```
    {
        "error": null, // or "Bad request", "Input could not pass the validations", "Listing not found", "Unknown error"
        "data": null
    },
```

***

### Add listing sold history (periodically) | Python scraper (POST request, body: JSON object) -> API (http://91.225.104.238:3000/api/listing/soldHistory/add)
##### // REQUEST FORMAT
##### // Headers:
##### // Authorization: Bearer {our secret token}
##### // BODY
```
    {
        "id": "265054315220",
        "soldHistory": [
            {
                "user": "l***m",
                "price": 25.72,
                "quantity": 2,
                "date": "2021-02-28 12:00:12"
            },
            {
                "user": "l***d",
                "price": 21.66,
                "quantity": 3,
                "date": "2021-02-27 11:22:15"
            }
        ]
    }
```
##### // RESPONSE FORMAT
```
    {
        "error": null, // or "Bad request", "Input could not pass the validations", "Listing not found", "Unknown error"
        "data": null
    }
```

***

### Get query stats | Frontend (POST request, body: JSON object) -> API (http://91.225.104.238:3000/api/query/stats) 
##### // REQUEST FORMAT
##### // BODY
```
    {
        "searchQueryID": 1
    }
```
##### // RESPONSE FORMAT
```
   {
        "error": null, // or "Bad request", "Input could not pass the validations", "Search query not found", "Unknown error"
        "data": { // only if error == null
            "url": "https://www.ebay.com/sch/i.html?_from=R40&_trksid=p992.m570.l1313&_nkw=bitcoin&_sacat=0",
            "name": "Bitcoin",
            "currency": "EUR", // EUR
            "currentAvgPrice": 95.02150943,
            "currentRemainingQuantity": 327,
            "currentAvgSoldPrice": 96.33,
            "currentSoldQuantity": 32,
            "history": [
                {
                    "date": "2021-02-18",
                    "avgPrice": 25.72,
                    "remainingQuantity": 5
                },
                {
                    "date": "2020-12-17",
                    "avgPrice": 21.66,
                    "remainingQuantity": 8
                },
                {
                    "date": "2020-12-16",
                    "avgPrice": 21.66,
                    "remainingQuantity": 11
                }
            ],
            "soldHistory": [
                {
                    "date": "2021-02-18",
                    "avgPrice": 25.72,
                    "totalQuantity": 17
                },
                {
                    "date": "2020-12-17",
                    "avgPrice": 21.66,
                    "totalQuantity": 29
                },
                {
                    "date": "2020-12-16",
                    "avgPrice": 21.66,
                    "totalQuantity": 10
                }
            ]
        }
    }
```


***

### People working on this project
* Aidas Vaičiukynas
* Mantas Ramančionis
* Tadas Sipavičius
* Vilius Albrechtas