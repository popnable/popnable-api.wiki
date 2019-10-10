This page describes methods concerning Trends API. Trends API gives you an opportunity to fetch data about moreover 100 countries existing in Popnable repository.

Popnable Trends could be countries, mixed countries in regions or events.

## Quick Overview
**getTrends()** - fetching data about trends found on Popnable by id.
The calling of the method consumes a fixed number of units. To see how many units consume `getTrends()` method, visit [this page](methods).

**Optional parameters**

1. **ids** (string) should contain a list with ids (comma separated). No spaces between IDs. It represents a unique identification to each trend on Popnable (ID).

To grep all trends, don't specify in the query `ids` parameter.

 

**Response**

As expected, the response is JSON-formatted. The method returns all trends or the trends correlating to the `ids` parameter.

The list below describes returned values as result parameter:

**Required values:**

* trend (string)
* trend_id (integer)
* prefix (string)
* description (text)
* trend_flag (url, string)

Example: https://popnable.com/api/v2/getTrends?key=YOUR-KEY-ID&ids=22,233

	{ 
	   "error":"",
	   "error_number":"",
	   "response_code":200,
	   "result":[ 
		  { 
			 "trend":"Bulgaria",
			 "prefix":"BG",
			 "description":"Bulgaria is a Balkan nation with diverse terrain encompassing Black Sea coastline, a mountainous interior and rivers, including the Danube. A cultural melting pot with Greek, Slavic, Ottoman, and Persian influences, it has a rich heritage of traditional dance, music, costumes, and crafts. At the foot of domed Vitosha mountain is its capital city, Sofia, dating to the 5th century B.C.",
			 "trend_type":"country",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "trend_id":"22"
		  },
		  { 
			 "trend":"USA",
			 "prefix":"US",
			 "description":"The U.S. is a country of 50 states covering a vast swath of North America, with Alaska in the northwest and Hawaii extending the nation\u2019s presence into the Pacific Ocean. Major Atlantic Coast cities are New York, a global finance and culture center, and capital Washington, DC. Midwestern metropolis Chicago is known for influential architecture and on the west coast, Los Angeles' Hollywood is famed for filmmaking.",
			 "trend_type":"country",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233"
		  }
	   ],
	   "units":{ 
		  "total":"2000000",
		  "used":"119",
		  "left":1999881,
		  "current_request_consume":10
	   }
	}