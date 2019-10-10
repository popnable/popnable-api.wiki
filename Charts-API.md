This page describes methods concerning Charts API. Charts API gives you an opportunity to fetch data about thousands of music charts all over the world existing in Popnable repository.

## Quick Overview
* **getDailyChart()** - fetching data about particular daily charts found on Popnable by trend and day.
* **getWeeklyChart()** - fetching data about particular weekly charts found on Popnable by trend and day.
* **getMonthlyChart()** - fetching data about particular monthly charts found on Popnable by trend and day.
* **getYearEndChart()** - fetching data about particular annually charts found on Popnable by trend and day.
* **getArtistChart()** - fetching data about particular artist (monthly) charts found on Popnable by trend and day.


Calling every method consumes a concrete number of units depending on the information that you need to fetch. To see how many units consume these 5 methods, visit [this page](methods).

## Methods
### getDailyChart()

Accepts 2 required parameters. Up to 100 chart entries at once request.

**Required parameters**

* trend (integer)
* day (date)

Look at this URL: https://popnable.com/usa/charts/top-100-songs/2019-10-10

`day` is `2019-10-10` and the `trend` is `233`.

 Response

As expected, the response is JSON-formatted.

The list below describes returned values as result parameter:

**Required values:**

* number_position (integer)
* days_on (integer)
* last_day_position (integer)
* peak_position (integer)
* count_of_views (integer)
* day (date)
* trend_id (integer)
* trend_name (string)
* trend_flag (string)
* song_id (integer)
* singers (array) => [ singer_id (int), artist_name (string), ...]
* song (array) => [ song_name (string), ...]

