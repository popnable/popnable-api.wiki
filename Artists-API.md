This page describes methods concerning Artists API. Artists API gives you an opportunity to fetch data about moreover 50K artists all over the world, existing in Popnable repository.

## Quick Overview
getArtists() - fetching data about particular artists found on Popnable by ids.
getArtistByTrend() - fetching artists by particular trend and a day.
 
## Methods
### getArtists()
Accepts one required parameter and 3 optional parameters. Up to 50 artists at once request.

**Required parameters**

1. **ids** (string) should contain a list with ids (comma separated). No spaces between IDs. It represents a unique identification to each artist on Popnable (ID).

Look at this URL: https://popnable.com/argentina/artists/8939-airbag

The ID of this artist is `8939`. If you would like to fetch this artist, your parameter will seem like this:

Example: "8939"

If you need to fetch more than one song, just describe IDs one by one, comma separated.

Example 2:

"8939,18999,23"


**Optional parameters**

In case you do not want to grep stats/charts/songs information, don't send the parameters described below.

1. **stats** (string) accepts 'yes'.
It will show basic statistic information about the artist, such as total views, likes, and dislikes.

Example: "yes"

2. **charts** (string) contains a list with the type of charts (comma separated). Allowed: artists.
It will include chart information about the artist, such as Artists Top 40 Chart.

Example: "artist"
 
3. **songs** (string) accepts 'yes'.
It will grep all the artist's songs.

**Response**

As expected, the response is JSON-formatted.

The list below describes returned values as result parameter:

Required values:

* id (integer)
* artist_name (string)
* day_added (datetime)
* artist_thumbnail_large (string)
* artist_thumbnail_small(string)
* trend_id (int)
* trend (string)
* trend_flag (string)


Optional values:

* songs (array) => [ singer_id (int), artist_name (string)]
* charts (array) => [ number_position (string), ...]
* total_views (int)
* total_likes (int)
* total_dislikes (int)


Example:
https://popnable.com/api/v2/getArtists?key=YOUR-KEY-ID&ids=336&stats=yes&charts=artists&songs=yes

	{ 
	   "error":"",
	   "error_number":"",
	   "response_code":200,
	   "result":[ 
		  { 
			 "id":336,
			 "artist_name":"\u0130do Tatl\u0131ses",
			 "day_added":"2015-07-09 21:27:01",
			 "trend":"Turkey",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Turkey.png",
			 "trend_id":"225",
			 "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/\u0130doTatl\u0131ses_225.jpeg",
			 "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/\u0130doTatl\u0131ses_225.jpeg",
			 "total_views":"357773164",
			 "total_likes":"1135846",
			 "total_dislikes":"100447",
			 "charts":[ 

			 ],
			 "songs":[ 
				{ 
				   "song_id":"285",
				   "song_name":"A\u015fk Bunun Adi",
				   "yt_code":"q0LPam4Zwyk"
				},
				{ 
				   "song_id":"325",
				   "song_name":"Ka\u00e7 Kere",
				   "yt_code":"m7i6NfV9krk"
				},
				{ 
				   "song_id":"48775",
				   "song_name":"Ya Da Bo\u015fver",
				   "yt_code":"43My3x9alaw"
				},
				{ 
				   "song_id":"85321",
				   "song_name":"Sen",
				   "yt_code":"rv3mZNzZ6PI"
				},
				{ 
				   "song_id":"119704",
				   "song_name":"Bileklerime Kadar Aciyo",
				   "yt_code":"oe7hSotOYxE"
				},
				{ 
				   "song_id":"206810",
				   "song_name":"Olmad\u0131",
				   "yt_code":"RKxygV2c-EU"
				}
			 ]
		  }
	   ],
	   "units":{ 
		  "total":"2000000",
		  "used":"60",
		  "left":1999940,
		  "current_request_consume":7
	   }
	}


### getArtistByTrend()
Analogic to the `getArtists()`, the method returns data about artists but found by a trend and a released day. Accepts 2 required parameters and 3 optional parameters. ALL artists of the day related to a trend at once request.

**Required parameters**

1. **trend** (integer) It's a numerical representation of a certain trend. In the example below, we fetch information about songs from United States (233).

Example: `233`

2. **day** (date)

Example: `2019-12-24`

**Optional parameters**

In case you do not want to grep stats/charts/songs information, don't send the parameters described below.

1. **stats** (string) accepts 'yes'.
It will show basic statistic information about the artist, such as total views, likes, and dislikes.

Example: "yes"

2. **charts** (string) contains a list with the type of charts (comma separated). Allowed: artists.
It will include chart information about the artist, such as Artists Top 40 Chart.

Example: "artist"
 
3. **songs** (string) accepts 'yes'.
It will grep all the artist's songs.

**Response**

As expected, the response is JSON-formatted.

The list below describes returned values as result parameter:
 
Example:
https://popnable.com/api/v2/getArtistByTrend?key=YOUR-KEY-ID&trend=233&stats=yes&charts=artists&songs=yes&day=2019-09-05

	{ 
	   "error":"",
	   "error_number":"",
	   "response_code":200,
	   "result":[ 
		  { 
			 "id":47356,
			 "artist_name":"Onumi",
			 "day_added":"2019-09-05 06:35:07",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/onumi_usa_top_100_233.jpg",
			 "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/onumi_usa_top_100_233.jpg",
			 "total_views":"229691",
			 "total_likes":"9450",
			 "total_dislikes":"398",
			 "charts":[ 

			 ],
			 "songs":[ 
				{ 
				   "song_id":"209616",
				   "song_name":"Spider Tank",
				   "yt_code":"bLPvVMnYFYw"
				}
			 ]
		  },
		  { 
			 "id":47357,
			 "artist_name":"Kwame Katana",
			 "day_added":"2019-09-05 06:35:56",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/kwame_katana_usa_top_100_233.jpg",
			 "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/kwame_katana_usa_top_100_233.jpg",
			 "total_views":"130744",
			 "total_likes":"4313",
			 "total_dislikes":"426",
			 "charts":[ 

			 ],
			 "songs":[ 
				{ 
				   "song_id":"209618",
				   "song_name":"Don't Get Scared Now",
				   "yt_code":"5wJJhtAkWfg"
				}
			 ]
		  }
	   ],
	   "units":{ 
		  "total":"2000000",
		  "used":"73",
		  "left":1999927,
		  "current_request_consume":6
	   }
	}