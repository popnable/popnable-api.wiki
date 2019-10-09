This page describes methods concerning Songs API. Songs API gives you an opportunity to fetch data about moreover 250K songs existing in Popnable repository.

## Quick Overview
* getSongs() - fetching data about particular songs found on Popnable by ids.
* getSongsByTrend() - fetching songs by particular trend and a day.
* getVideos() - fetching songs existing in Popnable by their YouTube Video Code.

Calling every method consumes a concrete number of units depending on the information that you need to fetch. To see how many units consume these 3 methods, visit [this page](methods-api).

## Methods
### getSongs()

Accepts one required parameter and 2 optional parameters. **Up to 50 songs at once request.**

**Required parameters**

1. **ids** (string) should contain a list with ids (comma separated). No spaces between IDs.
It represents a unique identification to each song on Popnable (ID). 

Look at this URL: https://popnable.com/usa/songs/218812-dan-shay-justin-bieber-10000-hours
The ID of this song is **218812**. If you would like to fetch this song, your parameter will seem like this:

Example: `"218812"`

If you need to fetch more than one song, just describe IDs one by one, comma separated.
Example 2: 

`"218812,65,888"`

**Optional parameters**

In case you do not want to grep stats/charts information, don't send parameters described below.


1. **stats** (string) accepts 'yes'.

It will show basic statistic information about the song, such as total views, likes, and dislikes.

Example: `"yes"`
 

2. **charts** (string) contains a list with the type of charts (comma separated). Allowed: daily, weekly, monthly, yearly.

It will includes chart information about the song, such as daily, weekly, monthly, yearly achievements.

Example: `"daily"`

Example2: `"daily,monthly"`

**Response**

As expected, the response is JSON-formatted. 

The list below describes returned values as result parameter:

Required values:
* id (integer)
* song_name (string)
* day_released (datetime) 
* song_thumbnail (string)
* trend_id (int) 
* trend (string) 
* trend_flag (string)
* singers (array) => [ singer_id (int), artist_name (string)]
* videos (array) => [ yt_code (string)]

Optional values:
* daily_charts (array) => [ number_position (string), days_on (string), last_day_position (string), peak_position (string), count_of_views (string), day (date), trend_id (int), trend_name (string), trend_flag (string), song_id (int)]
* weekly_charts (array) => [...] 
* monthly_charts (array) => [...] 
* yearly_charts (array) => [...]
* total_views (int)
* total_likes (int)
* total_dislikes (int)

### Example: 

https://popnable.com/api/v2/getSongs?key=YOUR-KEY-ID&ids=201229&stats=yes&charts=daily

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
				   "number_position":"19",
				   "days_on":"65",
				   "last_day_position":"22",
				   "peak_position":"3",
				   "count_of_views":"1102336",
				   "day":"2019-10-09",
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
				},
				{ 
				   "number_position":"10",
				   "days_on":"66",
				   "last_day_position":"9",
				   "peak_position":"2",
				   "count_of_views":"1102336",
				   "day":"2019-10-09",
				   "trend_name":"Puerto Rico",
				   "trend_id":"182",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Puerto_Rico.png",
				   "song_id":"201229",
				   "songdetails":{ 
					  "song_id":"201229",
					  "song_name":"Si Se Da Remix",
					  "day_released":"2019-08-02 07:03:47",
					  "song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/puerto_rico_top_50_si_se_da_remix_zion_lennox_farruko_arcangel_mike_towers_sech_1564729427.jpg",
					  "song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/puerto_rico_top_50_si_se_da_remix_zion_lennox_farruko_arcangel_mike_towers_sech_1564729427.jpg",
					  "yt_code":"CbEst0K063c"
				   }
				},
				{ 
				   "number_position":"65",
				   "days_on":"64",
				   "last_day_position":"79",
				   "peak_position":"4",
				   "count_of_views":"1102336",
				   "day":"2019-10-09",
				   "trend_name":"World",
				   "trend_id":"251",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Worldwide.png",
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
		  "used":"38",
		  "left":1999962,
		  "current_request_consume":4
	   }
	}


### getSongsByTrend()

https://popnable.com/api/v2/getSongsByTrend?key=YOUR-KEY-ID&trend=6&day=2019-10-08&stats=yes&charts=daily

Analogic to the `getSongs()`, the method returns data about songs but found by a trend and a released day.
Accepts 2 required parameters and 2 optional parameters. **ALL songs of the day related to a trend at once request.**

**Required parameters**

1. trend (integer)

It's a numerical representation of a certain trend. In the example below, we fetch information about songs from Albania (6).

Example: `6`

2. day (date)

Example: `2019-12-24`

**Optional parameters**

In case you do not want to grep stats/charts information, don't send parameters described below.


1. **stats** (string) accepts 'yes'.

It will show basic statistic information about the song, such as total views, likes, and dislikes.

Example: `"yes"`
 

2. **charts** (string) contains a list with the type of charts (comma separated). Allowed: daily, weekly, monthly, yearly.

It will include chart information about the song, such as daily, weekly, monthly, yearly achievements.

Example: `"daily"`

Example2: `"daily,weekly"`

**Response**

As expected, the response is JSON-formatted. 

### Example: 

	{ 
	   "error":"",
	   "error_number":"",
	   "response_code":200,
	   "result":[ 
		  { 
			 "id":219331,
			 "song_name":"Kthema",
			 "day_released":"2019-10-08 21:53:33",
			 "trend":"Albania",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Albania.png",
			 "trend_id":"6",
			 "song_thumbnail":"https:\/\/popnable.com\/images\/songs\/small\/albania_top_50_kthema_savanna_1570560813.jpg",
			 "total_views":"36098",
			 "total_likes":"533",
			 "total_dislikes":"16",
			 "singers":[ 
				{ 
				   "singer_id":"19646",
				   "artist_name":"Savanna"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"3cjEiTFuER0"
				}
			 ],
			 "daily_charts":[ 
				{ 
				   "number_position":"50",
				   "days_on":"1",
				   "last_day_position":"0",
				   "peak_position":"50",
				   "count_of_views":"34326",
				   "day":"2019-10-09",
				   "trend_name":"Albania",
				   "trend_id":"6",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Albania.png",
				   "song_id":"219331",
				   "songdetails":{ 
					  "song_id":"219331",
					  "song_name":"Kthema",
					  "day_released":"2019-10-08 21:53:33",
					  "song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/albania_top_50_kthema_savanna_1570560813.jpg",
					  "song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/albania_top_50_kthema_savanna_1570560813.jpg",
					  "yt_code":"3cjEiTFuER0"
				   }
				}
			 ]
		  }
	   ],
	   "units":{ 
		  "total":"2000000",
		  "used":"42",
		  "left":1999958,
		  "current_request_consume":4
	   }
	}