### Example:
https://popnable.com/api/v2/getDailyChart?key=YOUR-KEY-ID&trend=233&day=2019-10-10

	{ 
	   "error":"",
	   "error_number":"",
	   "response_code":200,
	   "result":[ 
		  { 
			 "number_position":"1",
			 "days_on":"4",
			 "last_day_position":"3",
			 "peak_position":"1",
			 "count_of_views":"3753403",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"219050",
			 "song":{ 
				"song_id":"219050",
				"song_name":"Yes",
				"day_released":"2019-10-07 21:29:41",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_yes_fat_joe_cardi_b_anuel_aa_1570472981.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_yes_fat_joe_cardi_b_anuel_aa_1570472981.jpg",
				"yt_code":"mwwvOwhNF6M"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"5272",
				   "artist_name":"Fat Joe",
				   "day_added":"2016-03-26 20:38:05",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/FatJoe_233.png",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/FatJoe_233.png"
				},
				{ 
				   "singer_id":"6091",
				   "artist_name":"Cardi B",
				   "day_added":"2016-04-26 16:07:07",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/cardi_b_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/cardi_b_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"6926",
				   "artist_name":"Anuel Aa",
				   "day_added":"2016-05-30 14:59:13",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/anuel_aa_puerto_rico_top_50_182.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/anuel_aa_puerto_rico_top_50_182.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"2",
			 "days_on":"7",
			 "last_day_position":"1",
			 "peak_position":"1",
			 "count_of_views":"2952384",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"218454",
			 "song":{ 
				"song_id":"218454",
				"song_name":"Highest In The Room",
				"day_released":"2019-10-04 19:33:25",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_highest_in_the_room_travis_scott_1570217605.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_highest_in_the_room_travis_scott_1570217605.jpg",
				"yt_code":"tfSS1e3kYeo"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"6871",
				   "artist_name":"Travis Scott",
				   "day_added":"2016-05-28 23:32:43",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/travis_scott_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/travis_scott_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"3",
			 "days_on":"2",
			 "last_day_position":"18",
			 "peak_position":"3",
			 "count_of_views":"2648613",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"219265",
			 "song":{ 
				"song_id":"219265",
				"song_name":"Memories",
				"day_released":"2019-10-08 21:30:36",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_memories_maroon_5_1570559436.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_memories_maroon_5_1570559436.jpg",
				"yt_code":"SlPhMPnQ58k"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"11110",
				   "artist_name":"Maroon 5",
				   "day_added":"2016-10-13 16:54:26",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/maroon_5_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/maroon_5_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"4",
			 "days_on":"2",
			 "last_day_position":"13",
			 "peak_position":"4",
			 "count_of_views":"2495711",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"219438",
			 "song":{ 
				"song_id":"219438",
				"song_name":"Graveyard",
				"day_released":"2019-10-08 22:50:48",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_graveyard_halsey_1570564248.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_graveyard_halsey_1570564248.jpg",
				"yt_code":"rPgaYeq9NvI"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"8763",
				   "artist_name":"Halsey",
				   "day_added":"2016-08-01 09:55:13",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/halsey_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/halsey_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"5",
			 "days_on":"12",
			 "last_day_position":"4",
			 "peak_position":"4",
			 "count_of_views":"2288875",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"216670",
			 "song":{ 
				"song_id":"216670",
				"song_name":"Writing On The Wall",
				"day_released":"2019-09-28 09:04:48",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_writing_on_the_wall_french_montana_1569661488.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_writing_on_the_wall_french_montana_1569661488.jpg",
				"yt_code":"VZiVePJCpZI"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"6280",
				   "artist_name":"French Montana",
				   "day_added":"2016-05-06 21:24:14",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/french_montana_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/french_montana_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"6",
			 "days_on":"6",
			 "last_day_position":"2",
			 "peak_position":"1",
			 "count_of_views":"2225906",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"218812",
			 "song":{ 
				"song_id":"218812",
				"song_name":"10,000 Hours",
				"day_released":"2019-10-05 18:38:22",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_10000_hours_dan_shay_justin_bieber_1570300702.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_10000_hours_dan_shay_justin_bieber_1570300702.jpg",
				"yt_code":"Y2E71oe0aSM"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"6328",
				   "artist_name":"Dan + Shay",
				   "day_added":"2016-05-07 22:33:48",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/dan_shay_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/dan_shay_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"7233",
				   "artist_name":"Justin Bieber",
				   "day_added":"2016-06-09 13:37:21",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/justin_bieber_canada_top_50_38.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/justin_bieber_canada_top_50_38.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"7",
			 "days_on":"7",
			 "last_day_position":"5",
			 "peak_position":"2",
			 "count_of_views":"1752266",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"218350",
			 "song":{ 
				"song_id":"218350",
				"song_name":"Bandit",
				"day_released":"2019-10-04 19:01:31",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_bandit_nba_youngboy_juice_wrld_1570215691.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_bandit_nba_youngboy_juice_wrld_1570215691.jpg",
				"yt_code":"Sw5fNI400E4"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"11133",
				   "artist_name":"Nba Youngboy",
				   "day_added":"2016-10-14 15:58:06",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/nba_youngboy_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/nba_youngboy_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"26659",
				   "artist_name":"Juice Wrld",
				   "day_added":"2018-02-27 11:30:25",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/juice_wrld_united_states_top_40_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/juice_wrld_united_states_top_40_233.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"8",
			 "days_on":"27",
			 "last_day_position":"7",
			 "peak_position":"1",
			 "count_of_views":"1738710",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"210234",
			 "song":{ 
				"song_id":"210234",
				"song_name":"Wanted",
				"day_released":"2019-09-07 05:28:35",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_wanted_onerepublic_1567834115.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_wanted_onerepublic_1567834115.jpg",
				"yt_code":"N_qFfQ3xHCw"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"8009",
				   "artist_name":"Onerepublic",
				   "day_added":"2016-07-02 22:04:51",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/onerepublic_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/onerepublic_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"9",
			 "days_on":"34",
			 "last_day_position":"6",
			 "peak_position":"1",
			 "count_of_views":"1577265",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"209834",
			 "song":{ 
				"song_id":"209834",
				"song_name":"Panini",
				"day_released":"2019-09-06 11:03:04",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_panini_lil_nas_x_1567767783.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_panini_lil_nas_x_1567767783.jpg",
				"yt_code":"bXcSLI58-h8"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"42429",
				   "artist_name":"Lil Nas X",
				   "day_added":"2019-04-23 06:38:12",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/lil_nas_x_usa_top_40_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/lil_nas_x_usa_top_40_233.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"10",
			 "days_on":"189",
			 "last_day_position":"8",
			 "peak_position":"1",
			 "count_of_views":"1512756",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"169388",
			 "song":{ 
				"song_id":"169388",
				"song_name":"Bad Guy",
				"day_released":"2019-03-30 07:36:38",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_bad_guy_billie_eilish_1553931398.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_bad_guy_billie_eilish_1553931398.jpg",
				"yt_code":"DyDfgMOUjCI"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"10259",
				   "artist_name":"Billie Eilish",
				   "day_added":"2016-09-14 13:33:07",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/billie_eilish_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/billie_eilish_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"11",
			 "days_on":"339",
			 "last_day_position":"9",
			 "peak_position":"2",
			 "count_of_views":"1280302",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"36775",
			 "song":{ 
				"song_id":"36775",
				"song_name":"Believer",
				"day_released":"2017-03-08 11:52:16",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_believer_imagine_dragons_1488966736.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_believer_imagine_dragons_1488966736.jpg",
				"yt_code":"7wtfhZwyrcc"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"7070",
				   "artist_name":"Imagine Dragons",
				   "day_added":"2016-06-05 12:24:51",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/imagine_dragons_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/imagine_dragons_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"12",
			 "days_on":"340",
			 "last_day_position":"10",
			 "peak_position":"2",
			 "count_of_views":"1221312",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"132917",
			 "song":{ 
				"song_id":"132917",
				"song_name":"Sunflower",
				"day_released":"2018-10-19 06:04:03",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_sunflower_swae_lee_post_malone_1539929043.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_sunflower_swae_lee_post_malone_1539929043.jpg",
				"yt_code":"ApXoWvfEYVU"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"12655",
				   "artist_name":"Swae Lee",
				   "day_added":"2016-12-12 10:50:12",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/swae_lee_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/swae_lee_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"13846",
				   "artist_name":"Post Malone",
				   "day_added":"2017-01-24 11:58:08",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/post_malone_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/post_malone_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"13",
			 "days_on":"36",
			 "last_day_position":"14",
			 "peak_position":"1",
			 "count_of_views":"1137998",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"209407",
			 "song":{ 
				"song_id":"209407",
				"song_name":"Circles",
				"day_released":"2019-09-04 05:49:28",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_circles_post_malone_1567576168.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_circles_post_malone_1567576168.jpg",
				"yt_code":"wXhTHyIgQ_U"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"13846",
				   "artist_name":"Post Malone",
				   "day_added":"2017-01-24 11:58:08",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/post_malone_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/post_malone_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"14",
			 "days_on":"21",
			 "last_day_position":"15",
			 "peak_position":"7",
			 "count_of_views":"1109445",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"157572",
			 "song":{ 
				"song_id":"157572",
				"song_name":"What A Time",
				"day_released":"2019-02-08 13:29:04",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_what_a_time_niall_horan_julia_michaels_1549632544.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_what_a_time_niall_horan_julia_michaels_1549632544.jpg",
				"yt_code":"bPYefBD1Rzs"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"3529",
				   "artist_name":"Niall Horan",
				   "day_added":"2015-12-20 12:26:25",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/NiallHoran_102.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/NiallHoran_102.jpeg"
				},
				{ 
				   "singer_id":"10932",
				   "artist_name":"Julia Michaels",
				   "day_added":"2016-10-06 16:13:06",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/julia_michaels_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/julia_michaels_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"15",
			 "days_on":"88",
			 "last_day_position":"12",
			 "peak_position":"5",
			 "count_of_views":"1088236",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"196500",
			 "song":{ 
				"song_id":"196500",
				"song_name":"Dollar",
				"day_released":"2019-07-13 07:26:10",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_dollar_becky_g_mike_towers_1563002769.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_dollar_becky_g_mike_towers_1563002769.jpg",
				"yt_code":"ngJwy17OiAM"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"7790",
				   "artist_name":"Becky G",
				   "day_added":"2016-06-25 22:11:03",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/becky_g_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/becky_g_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"11785",
				   "artist_name":"Myke Towers",
				   "day_added":"2016-11-09 09:39:35",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/mike_towers_puerto_rico_top_50_182.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/mike_towers_puerto_rico_top_50_182.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"16",
			 "days_on":"340",
			 "last_day_position":"11",
			 "peak_position":"1",
			 "count_of_views":"1047557",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"130997",
			 "song":{ 
				"song_id":"130997",
				"song_name":"Taki Taki",
				"day_released":"2018-10-10 07:10:47",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_taki_taki_dj_snake_cardi_b_ozuna_selena_gomez_1539155447.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_taki_taki_dj_snake_cardi_b_ozuna_selena_gomez_1539155447.jpg",
				"yt_code":"ixkoVwKQaJg"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"3514",
				   "artist_name":"Dj Snake",
				   "day_added":"2015-12-19 18:22:44",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/DJSnake_75.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/DJSnake_75.jpeg"
				},
				{ 
				   "singer_id":"6091",
				   "artist_name":"Cardi B",
				   "day_added":"2016-04-26 16:07:07",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/cardi_b_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/cardi_b_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"6895",
				   "artist_name":"Ozuna",
				   "day_added":"2016-05-30 13:24:56",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/ozuna_puerto_rico_top_50_182.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/ozuna_puerto_rico_top_50_182.jpeg"
				},
				{ 
				   "singer_id":"7158",
				   "artist_name":"Selena Gomez",
				   "day_added":"2016-06-07 16:05:17",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/selena_gomez_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/selena_gomez_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"17",
			 "days_on":"13",
			 "last_day_position":"16",
			 "peak_position":"2",
			 "count_of_views":"1035110",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"216058",
			 "song":{ 
				"song_id":"216058",
				"song_name":"House Arrest Tingz",
				"day_released":"2019-09-27 08:30:28",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_house_arrest_tingz_nba_youngboy_1569573028.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_house_arrest_tingz_nba_youngboy_1569573028.jpg",
				"yt_code":"ALimx-H8C6s"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"11133",
				   "artist_name":"Nba Youngboy",
				   "day_added":"2016-10-14 15:58:06",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/nba_youngboy_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/nba_youngboy_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"18",
			 "days_on":"82",
			 "last_day_position":"19",
			 "peak_position":"6",
			 "count_of_views":"913771",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"198216",
			 "song":{ 
				"song_id":"198216",
				"song_name":"Old Town Road",
				"day_released":"2019-07-20 07:44:49",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_old_town_road_billy_ray_cyrus_lil_nas_x_1563608688.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_old_town_road_billy_ray_cyrus_lil_nas_x_1563608688.jpg",
				"yt_code":"r7qovpFAGrQ"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"41869",
				   "artist_name":"Billy Ray Cyrus",
				   "day_added":"2019-04-06 05:25:42",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/billy_ray_cyrus_usa_top_40_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/billy_ray_cyrus_usa_top_40_233.jpg"
				},
				{ 
				   "singer_id":"42429",
				   "artist_name":"Lil Nas X",
				   "day_added":"2019-04-23 06:38:12",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/lil_nas_x_usa_top_40_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/lil_nas_x_usa_top_40_233.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"19",
			 "days_on":"340",
			 "last_day_position":"20",
			 "peak_position":"3",
			 "count_of_views":"907261",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"99855",
			 "song":{ 
				"song_id":"99855",
				"song_name":"Lovely",
				"day_released":"2018-04-27 06:49:04",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_lovely_billie_eilish_khalid_1524811744.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_lovely_billie_eilish_khalid_1524811744.jpg",
				"yt_code":"V1Pl8CzNzCw"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"10259",
				   "artist_name":"Billie Eilish",
				   "day_added":"2016-09-14 13:33:07",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/billie_eilish_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/billie_eilish_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"14934",
				   "artist_name":"Khalid",
				   "day_added":"2017-02-23 14:59:03",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/khalid_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/khalid_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"20",
			 "days_on":"339",
			 "last_day_position":"21",
			 "peak_position":"1",
			 "count_of_views":"906471",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"106142",
			 "song":{ 
				"song_id":"106142",
				"song_name":"Girls Like You",
				"day_released":"2018-06-01 10:40:45",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_girls_like_you_cardi_b_maroon_5_1527849645.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_girls_like_you_cardi_b_maroon_5_1527849645.jpg",
				"yt_code":"aJOTlE1K90k"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"6091",
				   "artist_name":"Cardi B",
				   "day_added":"2016-04-26 16:07:07",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/cardi_b_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/cardi_b_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"11110",
				   "artist_name":"Maroon 5",
				   "day_added":"2016-10-13 16:54:26",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/maroon_5_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/maroon_5_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"21",
			 "days_on":"53",
			 "last_day_position":"17",
			 "peak_position":"5",
			 "count_of_views":"899381",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"201756",
			 "song":{ 
				"song_id":"201756",
				"song_name":"Right Back",
				"day_released":"2019-08-03 05:24:22",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_right_back_a_boogie_wit_da_hoodie_khalid_1564809862.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_right_back_a_boogie_wit_da_hoodie_khalid_1564809862.jpg",
				"yt_code":"rbHIDVVTSNA"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"11519",
				   "artist_name":"A-Boogie Wit Da Hoodie",
				   "day_added":"2016-10-28 11:23:01",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/a_boogie_wit_da_hoodie_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/a_boogie_wit_da_hoodie_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"14934",
				   "artist_name":"Khalid",
				   "day_added":"2017-02-23 14:59:03",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/khalid_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/khalid_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"22",
			 "days_on":"258",
			 "last_day_position":"22",
			 "peak_position":"1",
			 "count_of_views":"855069",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"153562",
			 "song":{ 
				"song_id":"153562",
				"song_name":"7 Rings",
				"day_released":"2019-01-19 09:18:33",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_7_rings_ariana_grande_1547889513.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_7_rings_ariana_grande_1547889513.jpg",
				"yt_code":"QYh6mYIJG2Y"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"7020",
				   "artist_name":"Ariana Grande",
				   "day_added":"2016-06-02 11:17:24",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/ariana_grande_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/ariana_grande_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"23",
			 "days_on":"335",
			 "last_day_position":"24",
			 "peak_position":"1",
			 "count_of_views":"821630",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"128293",
			 "song":{ 
				"song_id":"128293",
				"song_name":"Shallow (A Star Is Born)",
				"day_released":"2018-09-28 06:02:52",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_shallow_a_star_is_born_lady_gaga_1538114572.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_shallow_a_star_is_born_lady_gaga_1538114572.jpg",
				"yt_code":"bo_efYhYU2A"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"10104",
				   "artist_name":"Lady Gaga",
				   "day_added":"2016-09-10 10:23:45",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/lady_gaga_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/lady_gaga_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"24",
			 "days_on":"140",
			 "last_day_position":"25",
			 "peak_position":"1",
			 "count_of_views":"812849",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"181137",
			 "song":{ 
				"song_id":"181137",
				"song_name":"Old Town Road",
				"day_released":"2019-05-18 06:05:06",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_old_town_road_billy_ray_cyrus_lil_nas_x_1558159506.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_old_town_road_billy_ray_cyrus_lil_nas_x_1558159506.jpg",
				"yt_code":"w2Ov5jzm3j8"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"41869",
				   "artist_name":"Billy Ray Cyrus",
				   "day_added":"2019-04-06 05:25:42",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/billy_ray_cyrus_usa_top_40_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/billy_ray_cyrus_usa_top_40_233.jpg"
				},
				{ 
				   "singer_id":"42429",
				   "artist_name":"Lil Nas X",
				   "day_added":"2019-04-23 06:38:12",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/lil_nas_x_usa_top_40_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/lil_nas_x_usa_top_40_233.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"25",
			 "days_on":"138",
			 "last_day_position":"26",
			 "peak_position":"4",
			 "count_of_views":"804686",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"182260",
			 "song":{ 
				"song_id":"182260",
				"song_name":"Ransom",
				"day_released":"2019-05-23 06:48:07",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_ransom_lil_tecca_1558594087.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_ransom_lil_tecca_1558594087.jpg",
				"yt_code":"1XzY2ij_vL4"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"43543",
				   "artist_name":"Lil Tecca",
				   "day_added":"2019-05-23 06:47:58",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/lil_tecca_usa_top_40_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/lil_tecca_usa_top_40_233.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"26",
			 "days_on":"10",
			 "last_day_position":"28",
			 "peak_position":"22",
			 "count_of_views":"788326",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"216690",
			 "song":{ 
				"song_id":"216690",
				"song_name":"Bezerk",
				"day_released":"2019-09-28 09:06:50",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_bezerk_aap_ferg_big_sean_1569661609.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_bezerk_aap_ferg_big_sean_1569661609.jpg",
				"yt_code":"oak7VyEHvro"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"6206",
				   "artist_name":"A$Ap Ferg",
				   "day_added":"2016-05-01 19:49:02",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/aap_ferg_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/aap_ferg_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"12669",
				   "artist_name":"Big Sean",
				   "day_added":"2016-12-13 16:25:24",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/big_sean_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/big_sean_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"27",
			 "days_on":"25",
			 "last_day_position":"27",
			 "peak_position":"1",
			 "count_of_views":"781501",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"211798",
			 "song":{ 
				"song_id":"211798",
				"song_name":"Don\u2019T Call Me Angel (Charlie\u2019S Angels)",
				"day_released":"2019-09-14 07:33:00",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_dont_call_me_angel_charlies_angels_ariana_grande_lana_del_rey_miley_cyrus_1568446380.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_dont_call_me_angel_charlies_angels_ariana_grande_lana_del_rey_miley_cyrus_1568446380.jpg",
				"yt_code":"leopt__ATR0"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"7020",
				   "artist_name":"Ariana Grande",
				   "day_added":"2016-06-02 11:17:24",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/ariana_grande_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/ariana_grande_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"14842",
				   "artist_name":"Lana Del Rey",
				   "day_added":"2017-02-21 17:27:23",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/lana_del_rey_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/lana_del_rey_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"17481",
				   "artist_name":"Miley Cyrus",
				   "day_added":"2017-05-12 14:39:46",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/miley_cyrus_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/miley_cyrus_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"28",
			 "days_on":"9",
			 "last_day_position":"30",
			 "peak_position":"10",
			 "count_of_views":"777839",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"217817",
			 "song":{ 
				"song_id":"217817",
				"song_name":"Ballin\u2019",
				"day_released":"2019-10-02 20:58:38",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_ballin_dj_mustard_roddy_ricch_1570049918.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_ballin_dj_mustard_roddy_ricch_1570049918.jpg",
				"yt_code":"YS0h2-hy9rw"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"7184",
				   "artist_name":"Dj Mustard",
				   "day_added":"2016-06-08 10:45:39",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/dj_mustard_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/dj_mustard_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"35599",
				   "artist_name":"Roddy Ricch",
				   "day_added":"2018-10-30 05:56:17",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/roddy_ricch_usa_top_40_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/roddy_ricch_usa_top_40_233.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"29",
			 "days_on":"340",
			 "last_day_position":"34",
			 "peak_position":"18",
			 "count_of_views":"771792",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"12640",
			 "song":{ 
				"song_id":"12640",
				"song_name":"Heathens",
				"day_released":"2016-06-22 13:15:22",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_heathens_twenty_one_pilots_1466590521.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_heathens_twenty_one_pilots_1466590521.jpg",
				"yt_code":"UprcpdwuwCg"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"7562",
				   "artist_name":"Twenty One Pilots",
				   "day_added":"2016-06-20 15:18:38",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/twenty_one_pilots_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/twenty_one_pilots_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"30",
			 "days_on":"7",
			 "last_day_position":"23",
			 "peak_position":"18",
			 "count_of_views":"730335",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"218125",
			 "song":{ 
				"song_id":"218125",
				"song_name":"Good Thing",
				"day_released":"2019-10-03 18:49:23",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_good_thing_zedd_kehlani_zedd_1570128563.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_good_thing_zedd_kehlani_zedd_1570128563.jpg",
				"yt_code":"CMla2ZIz7-4"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"1375",
				   "artist_name":"Zedd",
				   "day_added":"2015-08-10 13:44:54",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/Zedd_191.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/Zedd_191.jpeg"
				},
				{ 
				   "singer_id":"9288",
				   "artist_name":"Kehlani",
				   "day_added":"2016-08-19 13:13:35",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/kehlani_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/kehlani_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"10674",
				   "artist_name":"Zedd",
				   "day_added":"2016-09-28 10:56:00",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/zedd_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/zedd_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"31",
			 "days_on":"5",
			 "last_day_position":"43",
			 "peak_position":"31",
			 "count_of_views":"727393",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"216687",
			 "song":{ 
				"song_id":"216687",
				"song_name":"Wave",
				"day_released":"2019-09-28 09:06:15",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_wave_meghan_trainor_1569661575.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_wave_meghan_trainor_1569661575.jpg",
				"yt_code":"Anhmuwot5rI"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"6434",
				   "artist_name":"Meghan Trainor",
				   "day_added":"2016-05-11 14:53:36",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/meghan_trainor_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/meghan_trainor_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"32",
			 "days_on":"341",
			 "last_day_position":"31",
			 "peak_position":"5",
			 "count_of_views":"726761",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"44102",
			 "song":{ 
				"song_id":"44102",
				"song_name":"Thunder",
				"day_released":"2017-05-03 19:38:34",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_thunder_imagine_dragons_1493840314.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_thunder_imagine_dragons_1493840314.jpg",
				"yt_code":"fKopy74weus"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"7070",
				   "artist_name":"Imagine Dragons",
				   "day_added":"2016-06-05 12:24:51",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/imagine_dragons_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/imagine_dragons_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"33",
			 "days_on":"67",
			 "last_day_position":"33",
			 "peak_position":"1",
			 "count_of_views":"722656",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"201891",
			 "song":{ 
				"song_id":"201891",
				"song_name":"Queen Of Mean",
				"day_released":"2019-08-04 07:16:04",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_queen_of_mean_sarah_jeffery_1564902963.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_queen_of_mean_sarah_jeffery_1564902963.jpg",
				"yt_code":"r9o1QS-itsU"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"46093",
				   "artist_name":"Sarah Jeffery",
				   "day_added":"2019-08-04 07:15:55",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/sarah_jeffery_usa_top_100_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/sarah_jeffery_usa_top_100_233.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"34",
			 "days_on":"336",
			 "last_day_position":"29",
			 "peak_position":"4",
			 "count_of_views":"690349",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"103530",
			 "song":{ 
				"song_id":"103530",
				"song_name":"Taste",
				"day_released":"2018-05-17 06:50:42",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_taste_tyga_offset_1526539842.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_taste_tyga_offset_1526539842.jpg",
				"yt_code":"LjxulQ1bEWg"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"6953",
				   "artist_name":"Tyga",
				   "day_added":"2016-05-31 16:29:55",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/tyga_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/tyga_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"12309",
				   "artist_name":"Offset",
				   "day_added":"2016-11-29 14:24:03",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/offset_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/offset_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"35",
			 "days_on":"210",
			 "last_day_position":"36",
			 "peak_position":"1",
			 "count_of_views":"689783",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"45563",
			 "song":{ 
				"song_id":"45563",
				"song_name":"Bon App\u00e9tit",
				"day_released":"2017-05-13 11:25:04",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_bon_appetit_migos_katy_perry_1494674704.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_bon_appetit_migos_katy_perry_1494674704.jpg",
				"yt_code":"dPI-mRFEIH0"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"6515",
				   "artist_name":"Migos",
				   "day_added":"2016-05-14 10:55:46",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/migos_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/migos_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"8482",
				   "artist_name":"Katy Perry",
				   "day_added":"2016-07-18 11:42:26",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/katy_perry_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/katy_perry_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"36",
			 "days_on":"6",
			 "last_day_position":"32",
			 "peak_position":"31",
			 "count_of_views":"682600",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"216060",
			 "song":{ 
				"song_id":"216060",
				"song_name":"Fendi",
				"day_released":"2019-09-27 08:30:58",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_fendi_nicki_minaj_pnb_rock_murda_beatz_1569573058.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_fendi_nicki_minaj_pnb_rock_murda_beatz_1569573058.jpg",
				"yt_code":"0gIcVVVN8O0"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"9687",
				   "artist_name":"Nicki Minaj",
				   "day_added":"2016-08-30 16:51:01",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/nicki_minaj_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/nicki_minaj_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"11284",
				   "artist_name":"Pnb Rock",
				   "day_added":"2016-10-19 16:17:10",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/pnb_rock_united_states_top_50_233.png",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/pnb_rock_united_states_top_50_233.png"
				},
				{ 
				   "singer_id":"13642",
				   "artist_name":"Murda Beatz",
				   "day_added":"2017-01-18 09:46:32",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/murda_beatz_canada_top_50_38.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/murda_beatz_canada_top_50_38.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"37",
			 "days_on":"1",
			 "last_day_position":"0",
			 "peak_position":"37",
			 "count_of_views":"671180",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"212767",
			 "song":{ 
				"song_id":"212767",
				"song_name":"We Getting Money",
				"day_released":"2019-09-17 09:56:41",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_we_getting_money_sheff_g_1568714200.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_we_getting_money_sheff_g_1568714200.jpg",
				"yt_code":"2tA4HSgTY8o"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"47787",
				   "artist_name":"Sheff G",
				   "day_added":"2019-09-15 07:44:31",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/sheff_g_usa_top_100_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/sheff_g_usa_top_100_233.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"38",
			 "days_on":"338",
			 "last_day_position":"37",
			 "peak_position":"5",
			 "count_of_views":"660895",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"86915",
			 "song":{ 
				"song_id":"86915",
				"song_name":"Friends",
				"day_released":"2018-02-17 07:59:52",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_friends_anne_marie_marshmello_1518854392.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_friends_anne_marie_marshmello_1518854392.jpg",
				"yt_code":"jzD_yyEcp0M"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"8436",
				   "artist_name":"Anne-Marie",
				   "day_added":"2016-07-15 15:19:24",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/anne_marie_united_kingdom_top_50_232.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/anne_marie_united_kingdom_top_50_232.jpeg"
				},
				{ 
				   "singer_id":"9745",
				   "artist_name":"Marshmello",
				   "day_added":"2016-09-02 12:10:18",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/marshmello_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/marshmello_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"39",
			 "days_on":"336",
			 "last_day_position":"39",
			 "peak_position":"3",
			 "count_of_views":"658050",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"134503",
			 "song":{ 
				"song_id":"134503",
				"song_name":"When The Party's Over",
				"day_released":"2018-10-26 06:22:19",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_when_the_partys_over_billie_eilish_1540534939.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_when_the_partys_over_billie_eilish_1540534939.jpg",
				"yt_code":"pbMwTqkKSps"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"10259",
				   "artist_name":"Billie Eilish",
				   "day_added":"2016-09-14 13:33:07",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/billie_eilish_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/billie_eilish_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"40",
			 "days_on":"339",
			 "last_day_position":"38",
			 "peak_position":"6",
			 "count_of_views":"655457",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"15432",
			 "song":{ 
				"song_id":"15432",
				"song_name":"We Don't Talk Anymore",
				"day_released":"2016-08-04 13:46:19",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_we_dont_talk_anymore_charlie_puth_selena_gomez_1470307578.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_we_dont_talk_anymore_charlie_puth_selena_gomez_1470307578.jpg",
				"yt_code":"3AtDnEC4zak"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"5449",
				   "artist_name":"Charlie Puth",
				   "day_added":"2016-03-30 22:52:07",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/CharliePuth_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/CharliePuth_233.jpeg"
				},
				{ 
				   "singer_id":"7158",
				   "artist_name":"Selena Gomez",
				   "day_added":"2016-06-07 16:05:17",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/selena_gomez_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/selena_gomez_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"41",
			 "days_on":"324",
			 "last_day_position":"35",
			 "peak_position":"3",
			 "count_of_views":"648418",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"132489",
			 "song":{ 
				"song_id":"132489",
				"song_name":"Girls Like You (Volume 2)",
				"day_released":"2018-10-17 06:04:25",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_girls_like_you_volume_2_cardi_b_maroon_5_1539756265.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_girls_like_you_volume_2_cardi_b_maroon_5_1539756265.jpg",
				"yt_code":"cBVGlBWQzuc"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"6091",
				   "artist_name":"Cardi B",
				   "day_added":"2016-04-26 16:07:07",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/cardi_b_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/cardi_b_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"11110",
				   "artist_name":"Maroon 5",
				   "day_added":"2016-10-13 16:54:26",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/maroon_5_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/maroon_5_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"42",
			 "days_on":"6",
			 "last_day_position":"51",
			 "peak_position":"42",
			 "count_of_views":"623563",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"216708",
			 "song":{ 
				"song_id":"216708",
				"song_name":"Raw Shit",
				"day_released":"2019-09-28 09:11:34",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_raw_shit_migos_dababy_1569661894.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_raw_shit_migos_dababy_1569661894.jpg",
				"yt_code":"EIruPvj3D3Y"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"6515",
				   "artist_name":"Migos",
				   "day_added":"2016-05-14 10:55:46",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/migos_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/migos_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"40629",
				   "artist_name":"Dababy",
				   "day_added":"2019-03-02 17:11:43",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/dababy_usa_top_40_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/dababy_usa_top_40_233.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"43",
			 "days_on":"1",
			 "last_day_position":"0",
			 "peak_position":"43",
			 "count_of_views":"608973",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"219612",
			 "song":{ 
				"song_id":"219612",
				"song_name":"Jt First Day Out",
				"day_released":"2019-10-09 22:53:12",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_jt_first_day_out_city_girls_1570650792.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_jt_first_day_out_city_girls_1570650792.jpg",
				"yt_code":"Gbeq4OxsNeU"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"25091",
				   "artist_name":"City Girls",
				   "day_added":"2018-01-09 07:58:32",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/city_girls_united_states_top_40_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/city_girls_united_states_top_40_233.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"44",
			 "days_on":"18",
			 "last_day_position":"44",
			 "peak_position":"7",
			 "count_of_views":"608145",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"214566",
			 "song":{ 
				"song_id":"214566",
				"song_name":"Intro",
				"day_released":"2019-09-22 08:06:56",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_intro_dababy_1569139616.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_intro_dababy_1569139616.jpg",
				"yt_code":"ce1lTmRtIkM"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"40629",
				   "artist_name":"Dababy",
				   "day_added":"2019-03-02 17:11:43",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/dababy_usa_top_40_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/dababy_usa_top_40_233.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"45",
			 "days_on":"326",
			 "last_day_position":"40",
			 "peak_position":"3",
			 "count_of_views":"601568",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"138300",
			 "song":{ 
				"song_id":"138300",
				"song_name":"Better",
				"day_released":"2018-11-10 10:54:21",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_better_khalid_1541847261.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_better_khalid_1541847261.jpg",
				"yt_code":"x3bfa3DZ8JM"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"14934",
				   "artist_name":"Khalid",
				   "day_added":"2017-02-23 14:59:03",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/khalid_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/khalid_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"46",
			 "days_on":"5",
			 "last_day_position":"49",
			 "peak_position":"46",
			 "count_of_views":"598696",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"216700",
			 "song":{ 
				"song_id":"216700",
				"song_name":"Slide",
				"day_released":"2019-09-28 09:09:38",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_slide_yg_her_1569661778.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_slide_yg_her_1569661778.jpg",
				"yt_code":"aAfRJNBANeI"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"5918",
				   "artist_name":"Yg",
				   "day_added":"2016-04-19 11:48:50",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/yg_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/yg_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"24684",
				   "artist_name":"H.e.r.",
				   "day_added":"2017-12-22 08:02:17",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/her_united_states_top_40_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/her_united_states_top_40_233.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"47",
			 "days_on":"339",
			 "last_day_position":"41",
			 "peak_position":"19",
			 "count_of_views":"595595",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"15178",
			 "song":{ 
				"song_id":"15178",
				"song_name":"Closer",
				"day_released":"2016-08-01 10:03:34",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_closer_the_chainsmokers_halsey_1470035014.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_closer_the_chainsmokers_halsey_1470035014.jpg",
				"yt_code":"PT2_F-1esPk"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"6137",
				   "artist_name":"The Chainsmokers",
				   "day_added":"2016-04-28 14:55:39",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/the_chainsmokers_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/the_chainsmokers_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"8763",
				   "artist_name":"Halsey",
				   "day_added":"2016-08-01 09:55:13",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/halsey_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/halsey_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"48",
			 "days_on":"338",
			 "last_day_position":"42",
			 "peak_position":"7",
			 "count_of_views":"583978",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"129259",
			 "song":{ 
				"song_id":"129259",
				"song_name":"Moonlight",
				"day_released":"2018-10-02 05:57:06",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_moonlight_xxxtentacion_1538459825.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_moonlight_xxxtentacion_1538459825.jpg",
				"yt_code":"GX8Hg6kWQYI"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"16697",
				   "artist_name":"Xxxtentacion",
				   "day_added":"2017-04-19 08:21:37",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/xxxtentacion_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/xxxtentacion_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"49",
			 "days_on":"339",
			 "last_day_position":"46",
			 "peak_position":"30",
			 "count_of_views":"576082",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"36140",
			 "song":{ 
				"song_id":"36140",
				"song_name":"That\u2019S What I Like",
				"day_released":"2017-03-03 08:57:05",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_thats_what_i_like_bruno_mars_1488524225.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_thats_what_i_like_bruno_mars_1488524225.jpg",
				"yt_code":"PMivT7MJ41M"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"11040",
				   "artist_name":"Bruno Mars",
				   "day_added":"2016-10-10 23:08:34",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/bruno_mars_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/bruno_mars_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"50",
			 "days_on":"338",
			 "last_day_position":"45",
			 "peak_position":"3",
			 "count_of_views":"557080",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"127643",
			 "song":{ 
				"song_id":"127643",
				"song_name":"Happier",
				"day_released":"2018-09-25 08:38:13",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_happier_bastille_marshmello_1537864693.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_happier_bastille_marshmello_1537864693.jpg",
				"yt_code":"m7Bc3pLyij0"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"8339",
				   "artist_name":"Bastille",
				   "day_added":"2016-07-13 10:13:26",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/bastille_united_kingdom_top_50_232.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/bastille_united_kingdom_top_50_232.jpeg"
				},
				{ 
				   "singer_id":"9745",
				   "artist_name":"Marshmello",
				   "day_added":"2016-09-02 12:10:18",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/marshmello_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/marshmello_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"51",
			 "days_on":"340",
			 "last_day_position":"47",
			 "peak_position":"7",
			 "count_of_views":"549714",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"9604",
			 "song":{ 
				"song_id":"9604",
				"song_name":"Don't Let Me Down",
				"day_released":"2016-04-30 20:05:04",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_dont_let_me_down_the_chainsmokers_1462035904.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_dont_let_me_down_the_chainsmokers_1462035904.jpg",
				"yt_code":"Io0fBr1XBUA"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"6137",
				   "artist_name":"The Chainsmokers",
				   "day_added":"2016-04-28 14:55:39",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/the_chainsmokers_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/the_chainsmokers_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"52",
			 "days_on":"330",
			 "last_day_position":"55",
			 "peak_position":"7",
			 "count_of_views":"542345",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"135461",
			 "song":{ 
				"song_id":"135461",
				"song_name":"Without Me",
				"day_released":"2018-10-30 05:59:42",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_without_me_halsey_1540879182.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_without_me_halsey_1540879182.jpg",
				"yt_code":"ZAfAud_M_mg"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"8763",
				   "artist_name":"Halsey",
				   "day_added":"2016-08-01 09:55:13",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/halsey_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/halsey_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"53",
			 "days_on":"97",
			 "last_day_position":"48",
			 "peak_position":"38",
			 "count_of_views":"517417",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"194443",
			 "song":{ 
				"song_id":"194443",
				"song_name":"Love The Way You Lie",
				"day_released":"2010-08-05 19:09:46",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_love_the_way_you_lie_rihanna_eminem_1562313361.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_love_the_way_you_lie_rihanna_eminem_1562313361.jpg",
				"yt_code":"uelHwf8o7_U"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"7495",
				   "artist_name":"Rihanna",
				   "day_added":"2016-06-17 15:01:36",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/rihanna_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/rihanna_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"10603",
				   "artist_name":"Eminem",
				   "day_added":"2016-09-24 17:51:38",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/eminem_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/eminem_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"54",
			 "days_on":"182",
			 "last_day_position":"54",
			 "peak_position":"25",
			 "count_of_views":"515696",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"139279",
			 "song":{ 
				"song_id":"139279",
				"song_name":"Comethru",
				"day_released":"2018-11-14 07:03:28",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_comethru_jeremy_zucker_1542179008.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_comethru_jeremy_zucker_1542179008.jpg",
				"yt_code":"jO2viLEW-1A"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"22805",
				   "artist_name":"Jeremy Zucker",
				   "day_added":"2017-10-28 10:13:17",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/jeremy_zucker_united_states_top_50_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/jeremy_zucker_united_states_top_50_233.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"55",
			 "days_on":"25",
			 "last_day_position":"71",
			 "peak_position":"2",
			 "count_of_views":"512774",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"208842",
			 "song":{ 
				"song_id":"208842",
				"song_name":"Morir Solo",
				"day_released":"2019-08-31 11:10:51",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_morir_solo_prince_royce_1567249851.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_morir_solo_prince_royce_1567249851.jpg",
				"yt_code":"8E4Y37YSedk"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"11032",
				   "artist_name":"Prince Royce",
				   "day_added":"2016-10-10 22:18:54",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/prince_royce_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/prince_royce_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"56",
			 "days_on":"46",
			 "last_day_position":"61",
			 "peak_position":"18",
			 "count_of_views":"501130",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"206608",
			 "song":{ 
				"song_id":"206608",
				"song_name":"F.n",
				"day_released":"2019-08-23 05:17:35",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_fn_lil_tjay_1566537455.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_fn_lil_tjay_1566537455.jpg",
				"yt_code":"R9RtTGzs5EE"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"34157",
				   "artist_name":"Lil Tjay",
				   "day_added":"2018-09-25 08:50:31",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/lil_tjay_united_states_top_40_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/lil_tjay_united_states_top_40_233.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"57",
			 "days_on":"2",
			 "last_day_position":"89",
			 "peak_position":"57",
			 "count_of_views":"500731",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"216696",
			 "song":{ 
				"song_id":"216696",
				"song_name":"Lonely",
				"day_released":"2019-09-28 09:08:32",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_lonely_noah_cyrus_1569661712.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_lonely_noah_cyrus_1569661712.jpg",
				"yt_code":"vIMm-Ebedz4"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"14717",
				   "artist_name":"Noah Cyrus",
				   "day_added":"2017-02-18 07:59:57",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/noah_cyrus_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/noah_cyrus_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"58",
			 "days_on":"73",
			 "last_day_position":"57",
			 "peak_position":"1",
			 "count_of_views":"494939",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"199261",
			 "song":{ 
				"song_id":"199261",
				"song_name":"Birds",
				"day_released":"2019-07-25 07:55:19",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_birds_imagine_dragons_1564041319.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_birds_imagine_dragons_1564041319.jpg",
				"yt_code":"vOXZkm9p_zY"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"7070",
				   "artist_name":"Imagine Dragons",
				   "day_added":"2016-06-05 12:24:51",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/imagine_dragons_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/imagine_dragons_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"59",
			 "days_on":"123",
			 "last_day_position":"53",
			 "peak_position":"3",
			 "count_of_views":"492882",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"187829",
			 "song":{ 
				"song_id":"187829",
				"song_name":"No Guidance",
				"day_released":"2019-06-09 06:25:59",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_no_guidance_chris_brown_drake_1560061559.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_no_guidance_chris_brown_drake_1560061559.jpg",
				"yt_code":"oOni4BMeMp0"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"5605",
				   "artist_name":"Chris Brown",
				   "day_added":"2016-04-08 12:55:57",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/ChrisBrown_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/ChrisBrown_233.jpeg"
				},
				{ 
				   "singer_id":"6922",
				   "artist_name":"Drake",
				   "day_added":"2016-05-30 14:48:48",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/drake_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/drake_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"60",
			 "days_on":"6",
			 "last_day_position":"59",
			 "peak_position":"59",
			 "count_of_views":"492149",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"218313",
			 "song":{ 
				"song_id":"218313",
				"song_name":"Celebration",
				"day_released":"2019-10-04 18:50:50",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_celebration_akon_farruko_maffio_1570215050.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_celebration_akon_farruko_maffio_1570215050.jpg",
				"yt_code":"12MkmNKRYu4"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"5616",
				   "artist_name":"Akon",
				   "day_added":"2016-04-08 13:13:40",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/AKON_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/AKON_233.jpeg"
				},
				{ 
				   "singer_id":"8979",
				   "artist_name":"Farruko",
				   "day_added":"2016-08-08 17:10:06",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/farruko_puerto_rico_top_50_182.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/farruko_puerto_rico_top_50_182.jpeg"
				},
				{ 
				   "singer_id":"11317",
				   "artist_name":"Maffio",
				   "day_added":"2016-10-20 13:44:35",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/maffio_dominican_republic_top_50_61.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/maffio_dominican_republic_top_50_61.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"61",
			 "days_on":"5",
			 "last_day_position":"62",
			 "peak_position":"58",
			 "count_of_views":"489911",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"205380",
			 "song":{ 
				"song_id":"205380",
				"song_name":"Next Up",
				"day_released":"2019-08-17 07:10:06",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_next_up_tee_grizzley_sada_baby_1566025806.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_next_up_tee_grizzley_sada_baby_1566025806.jpg",
				"yt_code":"Nu870571xnk"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"12501",
				   "artist_name":"Tee Grizzley",
				   "day_added":"2016-12-06 17:22:05",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/tee_grizzley_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/tee_grizzley_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"21915",
				   "artist_name":"Sada Baby",
				   "day_added":"2017-10-07 08:44:30",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/sada_baby_united_states_top_50_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/sada_baby_united_states_top_50_233.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"62",
			 "days_on":"35",
			 "last_day_position":"60",
			 "peak_position":"1",
			 "count_of_views":"488238",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"209608",
			 "song":{ 
				"song_id":"209608",
				"song_name":"All The Good Girls Go To Hell",
				"day_released":"2019-09-05 06:34:03",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_all_the_good_girls_go_to_hell_billie_eilish_1567665243.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_all_the_good_girls_go_to_hell_billie_eilish_1567665243.jpg",
				"yt_code":"-PZsSWwc9xA"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"10259",
				   "artist_name":"Billie Eilish",
				   "day_added":"2016-09-14 13:33:07",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/billie_eilish_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/billie_eilish_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"63",
			 "days_on":"1",
			 "last_day_position":"0",
			 "peak_position":"63",
			 "count_of_views":"486356",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"218699",
			 "song":{ 
				"song_id":"218699",
				"song_name":"Long Money",
				"day_released":"2019-10-05 17:58:19",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_long_money_peewee_longway_money_man_1570298298.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_long_money_peewee_longway_money_man_1570298298.jpg",
				"yt_code":"0-T3Iy8Iw3I"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"7295",
				   "artist_name":"Peewee Longway",
				   "day_added":"2016-06-11 21:39:50",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/peewee_longway_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/peewee_longway_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"16457",
				   "artist_name":"Money Man",
				   "day_added":"2017-04-13 12:31:54",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/money_man_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/money_man_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"64",
			 "days_on":"40",
			 "last_day_position":"66",
			 "peak_position":"11",
			 "count_of_views":"476817",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"208840",
			 "song":{ 
				"song_id":"208840",
				"song_name":"Heat",
				"day_released":"2019-08-31 11:10:22",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_heat_chris_brown_gunna_1567249822.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_heat_chris_brown_gunna_1567249822.jpg",
				"yt_code":"i_vMte-NHkY"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"5605",
				   "artist_name":"Chris Brown",
				   "day_added":"2016-04-08 12:55:57",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/ChrisBrown_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/ChrisBrown_233.jpeg"
				},
				{ 
				   "singer_id":"25902",
				   "artist_name":"Gunna",
				   "day_added":"2018-02-03 08:36:54",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/gunna_united_states_top_40_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/gunna_united_states_top_40_233.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"65",
			 "days_on":"312",
			 "last_day_position":"69",
			 "peak_position":"24",
			 "count_of_views":"471379",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"43069",
			 "song":{ 
				"song_id":"43069",
				"song_name":"Attention",
				"day_released":"2017-04-25 07:32:08",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_attention_charlie_puth_1493105527.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_attention_charlie_puth_1493105527.jpg",
				"yt_code":"nfs8NYg7yQM"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"5449",
				   "artist_name":"Charlie Puth",
				   "day_added":"2016-03-30 22:52:07",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/CharliePuth_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/CharliePuth_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"66",
			 "days_on":"338",
			 "last_day_position":"56",
			 "peak_position":"6",
			 "count_of_views":"466801",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"93362",
			 "song":{ 
				"song_id":"93362",
				"song_name":"Psycho",
				"day_released":"2018-03-24 07:47:21",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_psycho_ty_dolla_ign_post_malone_1521877641.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_psycho_ty_dolla_ign_post_malone_1521877641.jpg",
				"yt_code":"au2n7VVGv_c"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"6838",
				   "artist_name":"Ty Dolla $Ign",
				   "day_added":"2016-05-27 22:12:22",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/ty_dolla_ign_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/ty_dolla_ign_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"13846",
				   "artist_name":"Post Malone",
				   "day_added":"2017-01-24 11:58:08",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/post_malone_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/post_malone_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"67",
			 "days_on":"49",
			 "last_day_position":"58",
			 "peak_position":"1",
			 "count_of_views":"463511",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"206622",
			 "song":{ 
				"song_id":"206622",
				"song_name":"Lover",
				"day_released":"2019-08-23 05:22:04",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_lover_taylor_swift_1566537724.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_lover_taylor_swift_1566537724.jpg",
				"yt_code":"-BjZmE2gtdo"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift",
				   "day_added":"2016-12-14 17:37:57",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/taylor_swift_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/taylor_swift_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"68",
			 "days_on":"203",
			 "last_day_position":"52",
			 "peak_position":"6",
			 "count_of_views":"454197",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"165264",
			 "song":{ 
				"song_id":"165264",
				"song_name":"Talk",
				"day_released":"2019-03-12 07:18:08",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_talk_khalid_1552375088.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_talk_khalid_1552375088.jpg",
				"yt_code":"hE2Ira-Cwxo"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"14934",
				   "artist_name":"Khalid",
				   "day_added":"2017-02-23 14:59:03",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/khalid_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/khalid_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"69",
			 "days_on":"337",
			 "last_day_position":"65",
			 "peak_position":"3",
			 "count_of_views":"446475",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"133189",
			 "song":{ 
				"song_id":"133189",
				"song_name":"Sicko Mode",
				"day_released":"2018-10-20 06:59:32",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_sicko_mode_travis_scott_drake_1540018772.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_sicko_mode_travis_scott_drake_1540018772.jpg",
				"yt_code":"6ONRf7h3Mdk"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"6871",
				   "artist_name":"Travis Scott",
				   "day_added":"2016-05-28 23:32:43",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/travis_scott_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/travis_scott_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"26416",
				   "artist_name":"Drake",
				   "day_added":"2018-02-18 10:51:14",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/drake_canada_top_40_38.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/drake_canada_top_40_38.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"70",
			 "days_on":"339",
			 "last_day_position":"72",
			 "peak_position":"10",
			 "count_of_views":"440539",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"17282",
			 "song":{ 
				"song_id":"17282",
				"song_name":"Side To Side",
				"day_released":"2016-08-30 16:51:28",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_side_to_side_ariana_grande_nicki_minaj_1472565088.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_side_to_side_ariana_grande_nicki_minaj_1472565088.jpg",
				"yt_code":"SXiSVQZLje8"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"7020",
				   "artist_name":"Ariana Grande",
				   "day_added":"2016-06-02 11:17:24",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/ariana_grande_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/ariana_grande_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"9687",
				   "artist_name":"Nicki Minaj",
				   "day_added":"2016-08-30 16:51:01",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/nicki_minaj_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/nicki_minaj_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"71",
			 "days_on":"341",
			 "last_day_position":"67",
			 "peak_position":"9",
			 "count_of_views":"439855",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"31337",
			 "song":{ 
				"song_id":"31337",
				"song_name":"Congratulations",
				"day_released":"2017-01-24 11:58:19",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_congratulations_quavo_post_malone_1485251899.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_congratulations_quavo_post_malone_1485251899.jpg",
				"yt_code":"SC4xMk98Pdc"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"12659",
				   "artist_name":"Quavo",
				   "day_added":"2016-12-12 10:54:37",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/quavo_united_states_top_50_233.png",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/quavo_united_states_top_50_233.png"
				},
				{ 
				   "singer_id":"13846",
				   "artist_name":"Post Malone",
				   "day_added":"2017-01-24 11:58:08",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/post_malone_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/post_malone_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"72",
			 "days_on":"10",
			 "last_day_position":"68",
			 "peak_position":"1",
			 "count_of_views":"437525",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"217654",
			 "song":{ 
				"song_id":"217654",
				"song_name":"Vibez",
				"day_released":"2019-10-01 18:41:39",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_vibez_dababy_1569955299.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_vibez_dababy_1569955299.jpg",
				"yt_code":"U2JyeciEwSI"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"40629",
				   "artist_name":"Dababy",
				   "day_added":"2019-03-02 17:11:43",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/dababy_usa_top_40_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/dababy_usa_top_40_233.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"73",
			 "days_on":"5",
			 "last_day_position":"75",
			 "peak_position":"73",
			 "count_of_views":"433504",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"216675",
			 "song":{ 
				"song_id":"216675",
				"song_name":"Rbs Intro",
				"day_released":"2019-09-28 09:05:18",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_rbs_intro_kevin_gates_1569661518.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_rbs_intro_kevin_gates_1569661518.jpg",
				"yt_code":"8mzAUslN4wY"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"6155",
				   "artist_name":"Kevin Gates",
				   "day_added":"2016-04-28 15:48:37",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/kevin_gates_united_states_top_50_233.png",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/kevin_gates_united_states_top_50_233.png"
				}
			 ]
		  },
		  { 
			 "number_position":"74",
			 "days_on":"29",
			 "last_day_position":"64",
			 "peak_position":"1",
			 "count_of_views":"431914",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"211459",
			 "song":{ 
				"song_id":"211459",
				"song_name":"Liar",
				"day_released":"2019-09-12 07:47:26",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_liar_camila_cabello_1568274446.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_liar_camila_cabello_1568274446.jpg",
				"yt_code":"KsDZix4ZSlU"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"11373",
				   "artist_name":"Camila Cabello",
				   "day_added":"2016-10-22 16:40:13",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/camila_cabello_cuba_top_50_51.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/camila_cabello_cuba_top_50_51.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"75",
			 "days_on":"335",
			 "last_day_position":"74",
			 "peak_position":"6",
			 "count_of_views":"430223",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"130871",
			 "song":{ 
				"song_id":"130871",
				"song_name":"In The End (Mellen Gi & Tommee Profitt Remix)",
				"day_released":"2018-10-10 05:39:14",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_in_the_end_mellen_gi_tommee_profitt_remix_linkin_park_1539149954.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_in_the_end_mellen_gi_tommee_profitt_remix_linkin_park_1539149954.jpg",
				"yt_code":"WNeLUngb-Xg"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"7238",
				   "artist_name":"Linkin Park",
				   "day_added":"2016-06-09 13:50:57",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/linkin_park_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/linkin_park_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"76",
			 "days_on":"172",
			 "last_day_position":"63",
			 "peak_position":"1",
			 "count_of_views":"428408",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"173462",
			 "song":{ 
				"song_id":"173462",
				"song_name":"Clout",
				"day_released":"2019-04-18 06:29:11",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_clout_cardi_b_offset_1555568951.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_clout_cardi_b_offset_1555568951.jpg",
				"yt_code":"mt2zvsvkKKo"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"6091",
				   "artist_name":"Cardi B",
				   "day_added":"2016-04-26 16:07:07",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/cardi_b_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/cardi_b_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"12309",
				   "artist_name":"Offset",
				   "day_added":"2016-11-29 14:24:03",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/offset_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/offset_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"77",
			 "days_on":"338",
			 "last_day_position":"70",
			 "peak_position":"11",
			 "count_of_views":"426995",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"41647",
			 "song":{ 
				"song_id":"41647",
				"song_name":"Unforgettable",
				"day_released":"2017-04-15 14:28:21",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_unforgettable_french_montana_swae_lee_1492266501.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_unforgettable_french_montana_swae_lee_1492266501.jpg",
				"yt_code":"CTFtOOh47oo"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"6280",
				   "artist_name":"French Montana",
				   "day_added":"2016-05-06 21:24:14",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/french_montana_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/french_montana_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"12655",
				   "artist_name":"Swae Lee",
				   "day_added":"2016-12-12 10:50:12",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/swae_lee_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/swae_lee_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"78",
			 "days_on":"337",
			 "last_day_position":"77",
			 "peak_position":"5",
			 "count_of_views":"421958",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"121897",
			 "song":{ 
				"song_id":"121897",
				"song_name":"High Hopes",
				"day_released":"2018-08-28 11:20:36",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_high_hopes_panic_at_the_disco_1535455235.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_high_hopes_panic_at_the_disco_1535455235.jpg",
				"yt_code":"IPXIgEAGe4U"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"8932",
				   "artist_name":"Panic! At The Disco",
				   "day_added":"2016-08-08 09:55:40",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/panic_at_the_disco_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/panic_at_the_disco_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"79",
			 "days_on":"119",
			 "last_day_position":"79",
			 "peak_position":"17",
			 "count_of_views":"419935",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"188323",
			 "song":{ 
				"song_id":"188323",
				"song_name":"Easy (Remix)",
				"day_released":"2019-06-12 04:12:01",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_easy_remix_chris_brown_danileigh_1560312720.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_easy_remix_chris_brown_danileigh_1560312720.jpg",
				"yt_code":"7Nbv3reNErw"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"5605",
				   "artist_name":"Chris Brown",
				   "day_added":"2016-04-08 12:55:57",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/ChrisBrown_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/ChrisBrown_233.jpeg"
				},
				{ 
				   "singer_id":"34885",
				   "artist_name":"Danileigh",
				   "day_added":"2018-10-13 06:46:20",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/danileigh_usa_top_40_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/danileigh_usa_top_40_233.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"80",
			 "days_on":"325",
			 "last_day_position":"81",
			 "peak_position":"9",
			 "count_of_views":"419404",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"68491",
			 "song":{ 
				"song_id":"68491",
				"song_name":"Meant To Be",
				"day_released":"2017-10-24 08:14:28",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_meant_to_be_bebe_rexha_florida_georgia_line_1508832867.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_meant_to_be_bebe_rexha_florida_georgia_line_1508832867.jpg",
				"yt_code":"zDo0H8Fm7d0"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"5745",
				   "artist_name":"Bebe Rexha",
				   "day_added":"2016-04-13 17:30:25",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/bebe_rexha_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/bebe_rexha_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"6180",
				   "artist_name":"Florida Georgia Line",
				   "day_added":"2016-04-30 20:02:16",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/florida_georgia_line_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/florida_georgia_line_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"81",
			 "days_on":"341",
			 "last_day_position":"76",
			 "peak_position":"8",
			 "count_of_views":"409024",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"89338",
			 "song":{ 
				"song_id":"89338",
				"song_name":"Sad!",
				"day_released":"2018-03-03 07:01:51",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_sad_xxxtentacion_1520060511.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_sad_xxxtentacion_1520060511.jpg",
				"yt_code":"pgN-vvVVxMA"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"16697",
				   "artist_name":"Xxxtentacion",
				   "day_added":"2017-04-19 08:21:37",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/xxxtentacion_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/xxxtentacion_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"82",
			 "days_on":"68",
			 "last_day_position":"82",
			 "peak_position":"1",
			 "count_of_views":"405233",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"201738",
			 "song":{ 
				"song_id":"201738",
				"song_name":"Boyfriend",
				"day_released":"2019-08-03 05:21:20",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_boyfriend_ariana_grande_social_house_1564809680.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_boyfriend_ariana_grande_social_house_1564809680.jpg",
				"yt_code":"9SRxBTtspYM"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"7020",
				   "artist_name":"Ariana Grande",
				   "day_added":"2016-06-02 11:17:24",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/ariana_grande_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/ariana_grande_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"34370",
				   "artist_name":"Social House",
				   "day_added":"2018-09-30 08:28:13",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/social_house_united_states_top_40_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/social_house_united_states_top_40_233.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"83",
			 "days_on":"97",
			 "last_day_position":"73",
			 "peak_position":"56",
			 "count_of_views":"402176",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"194442",
			 "song":{ 
				"song_id":"194442",
				"song_name":"Diamonds",
				"day_released":"2012-11-09 00:18:50",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_diamonds_rihanna_1562313340.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_diamonds_rihanna_1562313340.jpg",
				"yt_code":"lWA2pjMjpBs"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"7495",
				   "artist_name":"Rihanna",
				   "day_added":"2016-06-17 15:01:36",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/rihanna_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/rihanna_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"84",
			 "days_on":"7",
			 "last_day_position":"94",
			 "peak_position":"6",
			 "count_of_views":"389610",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"218381",
			 "song":{ 
				"song_id":"218381",
				"song_name":"Cry For Me",
				"day_released":"2019-10-04 19:12:47",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_cry_for_me_camila_cabello_1570216367.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_cry_for_me_camila_cabello_1570216367.jpg",
				"yt_code":"ogalmk6K0zs"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"11373",
				   "artist_name":"Camila Cabello",
				   "day_added":"2016-10-22 16:40:13",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/camila_cabello_cuba_top_50_51.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/camila_cabello_cuba_top_50_51.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"85",
			 "days_on":"339",
			 "last_day_position":"87",
			 "peak_position":"4",
			 "count_of_views":"387268",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"105810",
			 "song":{ 
				"song_id":"105810",
				"song_name":"I Like It",
				"day_released":"2018-05-30 04:26:40",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_i_like_it_j_balvin_cardi_b_bad_bunny_1527654400.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_i_like_it_j_balvin_cardi_b_bad_bunny_1527654400.jpg",
				"yt_code":"xTlNMmZKwpA"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"1359",
				   "artist_name":"J. Balvin",
				   "day_added":"2015-08-09 17:40:49",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/J.Balvin_49.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/J.Balvin_49.jpeg"
				},
				{ 
				   "singer_id":"6091",
				   "artist_name":"Cardi B",
				   "day_added":"2016-04-26 16:07:07",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/cardi_b_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/cardi_b_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"9525",
				   "artist_name":"Bad Bunny",
				   "day_added":"2016-08-26 13:07:58",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/bad_bunny_puerto_rico_top_50_182.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/bad_bunny_puerto_rico_top_50_182.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"86",
			 "days_on":"241",
			 "last_day_position":"84",
			 "peak_position":"1",
			 "count_of_views":"379395",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"155987",
			 "song":{ 
				"song_id":"155987",
				"song_name":"Bury A Friend",
				"day_released":"2019-01-31 07:33:13",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_bury_a_friend_billie_eilish_1548919993.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_bury_a_friend_billie_eilish_1548919993.jpg",
				"yt_code":"HUHC9tYz8ik"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"10259",
				   "artist_name":"Billie Eilish",
				   "day_added":"2016-09-14 13:33:07",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/billie_eilish_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/billie_eilish_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"87",
			 "days_on":"333",
			 "last_day_position":"100",
			 "peak_position":"4",
			 "count_of_views":"378676",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"35195",
			 "song":{ 
				"song_id":"35195",
				"song_name":"Something Just Like This",
				"day_released":"2017-02-23 14:58:29",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_something_just_like_this_the_chainsmokers_coldplay_1487854709.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_something_just_like_this_the_chainsmokers_coldplay_1487854709.jpg",
				"yt_code":"FM7MFYoylVs"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"6137",
				   "artist_name":"The Chainsmokers",
				   "day_added":"2016-04-28 14:55:39",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/the_chainsmokers_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/the_chainsmokers_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"6628",
				   "artist_name":"Coldplay",
				   "day_added":"2016-05-19 11:02:21",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/coldplay_united_kingdom_top_50_232.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/coldplay_united_kingdom_top_50_232.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"88",
			 "days_on":"71",
			 "last_day_position":"78",
			 "peak_position":"2",
			 "count_of_views":"369527",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"181159",
			 "song":{ 
				"song_id":"181159",
				"song_name":"Rescue Me",
				"day_released":"2019-05-18 06:13:04",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_rescue_me_onerepublic_1558159984.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_rescue_me_onerepublic_1558159984.jpg",
				"yt_code":"Nym5stAJAt8"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"8009",
				   "artist_name":"Onerepublic",
				   "day_added":"2016-07-02 22:04:51",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/onerepublic_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/onerepublic_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"89",
			 "days_on":"340",
			 "last_day_position":"0",
			 "peak_position":"12",
			 "count_of_views":"368677",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"57895",
			 "song":{ 
				"song_id":"57895",
				"song_name":"Havana",
				"day_released":"2017-08-04 12:03:24",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_havana_young_thug_camila_cabello_1501848204.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_havana_young_thug_camila_cabello_1501848204.jpg",
				"yt_code":"HCjNJDNzw8Y"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"5893",
				   "artist_name":"Young Thug",
				   "day_added":"2016-04-18 13:53:04",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/young_thug_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/young_thug_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"11373",
				   "artist_name":"Camila Cabello",
				   "day_added":"2016-10-22 16:40:13",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/camila_cabello_cuba_top_50_51.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/camila_cabello_cuba_top_50_51.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"90",
			 "days_on":"32",
			 "last_day_position":"91",
			 "peak_position":"3",
			 "count_of_views":"367845",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"210070",
			 "song":{ 
				"song_id":"210070",
				"song_name":"Shameless",
				"day_released":"2019-09-06 12:24:16",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_shameless_camila_cabello_1567772655.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_shameless_camila_cabello_1567772655.jpg",
				"yt_code":"Fp_P_e1cPOE"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"11373",
				   "artist_name":"Camila Cabello",
				   "day_added":"2016-10-22 16:40:13",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/camila_cabello_cuba_top_50_51.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/camila_cabello_cuba_top_50_51.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"91",
			 "days_on":"339",
			 "last_day_position":"96",
			 "peak_position":"17",
			 "count_of_views":"367229",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"43586",
			 "song":{ 
				"song_id":"43586",
				"song_name":"I'm The One",
				"day_released":"2017-04-29 11:42:20",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_im_the_one_lil_wayne_chance_the_rapper_justin_bieber_dj_khaled_quavo_1493466140.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_im_the_one_lil_wayne_chance_the_rapper_justin_bieber_dj_khaled_quavo_1493466140.jpg",
				"yt_code":"weeI1G46q0o"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"5657",
				   "artist_name":"Lil Wayne",
				   "day_added":"2016-04-10 22:21:40",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/lil_wayne_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/lil_wayne_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"6848",
				   "artist_name":"Chance The Rapper",
				   "day_added":"2016-05-27 22:42:39",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/chance_the_rapper_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/chance_the_rapper_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"7233",
				   "artist_name":"Justin Bieber",
				   "day_added":"2016-06-09 13:37:21",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/justin_bieber_canada_top_50_38.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/justin_bieber_canada_top_50_38.jpeg"
				},
				{ 
				   "singer_id":"8071",
				   "artist_name":"Dj Khaled",
				   "day_added":"2016-07-05 12:57:28",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/dj_khaled_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/dj_khaled_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"12659",
				   "artist_name":"Quavo",
				   "day_added":"2016-12-12 10:54:37",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/quavo_united_states_top_50_233.png",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/quavo_united_states_top_50_233.png"
				}
			 ]
		  },
		  { 
			 "number_position":"92",
			 "days_on":"36",
			 "last_day_position":"0",
			 "peak_position":"54",
			 "count_of_views":"366043",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"41655",
			 "song":{ 
				"song_id":"41655",
				"song_name":"Goosebumps",
				"day_released":"2017-04-15 14:32:37",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_goosebumps_travis_scott_kendrick_lamar_1492266757.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_goosebumps_travis_scott_kendrick_lamar_1492266757.jpg",
				"yt_code":"Dst9gZkq1a8"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"6871",
				   "artist_name":"Travis Scott",
				   "day_added":"2016-05-28 23:32:43",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/travis_scott_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/travis_scott_united_states_top_50_233.jpeg"
				},
				{ 
				   "singer_id":"6988",
				   "artist_name":"Kendrick Lamar",
				   "day_added":"2016-06-01 10:24:08",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/kendrick_lamar_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/kendrick_lamar_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"93",
			 "days_on":"323",
			 "last_day_position":"86",
			 "peak_position":"30",
			 "count_of_views":"365922",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"121335",
			 "song":{ 
				"song_id":"121335",
				"song_name":"Natural",
				"day_released":"2018-08-25 04:25:51",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_natural_imagine_dragons_1535171151.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_natural_imagine_dragons_1535171151.jpg",
				"yt_code":"0I647GU3Jsc"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"7070",
				   "artist_name":"Imagine Dragons",
				   "day_added":"2016-06-05 12:24:51",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/imagine_dragons_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/imagine_dragons_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"94",
			 "days_on":"114",
			 "last_day_position":"97",
			 "peak_position":"36",
			 "count_of_views":"362748",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"20714",
			 "song":{ 
				"song_id":"20714",
				"song_name":"24K Magic",
				"day_released":"2016-10-10 23:09:05",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/united_states_top_50_24k_magic_bruno_mars_1476130145.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/united_states_top_50_24k_magic_bruno_mars_1476130145.jpg",
				"yt_code":"UqyT8IEBkvY"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"11040",
				   "artist_name":"Bruno Mars",
				   "day_added":"2016-10-10 23:08:34",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/bruno_mars_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/bruno_mars_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"95",
			 "days_on":"113",
			 "last_day_position":"0",
			 "peak_position":"1",
			 "count_of_views":"362005",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"190083",
			 "song":{ 
				"song_id":"190083",
				"song_name":"You Need To Calm Down",
				"day_released":"2019-06-18 04:25:35",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_you_need_to_calm_down_taylor_swift_1560831935.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_you_need_to_calm_down_taylor_swift_1560831935.jpg",
				"yt_code":"Dkk9gvTmCXY"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift",
				   "day_added":"2016-12-14 17:37:57",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/taylor_swift_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/taylor_swift_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"96",
			 "days_on":"13",
			 "last_day_position":"95",
			 "peak_position":"72",
			 "count_of_views":"360146",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"203568",
			 "song":{ 
				"song_id":"203568",
				"song_name":"223S",
				"day_released":"2019-08-10 09:01:50",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_223s_ynw_melly_1565427710.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_223s_ynw_melly_1565427710.jpg",
				"yt_code":"DYIl-OCZYA4"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"28126",
				   "artist_name":"Ynw Melly",
				   "day_added":"2018-04-06 05:51:38",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/ynw_melly_united_states_top_40_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/ynw_melly_united_states_top_40_233.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"97",
			 "days_on":"9",
			 "last_day_position":"99",
			 "peak_position":"24",
			 "count_of_views":"359382",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"212244",
			 "song":{ 
				"song_id":"212244",
				"song_name":"Graveyard",
				"day_released":"2019-09-14 21:08:18",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_graveyard_halsey_1568495298.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_graveyard_halsey_1568495298.jpg",
				"yt_code":"2HMCvRGraMw"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"8763",
				   "artist_name":"Halsey",
				   "day_added":"2016-08-01 09:55:13",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/halsey_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/halsey_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"98",
			 "days_on":"108",
			 "last_day_position":"0",
			 "peak_position":"5",
			 "count_of_views":"358223",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"190822",
			 "song":{ 
				"song_id":"190822",
				"song_name":"Shotta Flow Remix",
				"day_released":"2019-06-21 05:02:30",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_shotta_flow_remix_nle_choppa_1561093350.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_shotta_flow_remix_nle_choppa_1561093350.jpg",
				"yt_code":"2KDlDuS6r6I"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"41500",
				   "artist_name":"Nle Choppa",
				   "day_added":"2019-03-26 07:24:49",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/nle_choppa_usa_top_40_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/nle_choppa_usa_top_40_233.jpg"
				}
			 ]
		  },
		  { 
			 "number_position":"99",
			 "days_on":"257",
			 "last_day_position":"85",
			 "peak_position":"37",
			 "count_of_views":"356751",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"150405",
			 "song":{ 
				"song_id":"150405",
				"song_name":"On The Floor",
				"day_released":"2011-03-04 01:40:06",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_on_the_floor_jennifer_lopez_1546186752.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_on_the_floor_jennifer_lopez_1546186752.jpg",
				"yt_code":"t4H_Zoh7G5A"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"12027",
				   "artist_name":"Jennifer Lopez",
				   "day_added":"2016-11-19 16:54:55",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/jennifer_lopez_united_states_top_50_233.jpeg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/jennifer_lopez_united_states_top_50_233.jpeg"
				}
			 ]
		  },
		  { 
			 "number_position":"100",
			 "days_on":"1",
			 "last_day_position":"0",
			 "peak_position":"100",
			 "count_of_views":"356450",
			 "day":"2019-10-10",
			 "trend_name":"USA",
			 "trend_id":"233",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "song_id":"215491",
			 "song":{ 
				"song_id":"215491",
				"song_name":"Stretch You Out",
				"day_released":"2019-09-25 09:19:30",
				"song_thumbnail_large":"https:\/\/popnable.com\/images\/songs\/large\/usa_top_50_stretch_you_out_summer_walker_1569403170.jpg",
				"song_thumbnail_small":"https:\/\/popnable.com\/images\/songs\/small\/usa_top_50_stretch_you_out_summer_walker_1569403170.jpg",
				"yt_code":"w98GE4kHJzM"
			 },
			 "singers":[ 
				{ 
				   "singer_id":"34730",
				   "artist_name":"Summer Walker",
				   "day_added":"2018-10-10 05:35:21",
				   "artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/summer_walker_united_states_top_40_233.jpg",
				   "artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/summer_walker_united_states_top_40_233.jpg"
				}
			 ]
		  }
	   ],
	   "units":{ 
		  "total":"2000000",
		  "used":"131",
		  "left":1999869,
		  "current_request_consume":10
	   }
	}


## getWeeklyChart()
Accepts 2 required parameters. Up to 40 chart entries at once request.

Similar to `getDailyChart()` method. The only difference is the way how we grep data. The specified `day` parameter is a breakpoint where we know which week you have in your mind. 
 
### Example: 
https://popnable.com/api/v2/getWeeklyChart?key=YOUR-API-KEY&trend=233&day=2019-10-10

## getMonthlyChart()
Accepts 2 required parameters. Up to 40 chart entries at once request.

Similar to `getDailyChart()` method. The only difference is the way how we grep data. The specified `day` parameter is a breakpoint where we know which month you have in your mind.
 
### Example: 
https://popnable.com/api/v2/getMonthlyChart?key=YOUR-API-KEY&trend=233&day=2019-10-10

## getYearEndChart()
Accepts 2 required parameters. Up to 40 chart entries at once request.

Similar to `getDailyChart()` method. The only difference is the way how we grep data. The specified `day` parameter is a breakpoint where we know which year you have in your mind.
 
### Example: 
https://popnable.com/api/v2/getYearEndChart?key=YOUR-API-KEY&trend=233&day=2019-10-10

## getArtistChart()
Accepts 2 required parameters. Up to 40 chart entries at once request.

**Required parameters**

* trend (integer)
* day (date)


**Response**

As expected, the response is JSON-formatted.

The list below describes returned values as result parameter:

**Required values:**

* number_position (integer)
* months_on (integer)
* last_day_position (integer)
* peak_position (integer)
* count_of_views (integer) 
* trend_id (integer)
* trend_name (string)
* trend_flag (string)
* song_id (integer)
* singers (array) => [ singer_id (int), artist_name (string), ...]
...

### Example:
https://popnable.com/api/v2/getArtistChart?key=YOUR-KEY-ID&trend=233&day=2019-09-10

	{ 
	   "error":"",
	   "error_number":"",
	   "response_code":200,
	   "result":[ 
		  { 
			 "number_position":"1",
			 "months_on":"50",
			 "last_month_position":"3",
			 "peak_position":"1",
			 "count_of_views":"11113181",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"48",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":48,
				"artist_name":"Preslava",
				"day_added":"2015-03-05 04:00:38",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/preslava_1569489074_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/preslava_1569489074_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"2",
			 "months_on":"51",
			 "last_month_position":"1",
			 "peak_position":"1",
			 "count_of_views":"10805137",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"23",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":23,
				"artist_name":"Azis",
				"day_added":"2015-03-05 03:17:17",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/azis_1569489086_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/azis_1569489086_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"3",
			 "months_on":"51",
			 "last_month_position":"2",
			 "peak_position":"1",
			 "count_of_views":"7397993",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"35",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":35,
				"artist_name":"Galena",
				"day_added":"2015-03-05 03:38:23",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/Galena_22.jpeg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/Galena_22.jpeg"
			 }
		  },
		  { 
			 "number_position":"4",
			 "months_on":"51",
			 "last_month_position":"4",
			 "peak_position":"1",
			 "count_of_views":"6007268",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"1",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":1,
				"artist_name":"Krisko",
				"day_added":"2015-03-05 02:21:37",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/krisko_1569489082_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/krisko_1569489082_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"5",
			 "months_on":"51",
			 "last_month_position":"8",
			 "peak_position":"3",
			 "count_of_views":"5026158",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"28",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":28,
				"artist_name":"Toni Storaro",
				"day_added":"2015-03-05 03:26:54",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/toni_storaro_1569489078_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/toni_storaro_1569489078_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"6",
			 "months_on":"39",
			 "last_month_position":"6",
			 "peak_position":"2",
			 "count_of_views":"4123022",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"21",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":21,
				"artist_name":"Slavi Trifonov & Ku-Ku Band",
				"day_added":"2015-03-05 03:13:21",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/slavi_trifonov_ku_ku_band_1569489047_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/slavi_trifonov_ku_ku_band_1569489047_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"7",
			 "months_on":"51",
			 "last_month_position":"15",
			 "peak_position":"7",
			 "count_of_views":"4043049",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"26",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":26,
				"artist_name":"Sofi Marinova",
				"day_added":"2015-03-05 03:23:36",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/sofi_marinova_1569489095_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/sofi_marinova_1569489095_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"8",
			 "months_on":"51",
			 "last_month_position":"14",
			 "peak_position":"3",
			 "count_of_views":"3994786",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"29",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":29,
				"artist_name":"Emanuela",
				"day_added":"2015-03-05 03:29:03",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/emanuela_1569489043_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/emanuela_1569489043_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"9",
			 "months_on":"51",
			 "last_month_position":"5",
			 "peak_position":"1",
			 "count_of_views":"3888131",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"51",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":51,
				"artist_name":"Fiki",
				"day_added":"2015-03-05 04:04:07",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/fiki_1569489068_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/fiki_1569489068_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"10",
			 "months_on":"51",
			 "last_month_position":"7",
			 "peak_position":"4",
			 "count_of_views":"3688723",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"73",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":73,
				"artist_name":"Tsvetelina Yaneva",
				"day_added":"2015-03-07 20:03:19",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/tsvetelina_yaneva_1569488924_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/tsvetelina_yaneva_1569488924_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"11",
			 "months_on":"51",
			 "last_month_position":"13",
			 "peak_position":"2",
			 "count_of_views":"3660004",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"38",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":38,
				"artist_name":"Desi Slava",
				"day_added":"2015-03-05 03:44:40",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/desi_slava_1569489052_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/desi_slava_1569489052_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"12",
			 "months_on":"51",
			 "last_month_position":"10",
			 "peak_position":"6",
			 "count_of_views":"3580619",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"30",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":30,
				"artist_name":"Alisia",
				"day_added":"2015-03-05 03:30:09",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/alisia_1569489034_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/alisia_1569489034_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"13",
			 "months_on":"51",
			 "last_month_position":"19",
			 "peak_position":"2",
			 "count_of_views":"3480952",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"40",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":40,
				"artist_name":"Emilia",
				"day_added":"2015-03-05 03:48:28",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/emilia_1569488931_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/emilia_1569488931_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"14",
			 "months_on":"51",
			 "last_month_position":"11",
			 "peak_position":"1",
			 "count_of_views":"3354509",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"50",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":50,
				"artist_name":"Galin",
				"day_added":"2015-03-05 04:03:10",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/galin_1569489059_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/galin_1569489059_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"15",
			 "months_on":"51",
			 "last_month_position":"18",
			 "peak_position":"2",
			 "count_of_views":"3277482",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"44",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":44,
				"artist_name":"Konstantin",
				"day_added":"2015-03-05 03:53:07",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/Konstantin_22.jpeg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/Konstantin_22.jpeg"
			 }
		  },
		  { 
			 "number_position":"16",
			 "months_on":"12",
			 "last_month_position":"152",
			 "peak_position":"16",
			 "count_of_views":"3269960",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"35340",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":35340,
				"artist_name":"Desi Dobreva",
				"day_added":"2018-10-23 08:55:08",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/desi_dobreva_bulgaria_top_40_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/desi_dobreva_bulgaria_top_40_22.jpg"
			 }
		  },
		  { 
			 "number_position":"17",
			 "months_on":"51",
			 "last_month_position":"24",
			 "peak_position":"1",
			 "count_of_views":"3194206",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"2",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":2,
				"artist_name":"Dim4Ou",
				"day_added":"2015-03-05 02:25:55",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/dim4ou_1569488939_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/dim4ou_1569488939_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"18",
			 "months_on":"33",
			 "last_month_position":"25",
			 "peak_position":"1",
			 "count_of_views":"3164741",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"13387",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":13387,
				"artist_name":"Adnan Beats",
				"day_added":"2017-01-07 10:40:16",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/adnan_beats_1569473474_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/adnan_beats_1569473474_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"19",
			 "months_on":"34",
			 "last_month_position":"12",
			 "peak_position":"6",
			 "count_of_views":"3016821",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"12720",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":12720,
				"artist_name":"Ork Nazmiler",
				"day_added":"2016-12-15 16:02:49",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/ork_nazmiler_bulgaria_top_50_22.jpeg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/ork_nazmiler_bulgaria_top_50_22.jpeg"
			 }
		  },
		  { 
			 "number_position":"20",
			 "months_on":"9",
			 "last_month_position":"30",
			 "peak_position":"20",
			 "count_of_views":"2953090",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"38806",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":38806,
				"artist_name":"Dessita",
				"day_added":"2019-01-17 16:39:10",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/dessita_bulgaria_top_40_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/dessita_bulgaria_top_40_22.jpg"
			 }
		  },
		  { 
			 "number_position":"21",
			 "months_on":"27",
			 "last_month_position":"16",
			 "peak_position":"10",
			 "count_of_views":"2895640",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"19562",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":19562,
				"artist_name":"Sasho Roman",
				"day_added":"2017-07-10 14:00:41",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/sasho_roman_bulgaria_top_50_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/sasho_roman_bulgaria_top_50_22.jpg"
			 }
		  },
		  { 
			 "number_position":"22",
			 "months_on":"51",
			 "last_month_position":"42",
			 "peak_position":"15",
			 "count_of_views":"2850179",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"34",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":34,
				"artist_name":"Boris Dali",
				"day_added":"2015-03-05 03:36:08",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/boris_dali_1569489114_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/boris_dali_1569489114_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"23",
			 "months_on":"51",
			 "last_month_position":"22",
			 "peak_position":"2",
			 "count_of_views":"2772559",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"20",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":20,
				"artist_name":"100 Kila",
				"day_added":"2015-03-05 03:08:34",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/100_kila_1569489038_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/100_kila_1569489038_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"24",
			 "months_on":"51",
			 "last_month_position":"23",
			 "peak_position":"2",
			 "count_of_views":"2758730",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"32",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":32,
				"artist_name":"Anelia",
				"day_added":"2015-03-05 03:33:23",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/anelia_1569489056_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/anelia_1569489056_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"25",
			 "months_on":"51",
			 "last_month_position":"17",
			 "peak_position":"5",
			 "count_of_views":"2673308",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"52",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":52,
				"artist_name":"Tedi Alexandrova",
				"day_added":"2015-03-05 04:05:39",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/tedi_alexandrova_1569488928_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/tedi_alexandrova_1569488928_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"26",
			 "months_on":"50",
			 "last_month_position":"28",
			 "peak_position":"13",
			 "count_of_views":"2569947",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"31",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":31,
				"artist_name":"Andrea",
				"day_added":"2015-03-05 03:31:53",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/andrea_1569489005_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/andrea_1569489005_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"27",
			 "months_on":"25",
			 "last_month_position":"27",
			 "peak_position":"3",
			 "count_of_views":"2497928",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"21195",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":21195,
				"artist_name":"V:rgo",
				"day_added":"2017-09-09 09:08:05",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/vrgo_bulgaria_top_50_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/vrgo_bulgaria_top_50_22.jpg"
			 }
		  },
		  { 
			 "number_position":"28",
			 "months_on":"39",
			 "last_month_position":"20",
			 "peak_position":"11",
			 "count_of_views":"2486493",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"8447",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":8447,
				"artist_name":"Dara",
				"day_added":"2016-07-16 06:40:43",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/dara_bulgaria_top_50_22.jpeg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/dara_bulgaria_top_50_22.jpeg"
			 }
		  },
		  { 
			 "number_position":"29",
			 "months_on":"19",
			 "last_month_position":"80",
			 "peak_position":"29",
			 "count_of_views":"2454185",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"27485",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":27485,
				"artist_name":"Medi",
				"day_added":"2018-03-20 12:48:34",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/medi_bulgaria_top_40_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/medi_bulgaria_top_40_22.jpg"
			 }
		  },
		  { 
			 "number_position":"30",
			 "months_on":"12",
			 "last_month_position":"31",
			 "peak_position":"3",
			 "count_of_views":"2386018",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"34728",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":34728,
				"artist_name":"Denis Teofikov",
				"day_added":"2018-10-09 07:37:27",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/denis_teofikov_1569473459_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/denis_teofikov_1569473459_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"31",
			 "months_on":"51",
			 "last_month_position":"41",
			 "peak_position":"6",
			 "count_of_views":"2308884",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"49",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":49,
				"artist_name":"Yanitsa",
				"day_added":"2015-03-05 04:02:00",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/yanitsa_1569489102_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/yanitsa_1569489102_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"32",
			 "months_on":"51",
			 "last_month_position":"48",
			 "peak_position":"8",
			 "count_of_views":"2307854",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"1099",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":1099,
				"artist_name":"Djordan",
				"day_added":"2015-07-26 10:57:33",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/djordan_1569473468_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/djordan_1569473468_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"33",
			 "months_on":"51",
			 "last_month_position":"35",
			 "peak_position":"1",
			 "count_of_views":"2231563",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"19",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":19,
				"artist_name":"Pavell & Venci Venc",
				"day_added":"2015-03-05 03:06:21",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/pavell_venci_venc_1569488920_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/pavell_venci_venc_1569488920_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"34",
			 "months_on":"51",
			 "last_month_position":"39",
			 "peak_position":"6",
			 "count_of_views":"2180129",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"909",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":909,
				"artist_name":"Skandau",
				"day_added":"2015-07-14 16:05:47",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/SKANDAU_22.jpeg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/SKANDAU_22.jpeg"
			 }
		  },
		  { 
			 "number_position":"35",
			 "months_on":"13",
			 "last_month_position":"50",
			 "peak_position":"22",
			 "count_of_views":"2102844",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"33570",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":33570,
				"artist_name":"Bandata Na Ruba",
				"day_added":"2018-09-12 06:58:33",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/bandata_na_ruba_bulgaria_top_40_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/bandata_na_ruba_bulgaria_top_40_22.jpg"
			 }
		  },
		  { 
			 "number_position":"36",
			 "months_on":"36",
			 "last_month_position":"9",
			 "peak_position":"2",
			 "count_of_views":"2001955",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"10941",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":10941,
				"artist_name":"Tita",
				"day_added":"2016-10-07 10:31:11",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/tita_1569473464_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/tita_1569473464_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"37",
			 "months_on":"23",
			 "last_month_position":"21",
			 "peak_position":"9",
			 "count_of_views":"1985618",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"23308",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":23308,
				"artist_name":"Papi Hans",
				"day_added":"2017-11-10 09:58:45",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/papi_hans_bulgaria_top_50_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/papi_hans_bulgaria_top_50_22.jpg"
			 }
		  },
		  { 
			 "number_position":"38",
			 "months_on":"51",
			 "last_month_position":"33",
			 "peak_position":"6",
			 "count_of_views":"1961974",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"42",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":42,
				"artist_name":"Iliyan",
				"day_added":"2015-03-05 03:50:40",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/iliyan_1569488845_bulgaria_top_100_22.jpg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/iliyan_1569488845_bulgaria_top_100_22.jpg"
			 }
		  },
		  { 
			 "number_position":"39",
			 "months_on":"49",
			 "last_month_position":"76",
			 "peak_position":"32",
			 "count_of_views":"1910098",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"72",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":72,
				"artist_name":"Rayna",
				"day_added":"2015-03-07 20:01:40",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/Rayna_22.jpeg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/Rayna_22.jpeg"
			 }
		  },
		  { 
			 "number_position":"40",
			 "months_on":"31",
			 "last_month_position":"43",
			 "peak_position":"15",
			 "count_of_views":"1881620",
			 "trend_name":"Bulgaria",
			 "trend_id":"22",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/Bulgaria.png",
			 "singer_id":"15615",
			 "month_name":"September 2019",
			 "month_id":"2019-09",
			 "singer":{ 
				"id":15615,
				"artist_name":"Ax Dain",
				"day_added":"2017-03-16 14:58:21",
				"artist_thumbnail_large":"https:\/\/popnable.com\/images\/singers\/large\/ax_dain_bulgaria_top_50_22.jpeg",
				"artist_thumbnail_small":"https:\/\/popnable.com\/images\/singers\/small\/ax_dain_bulgaria_top_50_22.jpeg"
			 }
		  }
	   ],
	   "units":{ 
		  "total":"2000000",
		  "used":"191",
		  "left":1999809,
		  "current_request_consume":10
	   }
	}