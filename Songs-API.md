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

 

### getVideos()

Accepts one required parameter and 3 optional parameters. **Up to 50 songs at once request.**

**Required parameters**

1. **yt_codes** (string) should contain a list with Youtube Video Codes (comma separated). No spaces between the codes.

Look at this URL: https://www.youtube.com/watch?v=EjX04fk484M
The Code of this song is **EjX04fk484M**. If you would like to fetch this video, your parameter will seem like this:

Example: `"EjX04fk484M"`

If you need to fetch more than one video, just describe Codes one by one, comma separated.
Example 2: 

`"EjX04fk484M,h1DmzVBbED4"`


_**Note: This video should exists in the Popnable Repository (database).**_


**Optional parameters**

In case you do not want to grep day/charts/dailyStats information, don't send parameters described below.


1. **dailyStats** (string) accepts 'yes' + **day** (date) accepts a day value.

If you would like to fetch all possible daily chart stats for concrete video, just specify **dailyStats** parameter.
By default it will show the stats between one month ago and now.

You might want to check previous daily stats. In this case, declare `day` parameter, specify a valid date, and will see stats between the day you've picked up and 1 month earlier.

 
Example: No `day` parameter
Today is 2019-10-10.

You'll fetch daily stats for the period 2019-09-10 and 2019-10-10.

Example: `day` parameter is specified
`day` is 2019-05-01
You'll fetch daily stats for the period 2019-04-01 and 2019-05-01.

 

2. **charts** (string) contains a list with the type of charts (comma separated). Allowed: daily, weekly, monthly, yearly.

It will includes chart information about the song, such as daily, weekly, monthly, yearly achievements.

Example: `"daily"`

Example2: `"daily,monthly"`

**Response**
 
The list below describes returned values as result parameter:

Required values:
* id (integer)
* song_name (string)
* day_released (datetime) 
* song_thumbnail_large (string)
* song_thumbnail_small (string)
* trend_id (int) 
* trend (string) 
* trend_flag (string)
* singers (array) => [ singer_id (int), artist_name (string)]
* videos (array) => [ yt_code (string)]
* total_views (int)
* total_likes (int)
* total_dislikes (int)

Optional values:
* daily_charts (array) => [ number_position (string), days_on (string), last_day_position (string), peak_position (string), count_of_views (string), day (date), trend_id (int), trend_name (string), trend_flag (string), song_id (int)]
* weekly_charts (array) => [...] 
* monthly_charts (array) => [...] 
* yearly_charts (array) => [...]

* dailyStats (array) => [ viewCount,  likeCount, dislikeCount,  day_checked, trend_name,  trend_id, trend_flag, ... ]
 

### Example: 

