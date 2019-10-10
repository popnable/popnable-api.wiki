The response is the **JSON-formatted data**, received after invoking the request. It contains the following elements:

* **Units**(array) - includes information about your account units 
* **Response Code** (integer) - HTTP code of the request
* **Error** (string) - text explanation of an occurred error
* **Error Code** (integer) - code of the occurred error
* **Result** (array) - detailed body, a result of the request

_This data is a required element of each response._

## Units
It shows an array with detailed information concerning your account units. Here is the list of required elements of the array:
* total (integer) - the total amount of units assigned to this API key
* used (integer) - the total used units in the moment of the request
* left (integer) - the total left units for future consumption
* current_request_consume (integer) - the total amount of units that you've spent in the current request

  
## Response Code
HTTP code received of the request. As a standard, this value is an integer. Here is a basic list for response codes:
* 200 - OK
* 404 - Not Found
* 403 - Forbidden
* 500 - Internal Server Error
* ...
 

## Error
It represents a textual explanation of the occurred error (if any). For example, if you're trying to grep a song but you have forgotten to include a required parameter of the request. The message will explain to you why your request has been rejected.

_This element could be an empty string if there are not errors._
 
## Error Code
Normally, Error Code shows you a concrete CODE number that matches to a particular violation of built request. It's a numerical representation of the validation to the request you've tried to send.

_This element could be an empty string if there are not errors._


## Result
This element is an array of data, related to the request that you've sent. For example, here is the information about the songs that you would like to fetch.

## Response Example:

	{ 
	   "error":"",
	   "error_number":"",
	   "response_code":200,
	   "result":[ 
		  { 
			 "id":201229,
			 "song_name":"Si Se Da Remix",
			 "day_released":"2019-08-02 07:03:47",
			 "trend":"Puerto Rico",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Puerto_Rico.png",
			 "trend_id":"182",
			 "song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/puerto_rico_top_50_si_se_da_remix_zion_lennox_farruko_arcangel_mike_towers_sech_1564729427.jpg",
			 "song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/puerto_rico_top_50_si_se_da_remix_zion_lennox_farruko_arcangel_mike_towers_sech_1564729427.jpg",
			 "total_views":"149130953",
			 "total_likes":"1013083",
			 "total_dislikes":"39630",
			 "singers":[ 
				{ 
				   "singer_id":"2471",
				   "artist_name":"Zion & Lennox"
				},
				{ 
				   "singer_id":"8979",
				   "artist_name":"Farruko"
				},
				{ 
				   "singer_id":"9027",
				   "artist_name":"Arcangel"
				},
				{ 
				   "singer_id":"11785",
				   "artist_name":"Myke Towers"
				},
				{ 
				   "singer_id":"30598",
				   "artist_name":"Sech"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"CbEst0K063c"
				}
			 ],
			 "daily_charts":[ 
				{ 
				   "number_position":"18",
				   "days_on":"66",
				   "last_day_position":"19",
				   "peak_position":"3",
				   "count_of_views":"1040147",
				   "day":"2019-10-10",
				   "trend_name":"Latin Music",
				   "trend_id":"258",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/latin_music.png",
				   "song_id":"201229",
				   "songdetails":{ 
					  "song_id":"201229",
					  "song_name":"Si Se Da Remix",
					  "day_released":"2019-08-02 07:03:47",
					  "song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/puerto_rico_top_50_si_se_da_remix_zion_lennox_farruko_arcangel_mike_towers_sech_1564729427.jpg",
					  "song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/puerto_rico_top_50_si_se_da_remix_zion_lennox_farruko_arcangel_mike_towers_sech_1564729427.jpg",
					  "yt_code":"CbEst0K063c"
				   }
				}
			 ]
		  }
	   ],
	   "units":{ 
		  "total":"2000000",
		  "used":"50",
		  "left":1999950,
		  "current_request_consume":4
	   }
	}