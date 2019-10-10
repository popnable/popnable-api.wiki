This page describes methods concerning Search API. Search API gives you an opportunity to fetch data about moreover 250K songs and 50K artists existing in Popnable repository.

## Quick Overview
* **search()** - fetching data about artists and songs found on Popnable by specified keyword.

The calling of the method consumes a fixed number of units. To see how many units consume `search()` methods, visit [this page](methods).

**Required parameters**

1. **keyword** (string) should contain a keyword. For better results, use a "one-word" keyword. Only digits, letters, and Latin symbols.  

If your keyword contains two or more words itself, please use - as a delimiter - whitespace.

For example: `taylor swift`
 
 
**Response**

As expected, the response is JSON-formatted.
The method returns up to 50 relevant results.

The list below describes returned values as result parameter:

Required values:

id (integer)
song_name (string)
day_released (datetime)
song_thumbnail (string)
trend_id (int)
trend (string)
trend_flag (string)
singers (array) => [ singer_id (int), artist_name (string)]
videos (array) => [ yt_code (string)]

Example:
https://popnable.com/api/v2/search?key=YOUR-KEY-ID&keyword=taylor%20swift

	{ 
	   "error":"",
	   "error_number":"",
	   "response_code":200,
	   "result":[ 
		  { 
			 "id":206959,
			 "song_name":"I Think He Knows",
			 "day_released":"2019-08-24 06:33:59",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"2d1wKn-oJnA"
				}
			 ]
		  },
		  { 
			 "id":206958,
			 "song_name":"Soon You\u2019Ll Get Better",
			 "day_released":"2019-08-24 06:33:54",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"tMoW5G5LU08"
				}
			 ]
		  },
		  { 
			 "id":206957,
			 "song_name":"Miss Americana & The Heartbreak Prince",
			 "day_released":"2019-08-24 06:33:50",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"Kwf7P2GNAVw"
				}
			 ]
		  },
		  { 
			 "id":206956,
			 "song_name":"Cruel Summer",
			 "day_released":"2019-08-24 06:33:45",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"ic8j13piAhQ"
				}
			 ]
		  },
		  { 
			 "id":206955,
			 "song_name":"Daylight",
			 "day_released":"2019-08-24 06:33:41",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"u9raS7-NisU"
				}
			 ]
		  },
		  { 
			 "id":206954,
			 "song_name":"The Man",
			 "day_released":"2019-08-24 06:33:35",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"pHoHDNxay3A"
				}
			 ]
		  },
		  { 
			 "id":206953,
			 "song_name":"Afterglow",
			 "day_released":"2019-08-24 06:33:30",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"8HxbqAsppwU"
				}
			 ]
		  },
		  { 
			 "id":206952,
			 "song_name":"I Forgot That You Existed",
			 "day_released":"2019-08-24 06:33:26",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"p1cEvNn88jM"
				}
			 ]
		  },
		  { 
			 "id":206951,
			 "song_name":"Death By A Thousand Cuts",
			 "day_released":"2019-08-24 06:33:22",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"GTEFSuFfgnU"
				}
			 ]
		  },
		  { 
			 "id":206950,
			 "song_name":"London Boy",
			 "day_released":"2019-08-24 06:33:17",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"VsKoOH6DVys"
				}
			 ]
		  },
		  { 
			 "id":206949,
			 "song_name":"It\u2019S Nice To Have A Friend",
			 "day_released":"2019-08-24 06:33:12",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"eaP1VswBF28"
				}
			 ]
		  },
		  { 
			 "id":206948,
			 "song_name":"Cornelia Street",
			 "day_released":"2019-08-24 06:33:07",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"VikHHWrgb4Y"
				}
			 ]
		  },
		  { 
			 "id":206947,
			 "song_name":"False God",
			 "day_released":"2019-08-24 06:33:03",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"acQXa5ArHIk"
				}
			 ]
		  },
		  { 
			 "id":206946,
			 "song_name":"Paper Rings",
			 "day_released":"2019-08-24 06:32:59",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"8zdg-pDF10g"
				}
			 ]
		  },
		  { 
			 "id":206913,
			 "song_name":"I Forgot That You Existed",
			 "day_released":"2019-08-24 06:24:39",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"B0qowE5Ngzg"
				}
			 ]
		  },
		  { 
			 "id":206912,
			 "song_name":"The Man",
			 "day_released":"2019-08-24 06:24:33",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"fATKMhOBT-0"
				}
			 ]
		  },
		  { 
			 "id":206622,
			 "song_name":"Lover",
			 "day_released":"2019-08-23 05:22:04",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"-BjZmE2gtdo"
				}
			 ]
		  },
		  { 
			 "id":205333,
			 "song_name":"Lover",
			 "day_released":"2019-08-17 07:01:37",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"cvUAzpn48xA"
				}
			 ]
		  },
		  { 
			 "id":198998,
			 "song_name":"The Archer",
			 "day_released":"2019-07-24 08:03:22",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"8KpKc3C9V3w"
				}
			 ]
		  },
		  { 
			 "id":190083,
			 "song_name":"You Need To Calm Down",
			 "day_released":"2019-06-18 04:25:35",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"Dkk9gvTmCXY"
				}
			 ]
		  },
		  { 
			 "id":189351,
			 "song_name":"You Need To Calm Down",
			 "day_released":"2019-06-15 08:54:20",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"3TDdcYsgvhY"
				}
			 ]
		  },
		  { 
			 "id":189329,
			 "song_name":"You Need To Calm Down",
			 "day_released":"2019-06-15 08:45:44",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"GWtfOHBF1_w"
				}
			 ]
		  },
		  { 
			 "id":176979,
			 "song_name":"Me! (Miles Away Remix)",
			 "day_released":"2019-05-03 06:30:27",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"zzkrcMfnOc4"
				}
			 ]
		  },
		  { 
			 "id":175608,
			 "song_name":"Me!",
			 "day_released":"2019-04-27 08:31:07",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"8932",
				   "artist_name":"Panic! At The Disco"
				},
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"FuXNumBwDOM"
				}
			 ]
		  },
		  { 
			 "id":175575,
			 "song_name":"Me!",
			 "day_released":"2019-04-27 08:25:53",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"cesRCgHN81Y"
				}
			 ]
		  },
		  { 
			 "id":175574,
			 "song_name":"Me!",
			 "day_released":"2019-04-27 08:25:45",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"LJrejf8blAA"
				}
			 ]
		  },
		  { 
			 "id":103344,
			 "song_name":"Delicate (Vertical Version)",
			 "day_released":"2018-05-16 06:41:12",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"MBR2kxt7RK8"
				}
			 ]
		  },
		  { 
			 "id":98740,
			 "song_name":"Babe",
			 "day_released":"2018-04-21 06:50:58",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				},
				{ 
				   "singer_id":"24682",
				   "artist_name":"Sugarland"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"fNVUTgd4pio"
				}
			 ]
		  },
		  { 
			 "id":91100,
			 "song_name":"Delicate",
			 "day_released":"2018-03-12 08:38:05",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"tCXGJQYZ9JA"
				}
			 ]
		  },
		  { 
			 "id":81483,
			 "song_name":"End Game",
			 "day_released":"2018-01-13 10:51:42",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"7815",
				   "artist_name":"Future"
				},
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				},
				{ 
				   "singer_id":"13360",
				   "artist_name":"Ed Sheeran"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"dfnCAmr569k"
				}
			 ]
		  },
		  { 
			 "id":77496,
			 "song_name":"\u2026ready For It? (Remix)",
			 "day_released":"2017-12-15 08:18:12",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"MvIwx0JThsk"
				}
			 ]
		  },
		  { 
			 "id":70353,
			 "song_name":"Call It What You Want",
			 "day_released":"2017-11-04 11:21:04",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"V54CEElTF_U"
				}
			 ]
		  },
		  { 
			 "id":69111,
			 "song_name":"\u2026ready For It?",
			 "day_released":"2017-10-28 10:11:33",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"wIft-t-MQuE"
				}
			 ]
		  },
		  { 
			 "id":67951,
			 "song_name":"Gorgeous",
			 "day_released":"2017-10-21 07:54:15",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"EUoe7cf0HYw"
				}
			 ]
		  },
		  { 
			 "id":60369,
			 "song_name":"Look What You Made Me Do",
			 "day_released":"2017-08-26 08:46:08",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"3K0RzZGpyds"
				}
			 ]
		  },
		  { 
			 "id":31814,
			 "song_name":"I Don\u2019T Wanna Live Forever",
			 "day_released":"2017-01-28 09:26:11",
			 "trend":"UK",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_Kingdom.png",
			 "trend_id":"232",
			 "singers":[ 
				{ 
				   "singer_id":"6407",
				   "artist_name":"Zayn"
				},
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"AY9blLYMKnI"
				}
			 ]
		  },
		  { 
			 "id":31812,
			 "song_name":"I Don\u2019T Wanna Live Forever",
			 "day_released":"2017-01-28 09:25:23",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"6407",
				   "artist_name":"Zayn"
				},
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"7F37r50VUTQ"
				}
			 ]
		  },
		  { 
			 "id":30482,
			 "song_name":"I Don't Wanna Live Forever (We Rabbitz & Chelsea Collins Remix)",
			 "day_released":"2017-01-16 13:19:10",
			 "trend":"UK",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_Kingdom.png",
			 "trend_id":"232",
			 "singers":[ 
				{ 
				   "singer_id":"6407",
				   "artist_name":"Zayn"
				},
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"Y3riHRTKaNA"
				}
			 ]
		  },
		  { 
			 "id":30426,
			 "song_name":"I Don't Wanna Live Forever",
			 "day_released":"2017-01-15 10:46:26",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"wZ0ytAsYkaw"
				}
			 ]
		  },
		  { 
			 "id":27065,
			 "song_name":"I Don't Wanna Live Forever (Remix)",
			 "day_released":"2016-12-14 17:38:29",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"12698",
				   "artist_name":"Taylor Swift"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"nNrG_5wLzFU"
				}
			 ]
		  },
		  { 
			 "id":14604,
			 "song_name":"I Wish (My Taylor Swift) (Karboncopy Remix)",
			 "day_released":"2016-07-20 10:26:49",
			 "trend":"USA",
			 "trend_flag":"https:\/\/popnable.com\/images\/flags\/circle\/United_States_of_America.png",
			 "trend_id":"233",
			 "singers":[ 
				{ 
				   "singer_id":"7263",
				   "artist_name":"The Knocks"
				}
			 ],
			 "videos":[ 
				{ 
				   "yt_code":"2kbkLtISd5U"
				}
			 ]
		  }
	   ],
	   "units":{ 
		  "total":"2000000",
		  "used":"109",
		  "left":1999891,
		  "current_request_consume":10
	   }
	}