https://popnable.com/api/v2/getVideos?key=YOUR-KEY-ID&yt_codes=h69uMH2_lGI,JqUIS2aSTj8&dailyStats=yes&day=2019-08-01&charts=daily

	{ 
	   "error":"",
	   "error_number":"",
	   "response_code":200,
	   "result":[ 
		  { 
			 "id":13396,
			 "song_name":"D\u00e9sol\u00e9",
			 "day_released":"2016-07-02 22:13:52",
			 "trend":"France",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png",
			 "trend_id":"75",
			 "song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/france_top_50_desole_alrima_1467486832.jpg",
			 "song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/france_top_50_desole_alrima_1467486832.jpg",
			 "total_views":"5134687",
			 "total_likes":"49340",
			 "total_dislikes":"1766",
			 "singers":[ 
				{ 
				   "singer_id":"89",
				   "artist_name":"Alrima"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"h69uMH2_lGI"
				}
			 ],
			 "daily_charts":[ 

			 ],
			 "daily_stats":[ 
				{ 
				   "viewCount":"1465",
				   "song_id":"13396",
				   "likeCount":"10",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-01",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1376",
				   "song_id":"13396",
				   "likeCount":"12",
				   "dislikeCount":"-1",
				   "day_checked":"2019-07-02",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1460",
				   "song_id":"13396",
				   "likeCount":"15",
				   "dislikeCount":"2",
				   "day_checked":"2019-07-03",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1502",
				   "song_id":"13396",
				   "likeCount":"14",
				   "dislikeCount":"-1",
				   "day_checked":"2019-07-04",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1605",
				   "song_id":"13396",
				   "likeCount":"23",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-05",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1637",
				   "song_id":"13396",
				   "likeCount":"31",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-06",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"2283",
				   "song_id":"13396",
				   "likeCount":"44",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-07",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1988",
				   "song_id":"13396",
				   "likeCount":"40",
				   "dislikeCount":"1",
				   "day_checked":"2019-07-08",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1924",
				   "song_id":"13396",
				   "likeCount":"38",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-09",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1947",
				   "song_id":"13396",
				   "likeCount":"23",
				   "dislikeCount":"-1",
				   "day_checked":"2019-07-10",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"2008",
				   "song_id":"13396",
				   "likeCount":"35",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-11",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1947",
				   "song_id":"13396",
				   "likeCount":"14",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-12",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1771",
				   "song_id":"13396",
				   "likeCount":"20",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-13",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1656",
				   "song_id":"13396",
				   "likeCount":"10",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-14",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1575",
				   "song_id":"13396",
				   "likeCount":"15",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-15",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1428",
				   "song_id":"13396",
				   "likeCount":"21",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-16",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1365",
				   "song_id":"13396",
				   "likeCount":"16",
				   "dislikeCount":"-1",
				   "day_checked":"2019-07-17",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1506",
				   "song_id":"13396",
				   "likeCount":"17",
				   "dislikeCount":"1",
				   "day_checked":"2019-07-18",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1518",
				   "song_id":"13396",
				   "likeCount":"28",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-19",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1419",
				   "song_id":"13396",
				   "likeCount":"21",
				   "dislikeCount":"1",
				   "day_checked":"2019-07-20",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1227",
				   "song_id":"13396",
				   "likeCount":"15",
				   "dislikeCount":"-1",
				   "day_checked":"2019-07-21",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1207",
				   "song_id":"13396",
				   "likeCount":"11",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-22",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1283",
				   "song_id":"13396",
				   "likeCount":"7",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-23",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1278",
				   "song_id":"13396",
				   "likeCount":"9",
				   "dislikeCount":"1",
				   "day_checked":"2019-07-24",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1067",
				   "song_id":"13396",
				   "likeCount":"5",
				   "dislikeCount":"1",
				   "day_checked":"2019-07-25",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1204",
				   "song_id":"13396",
				   "likeCount":"16",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-26",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1414",
				   "song_id":"13396",
				   "likeCount":"15",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-27",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1265",
				   "song_id":"13396",
				   "likeCount":"16",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-28",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1180",
				   "song_id":"13396",
				   "likeCount":"9",
				   "dislikeCount":"1",
				   "day_checked":"2019-07-29",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1071",
				   "song_id":"13396",
				   "likeCount":"11",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-30",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1140",
				   "song_id":"13396",
				   "likeCount":"20",
				   "dislikeCount":"2",
				   "day_checked":"2019-07-31",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				},
				{ 
				   "viewCount":"1165",
				   "song_id":"13396",
				   "likeCount":"11",
				   "dislikeCount":"0",
				   "day_checked":"2019-08-01",
				   "trend_name":"France",
				   "trend_id":"75",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/France.png"
				}
			 ]
		  },
		  { 
			 "id":14623,
			 "song_name":"As Novinha T\u00e3o Sensacional (Sony Music Live)",
			 "day_released":"2016-07-20 11:07:36",
			 "trend":"Brazil",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png",
			 "trend_id":"31",
			 "song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/brazil_top_50_as_novinha_tao_sensacional_sony_music_live_pedro_paulo_alex_1469002056.jpg",
			 "song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/brazil_top_50_as_novinha_tao_sensacional_sony_music_live_pedro_paulo_alex_1469002056.jpg",
			 "total_views":"7787783",
			 "total_likes":"56973",
			 "total_dislikes":"2523",
			 "singers":[ 
				{ 
				   "singer_id":"622",
				   "artist_name":"Pedro Paulo & Alex"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"JqUIS2aSTj8"
				}
			 ],
			 "daily_charts":[ 

			 ],
			 "daily_stats":[ 
				{ 
				   "viewCount":"10901",
				   "song_id":"14623",
				   "likeCount":"61",
				   "dislikeCount":"2",
				   "day_checked":"2019-07-01",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"6537",
				   "song_id":"14623",
				   "likeCount":"52",
				   "dislikeCount":"2",
				   "day_checked":"2019-07-02",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"5787",
				   "song_id":"14623",
				   "likeCount":"44",
				   "dislikeCount":"2",
				   "day_checked":"2019-07-03",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"6084",
				   "song_id":"14623",
				   "likeCount":"33",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-04",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"6132",
				   "song_id":"14623",
				   "likeCount":"50",
				   "dislikeCount":"2",
				   "day_checked":"2019-07-05",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"6356",
				   "song_id":"14623",
				   "likeCount":"46",
				   "dislikeCount":"1",
				   "day_checked":"2019-07-06",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"8203",
				   "song_id":"14623",
				   "likeCount":"50",
				   "dislikeCount":"1",
				   "day_checked":"2019-07-07",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"8567",
				   "song_id":"14623",
				   "likeCount":"61",
				   "dislikeCount":"4",
				   "day_checked":"2019-07-08",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"5543",
				   "song_id":"14623",
				   "likeCount":"31",
				   "dislikeCount":"2",
				   "day_checked":"2019-07-09",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"5773",
				   "song_id":"14623",
				   "likeCount":"45",
				   "dislikeCount":"-2",
				   "day_checked":"2019-07-10",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"6626",
				   "song_id":"14623",
				   "likeCount":"53",
				   "dislikeCount":"1",
				   "day_checked":"2019-07-11",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"5915",
				   "song_id":"14623",
				   "likeCount":"32",
				   "dislikeCount":"1",
				   "day_checked":"2019-07-12",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"6543",
				   "song_id":"14623",
				   "likeCount":"41",
				   "dislikeCount":"2",
				   "day_checked":"2019-07-13",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"8330",
				   "song_id":"14623",
				   "likeCount":"52",
				   "dislikeCount":"1",
				   "day_checked":"2019-07-14",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"9807",
				   "song_id":"14623",
				   "likeCount":"52",
				   "dislikeCount":"3",
				   "day_checked":"2019-07-15",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"5891",
				   "song_id":"14623",
				   "likeCount":"40",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-16",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"5382",
				   "song_id":"14623",
				   "likeCount":"39",
				   "dislikeCount":"2",
				   "day_checked":"2019-07-17",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"6079",
				   "song_id":"14623",
				   "likeCount":"47",
				   "dislikeCount":"2",
				   "day_checked":"2019-07-18",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"6452",
				   "song_id":"14623",
				   "likeCount":"65",
				   "dislikeCount":"2",
				   "day_checked":"2019-07-19",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"6780",
				   "song_id":"14623",
				   "likeCount":"28",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-20",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"8756",
				   "song_id":"14623",
				   "likeCount":"52",
				   "dislikeCount":"2",
				   "day_checked":"2019-07-21",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"8699",
				   "song_id":"14623",
				   "likeCount":"42",
				   "dislikeCount":"5",
				   "day_checked":"2019-07-22",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"6321",
				   "song_id":"14623",
				   "likeCount":"56",
				   "dislikeCount":"-1",
				   "day_checked":"2019-07-23",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"5826",
				   "song_id":"14623",
				   "likeCount":"41",
				   "dislikeCount":"3",
				   "day_checked":"2019-07-24",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"6897",
				   "song_id":"14623",
				   "likeCount":"65",
				   "dislikeCount":"1",
				   "day_checked":"2019-07-25",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"6676",
				   "song_id":"14623",
				   "likeCount":"39",
				   "dislikeCount":"1",
				   "day_checked":"2019-07-26",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"7381",
				   "song_id":"14623",
				   "likeCount":"43",
				   "dislikeCount":"5",
				   "day_checked":"2019-07-27",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"8733",
				   "song_id":"14623",
				   "likeCount":"54",
				   "dislikeCount":"0",
				   "day_checked":"2019-07-28",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"10182",
				   "song_id":"14623",
				   "likeCount":"52",
				   "dislikeCount":"2",
				   "day_checked":"2019-07-29",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"5825",
				   "song_id":"14623",
				   "likeCount":"40",
				   "dislikeCount":"3",
				   "day_checked":"2019-07-30",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"5036",
				   "song_id":"14623",
				   "likeCount":"37",
				   "dislikeCount":"3",
				   "day_checked":"2019-07-31",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				},
				{ 
				   "viewCount":"5636",
				   "song_id":"14623",
				   "likeCount":"40",
				   "dislikeCount":"0",
				   "day_checked":"2019-08-01",
				   "trend_name":"Brazil",
				   "trend_id":"31",
				   "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Brazil.png"
				}
			 ]
		  }
	   ],
	   "units":{ 
		  "total":"2000000",
		  "used":"54",
		  "left":1999946,
		  "current_request_consume":6
	   }
	}
