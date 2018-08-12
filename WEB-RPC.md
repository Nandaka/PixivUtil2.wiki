You need to be logged in to the website.

## User Profile
`https://www.pixiv.net/rpc/get_profile.php?user_ids=<user_id>`

Example: https://www.pixiv.net/rpc/get_profile.php?user_ids=27517

<details><summary>Result</summary>
```javascript

{
	"error" : false,
	"message" : "",
	"body" : [{
			"user_id" : "27517",
			"user_name" : "\u85e4\u539f",
			"user_comment" : "\u25a0Twitter\u2192\r\nhttps:\/\/twitter.com\/fuzichoco\r\n\u25a0Facebook\u2192\r\nhttps:\/\/www.facebook.com\/fuzichoco\r\n\u25a0weibo\u2192\r\nhttp:\/\/weibo.com\/fuzichoco\r\n\r\n\u304a\u554f\u3044\u5408\u308f\u305b\u306f\u4e0b\u8a18\u30e1\u30fc\u30eb\u30a2\u30c9\u30ec\u30b9\u3078\u304a\u9858\u3044\u3044\u305f\u3057\u307e\u3059\u3002\r\nfuzichoko@yahoo.co.jp\r\n\r\n\r\n\u666e\u6bb5\u306f\u300c\u85e4\u3061\u3087\u3053\u300d\u3068\u3044\u3046\u30da\u30f3\u30cd\u30fc\u30e0\u3067\u6d3b\u52d5\u3057\u3066\u307e\u3059\u3002\r\n\u662d\u548c\u30ec\u30c8\u30ed\uff64\u5c11\u5e74\u5c11\u5973\uff64\u8fd1\u672a\u6765\u2026\u305d\u3093\u306a\u611f\u3058\u306e\u7d75\u304c\u597d\u304d\u3067\u3059\uff61\r\n\r\n\u30a4\u30e9\u30b9\u30c8\u306e\u52a0\u5de5\u30fb\u8ee2\u8f09\u306f\u57fa\u672c\u7684\u306b\u8a31\u53ef\u3092\u51fa\u3057\u3066\u3044\u307e\u305b\u3093\u3002\u3054\u4e86\u627f\u4e0b\u3055\u3044\u3002\r\n\u307e\u305f\u3001\u30de\u30a4\u30d4\u30af\u7533\u8acb\u306f\u7d75\u3092\u63cf\u3044\u3066UP\u3057\u3066\u3044\u308b\u65b9\u306e\u307f\u3067\u304a\u9858\u3044\u81f4\u3057\u307e\u3059\u3002\r\n\u203bReprint is prohibited.\r\n\u203bSorry, MyPixiv(P\u53cb) is Painter only.",
			"profile_img" : "https:\/\/i.pximg.net\/user-profile\/img\/2008\/03\/31\/01\/13\/19\/95581_886b0c6eadefd9d6df6a6776a015920d_170.jpg",
			"is_follow" : false,
			"is_premium" : true,
			"restrict" : 0
		}
	]
}
```
</details>

## User Details
`https://app-api.pixiv.net/v1/user/detail?user_id=<user_id>`

Example: https://app-api.pixiv.net/v1/user/detail?user_id=27517

<details><summary>Result</summary>

```javascript
{
	"user" : {
		"id" : 27517,
		"name" : "\u85e4\u539f",
		"account" : "fuzichoco",
		"profile_image_urls" : {
			"medium" : "https:\/\/i.pximg.net\/user-profile\/img\/2008\/03\/31\/01\/13\/19\/95581_886b0c6eadefd9d6df6a6776a015920d_170.jpg"
		},
		"comment" : "\u25a0Twitter\u2192\r\nhttps:\/\/twitter.com\/fuzichoco\r\n\u25a0Facebook\u2192\r\nhttps:\/\/www.facebook.com\/fuzichoco\r\n\u25a0weibo\u2192\r\nhttp:\/\/weibo.com\/fuzichoco\r\n\r\n\u304a\u554f\u3044\u5408\u308f\u305b\u306f\u4e0b\u8a18\u30e1\u30fc\u30eb\u30a2\u30c9\u30ec\u30b9\u3078\u304a\u9858\u3044\u3044\u305f\u3057\u307e\u3059\u3002\r\nfuzichoko@yahoo.co.jp\r\n\r\n\r\n\u666e\u6bb5\u306f\u300c\u85e4\u3061\u3087\u3053\u300d\u3068\u3044\u3046\u30da\u30f3\u30cd\u30fc\u30e0\u3067\u6d3b\u52d5\u3057\u3066\u307e\u3059\u3002\r\n\u662d\u548c\u30ec\u30c8\u30ed\uff64\u5c11\u5e74\u5c11\u5973\uff64\u8fd1\u672a\u6765\u2026\u305d\u3093\u306a\u611f\u3058\u306e\u7d75\u304c\u597d\u304d\u3067\u3059\uff61\r\n\r\n\u30a4\u30e9\u30b9\u30c8\u306e\u52a0\u5de5\u30fb\u8ee2\u8f09\u306f\u57fa\u672c\u7684\u306b\u8a31\u53ef\u3092\u51fa\u3057\u3066\u3044\u307e\u305b\u3093\u3002\u3054\u4e86\u627f\u4e0b\u3055\u3044\u3002\r\n\u307e\u305f\u3001\u30de\u30a4\u30d4\u30af\u7533\u8acb\u306f\u7d75\u3092\u63cf\u3044\u3066UP\u3057\u3066\u3044\u308b\u65b9\u306e\u307f\u3067\u304a\u9858\u3044\u81f4\u3057\u307e\u3059\u3002\r\n\u203bReprint is prohibited.\r\n\u203bSorry, MyPixiv(P\u53cb) is Painter only.",
		"is_followed" : false
	},
	"profile" : {
		"webpage" : "http:\/\/www.fuzichoco.com\/",
		"gender" : "female",
		"birth" : "",
		"birth_day" : "09-30",
		"birth_year" : 0,
		"region" : "Tokyo, Japan",
		"address_id" : 13,
		"country_code" : "",
		"job" : "",
		"job_id" : 0,
		"total_follow_users" : 279,
		"total_follower" : 645464,
		"total_mypixiv_users" : 1541,
		"total_illusts" : 154,
		"total_manga" : 1,
		"total_novels" : 0,
		"total_illust_bookmarks_public" : 4245,
		"total_illust_series" : 0,
		"background_image_url" : null,
		"twitter_account" : "fuzichoco",
		"twitter_url" : "https:\/\/twitter.com\/fuzichoco",
		"pawoo_url" : "https:\/\/pawoo.net\/oauth_authentications\/27517?provider=pixiv",
		"is_premium" : true,
		"is_using_custom_profile_image" : true
	},
	"profile_publicity" : {
		"gender" : "public",
		"region" : "public",
		"birth_day" : "public",
		"birth_year" : "public",
		"job" : "public",
		"pawoo" : true
	},
	"workspace" : {
		"pc" : "Windows10",
		"monitor" : "",
		"tool" : "openCanvas6 \u30fb CLIP STUDIO PAINT PRO\u30fbphotoshopCS5",
		"scanner" : "",
		"tablet" : "",
		"mouse" : "",
		"printer" : "",
		"desktop" : "",
		"music" : "",
		"desk" : "",
		"chair" : "",
		"comment" : "",
		"workspace_image_url" : null
	}
}
```
</details>

## Work Details
`https://www.pixiv.net/rpc/get_work.php?id=<work_id>`

Example: https://www.pixiv.net/rpc/get_work.php?id=69925083

<details><summary>Result</summary>

```javascript
{
	"error" : false,
	"message" : "",
	"body" : {
		"illust" : {
			"illust_id" : "69925083",
			"illust_user_id" : "27517",
			"illust_title" : "\u611b\u3068\u5e0c\u671b\u306e\u7269\u8a9e",
			"illust_ext" : "png",
			"illust_width" : "512",
			"illust_height" : "875",
			"illust_restrict" : "0",
			"illust_x_restrict" : "0",
			"illust_create_date" : "2018-07-30 00:05:46",
			"illust_upload_date" : "2018-07-30 00:05:46",
			"illust_server_id" : "3",
			"illust_hash" : null,
			"illust_type" : "0",
			"illust_sanity_level" : 2,
			"illust_book_style" : "0",
			"illust_page_count" : "1",
			"user_account" : "fuzichoco",
			"user_name" : "\u85e4\u539f",
			"url" : "https:\/\/i.pximg.net\/c\/150x150\/img-master\/img\/2018\/07\/30\/00\/05\/46\/69925083_p0_master1200.jpg",
			"href" : "https:\/\/www.pixiv.net\/member_illust.php?mode=medium\u0026illust_id=69925083"
		},
		"novel" : false
	}
}
```
  </details>


## AJAX Illust Details
`https://www.pixiv.net/ajax/user/<member_id>/illusts?<array of illust ids>`

Example: https://www.pixiv.net/ajax/user/27517/illusts?ids[0]=69446451&ids[1]=69204465&ids[2]=69065999

<details><summary>Result</summary>

```javascript
{
	"error" : false,
	"message" : "",
	"body" : {
		"69446451" : {
			"id" : "69446451",
			"title" : "\u602a\u306f\u95c7\u591c\u306b\u8e0a\u308b",
			"illustType" : 0,
			"xRestrict" : 0,
			"url" : "https:\/\/i.pximg.net\/c\/240x240\/img-master\/img\/2018\/06\/29\/00\/08\/49\/69446451_p0_master1200.jpg",
			"tags" : ["\u30aa\u30ea\u30b8\u30ca\u30eb", "\u72ac\u5f35\u5b50", "\u5341\u4e8c\u751f\u8096", "\u814b", "\u6975\u5f69\u8272\u306e\u9b54\u8853\u5e2b", "\u30b7\u30e7\u30fc\u30c8\u30d1\u30f3\u30c4", "\u3075\u3068\u3082\u3082", "\u30aa\u30ea\u30b8\u30ca\u30eb10000users\u5165\u308a", "\u77ed\u5200"],
			"userId" : "27517",
			"width" : 752,
			"height" : 1100,
			"pageCount" : 1,
			"isBookmarkable" : true,
			"bookmarkData" : null
		},
		"69204465" : {
			"id" : "69204465",
			"title" : "\u900f\u82b1\u56de\u5eca",
			"illustType" : 0,
			"xRestrict" : 0,
			"url" : "https:\/\/i.pximg.net\/c\/240x240\/img-master\/img\/2018\/06\/13\/00\/08\/18\/69204465_p0_master1200.jpg",
			"tags" : ["\u30aa\u30ea\u30b8\u30ca\u30eb", "\u6c34\u4e2d", "\u9752", "\u30d5\u30a1\u30f3\u30bf\u30b8\u30fc", "\u9b5a", "\u91d1\u9aea\u78a7\u773c", "\u30aa\u30ea\u30b8\u30ca\u30eb10000users\u5165\u308a", "\u91d1\u9aea\u30ed\u30f3\u30b0", "\u900f\u660e\u611f", "\u900f\u3051\u30b9\u30ab\u30fc\u30c8"],
			"userId" : "27517",
			"width" : 919,
			"height" : 1300,
			"pageCount" : 1,
			"isBookmarkable" : true,
			"bookmarkData" : null
		}
	}
}

```
</details>

## AJAX Artist Illusts
`https://www.pixiv.net/ajax/user/<member_id>/profile/all`

Note that the work type are separated.

Example: https://www.pixiv.net/ajax/user/1039353/profile/all
<details><summary>Result</summary>

```javascript
{
	"error": false,
	"message": "",
	"body": {
		"illusts": {
			"70114769": {
				"id": "70114769",
				"title": "\u75be\u98a8\u6012\u6fe4",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2018\/08\/10\/00\/00\/04\/70114769_p0_square1200.jpg",
				"tags": ["\u4ed5\u4e8b\u7d75", "Fate\/GrandOrder", "\u5bae\u672c\u6b66\u8535(Fate)", "\u6982\u5ff5\u793c\u88c5", "FGO", "\u30b5\u30fc\u30f4\u30a1\u30f3\u30c8\uff65\u30b5\u30de\u30fc\uff65\u30d5\u30a7\u30b9\u30c6\u30a3\u30d0\u30eb!", "\u672c\u5bb6", "\u6c34\u7740", "\u5f8c\u308d\u306e\u5b58\u5728\u611f", "Fate\/GO10000users\u5165\u308a"],
				"userId": "1039353",
				"width": 512,
				"height": 875,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null
			},
			"70109523": {
				"id": "70109523",
				"title": "\u3008C94\u3009\u304a\u3057\u306a\u304c\u304d\u3008MikaPikaZo\u3009",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2018\/08\/09\/20\/16\/48\/70109523_p0_square1200.jpg",
				"tags": ["\u304a\u54c1\u66f8\u304d"],
				"userId": "1039353",
				"width": 1500,
				"height": 1349,
				"pageCount": 2,
				"isBookmarkable": true,
				"bookmarkData": null
			},
			"70095840": {
				"id": "70095840",
				"title": "\u306b\u3058\u3055\u3093\u3058JK\u7d44Summer",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2018\/08\/09\/00\/00\/01\/70095840_p0_square1200.jpg",
				"tags": ["\u306b\u3058\u3055\u3093\u3058", "\u6708\u30ce\u7f8e\u514e", "\u6a0b\u53e3\u6953", "\u9759\u51db", "\u30d0\u30fc\u30c1\u30e3\u30ebYouTuber", "\u6c34\u7740", "\u30d0\u30fc\u30c1\u30e3\u30ebYouTuber10000users\u5165\u308a"],
				"userId": "1039353",
				"width": 919,
				"height": 1300,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null
			},
			"70059483": {
				"id": "70059483",
				"title": "HOUSE GIRL",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2018\/08\/07\/00\/00\/00\/70059483_p0_square1200.jpg",
				"tags": ["\u30aa\u30ea\u30b8\u30ca\u30eb", "\u5973\u306e\u5b50", "\u30ad\u30e3\u30df\u30bd\u30fc\u30eb\u30ef\u30f3\u30d4\u30fc\u30b9", "\u9ea6\u308f\u3089\u5e3d\u5b50", "\u30b9\u30cb\u30fc\u30ab\u30fc", "\u30ab\u30e9\u30d5\u30eb", "\u30aa\u30ea\u30b8\u30ca\u30eb5000users\u5165\u308a"],
				"userId": "1039353",
				"width": 919,
				"height": 1300,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null
			},
			"70004896": {
				"id": "70004896",
				"title": "LUNA FASION",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2018\/08\/04\/00\/00\/04\/70004896_p0_square1200.jpg",
				"tags": ["\u30aa\u30ea\u30b8\u30ca\u30eb", "\u4ed5\u4e8b\u7d75", "\u8f1d\u591c\u6708", "\u30d0\u30fc\u30c1\u30e3\u30ebYouTuber", "\u672c\u5bb6", "\u30cb\u30fc\u30bd\u30c3\u30af\u30b9", "\u30d0\u30fc\u30c1\u30e3\u30ebYouTuber10000users\u5165\u308a"],
				"userId": "1039353",
				"width": 916,
				"height": 1300,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null
			},
			"69988918": {
				"id": "69988918",
				"title": "\u8f1d\u591c\u6708\u3061\u3083\u3093\u3068\u4ef2\u9593\u305f\u3061\uff01",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2018\/08\/03\/00\/03\/27\/69988918_p0_square1200.jpg",
				"tags": ["\u8f1d\u591c\u6708", "VTuber", "\u30d0\u30fc\u30c1\u30e3\u30ebYouTuber", "\u9b45\u60d1\u306e\u8c37\u9593", "\u9b45\u60d1\u306e\u3075\u3068\u3082\u3082", "\u672c\u5bb6", "\u304a\u308b\u3084\u3093\u3051", "Vtuber\u30aa\u30fc\u30eb\u30b9\u30bf\u30fc", "\u30d0\u30fc\u30c1\u30e3\u30ebYouTuber10000users\u5165\u308a", "\u5168\u54e1\u8a00\u3048\u308b\u304b\u306a\u30c1\u30e3\u30ec\u30f3\u30b8"],
				"userId": "1039353",
				"width": 919,
				"height": 1300,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null
			},
			"69956072": {
				"id": "69956072",
				"title": "\u8863\u88c5\u30c1\u30a7\u30f3\u30b8\uff01",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2018\/08\/01\/00\/00\/01\/69956072_p0_square1200.jpg",
				"tags": ["\u8f1d\u591c\u6708", "\u30ad\u30ba\u30ca\u30a2\u30a4", "\u304a\u3078\u305d", "\u30d0\u30fc\u30c1\u30e3\u30ebYouTuber", "\u8863\u88c5\u30c1\u30a7\u30f3\u30b8", "\u30a2\u30a4\u6708", "\u5973\u306e\u5b50", "\u6df7\u305c\u308b\u306a\u81ea\u7136", "\u30d0\u30fc\u30c1\u30e3\u30ebYouTuber10000users\u5165\u308a"],
				"userId": "1039353",
				"width": 919,
				"height": 1300,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null
			},
			"69660263": {
				"id": "69660263",
				"title": "KAGUYA LUNA LIVE",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2018\/07\/13\/00\/02\/41\/69660263_p0_square1200.jpg",
				"tags": ["\u30aa\u30ea\u30b8\u30ca\u30eb", "\u8f1d\u591c\u6708", "\u4ed5\u4e8b\u7d75", "\u30d0\u30fc\u30c1\u30e3\u30ebYouTuber", "\u672c\u5bb6", "\u30d0\u30fc\u30c1\u30e3\u30ebYouTuber10000users\u5165\u308a"],
				"userId": "1039353",
				"width": 925,
				"height": 1300,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null
			},
			"69232779": {
				"id": "69232779",
				"title": "\u30de\u30b8\u30ab\u30eb\u30df\u30e9\u30a4",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2018\/06\/15\/00\/07\/41\/69232779_p0_square1200.jpg",
				"tags": ["\u521d\u97f3\u30df\u30af", "\u4ed5\u4e8b\u7d75", "\u30de\u30b8\u30ab\u30eb\u30df\u30e9\u30a4", "\u30de\u30b8\u30ab\u30eb\u30df\u30e9\u30a42018", "VOCALOID", "\u672c\u5bb6", "VOCALOID10000users\u5165\u308a"],
				"userId": "1039353",
				"width": 636,
				"height": 900,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null
			},
			"69136211": {
				"id": "69136211",
				"title": "\u8f1d\u591c\u6708\u3068\u4ef2\u9593\u305f\u3061",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2018\/06\/09\/00\/00\/04\/69136211_p0_square1200.jpg",
				"tags": ["\u30aa\u30ea\u30b8\u30ca\u30eb", "\u8f1d\u591c\u6708", "C94", "\u30d0\u30fc\u30c1\u30e3\u30ebYouTuber", "YouTuber", "\u30d0\u30fc\u30c1\u30e3\u30ebYouTuber10000users\u5165\u308a", "\u611b\u3092\u611f\u3058\u305f", "\u30d5\u30a1\u30f3\u30a2\u30fc\u30c8", "\u672c\u5bb6"],
				"userId": "1039353",
				"width": 919,
				"height": 1300,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null
			},
			"69122129": {
				"id": "69122129",
				"title": "\u6c34\u7740\u6e05\u59eb",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2018\/06\/08\/00\/00\/05\/69122129_p0_square1200.jpg",
				"tags": ["Fate\/GrandOrder", "FGO", "\u6e05\u59eb", "\u6e05\u59eb(Fate)", "\u6e05\u59eb(\u6c34\u7740)", "\u304a\u3063\u3071\u3044", "\u6975\u4e0a\u306e\u4e73", "\u30d0\u30fc\u30b5\u30fc\u304b\u308f\u3044\u3044", "\u7adc\u5a18", "Fate\/GO20000users\u5165\u308a"],
				"userId": "1039353",
				"width": 886,
				"height": 1300,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null
			},
			"68591658": {
				"id": "68591658",
				"title": "plus+",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2018\/05\/05\/18\/30\/01\/68591658_p0_square1200.jpg",
				"tags": ["\u30aa\u30ea\u30b8\u30ca\u30eb", "\u5236\u670d", "JK", "\u30aa\u30ea\u30b8\u30ca\u30eb5000users\u5165\u308a", "\u7d46\u5275\u818f"],
				"userId": "1039353",
				"width": 955,
				"height": 1351,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null
			},
			"68533182": null,
			"68519370": null,
			"68455017": null,
			"68435913": null,
			"68360134": null,
			"68214616": null,
			"68024299": null,
			"67926454": null,
			"67898778": null,
			"67860719": null,
			"67860694": null,
			"66716700": null,
			"66509878": null,
			"66492192": null,
			"66458446": null,
			"66414425": null,
			"66385465": null,
			"66372705": null,
			"66318681": null,
			"66304433": null,
			"65871091": null,
			"65690678": null,
			"65548085": null,
			"64740448": null,
			"64337771": null,
			"64337736": null,
			"64319346": null,
			"64304258": null,
			"64265537": null,
			"64258203": null,
			"64203070": null,
			"64099293": null,
			"63633630": null,
			"63546390": null,
			"63443009": null,
			"63342969": null,
			"63242897": null,
			"62841026": null,
			"62730119": null,
			"62684550": null,
			"62636852": null,
			"62593166": null,
			"62529464": null,
			"62490027": null,
			"62369148": null,
			"62233310": null,
			"61838494": null,
			"61602213": null,
			"61485901": null,
			"61391909": null,
			"61380480": null,
			"61150947": null,
			"60701891": null,
			"60599746": null,
			"60593260": null,
			"60556644": null,
			"60525850": null,
			"60390275": null,
			"60367069": null,
			"60318461": null,
			"60219519": null,
			"60078479": null,
			"60062641": null,
			"59575567": null,
			"59557429": null,
			"59452194": null,
			"59391300": null,
			"59222045": null,
			"59114962": null,
			"58964417": null,
			"58381870": null,
			"58331864": null,
			"58267221": null,
			"58145027": null,
			"58099074": null,
			"57971628": null,
			"57959035": null,
			"57724910": null,
			"57603897": null,
			"57581810": null,
			"57349741": null,
			"57175745": null,
			"57061399": null,
			"57017711": null,
			"56973900": null,
			"56786166": null,
			"56684349": null,
			"56664918": null,
			"56561969": null,
			"56402703": null,
			"55757960": null,
			"55497022": null,
			"54969473": null,
			"54652001": null,
			"54299171": null,
			"54283698": null,
			"54191467": null,
			"54022478": null,
			"53756569": null,
			"53457319": null,
			"53428576": null,
			"53005220": null,
			"52937364": null,
			"52829172": null,
			"52544496": null,
			"52396790": null,
			"52323052": null,
			"52234375": null,
			"52201072": null,
			"52105801": null,
			"52071167": null,
			"51910228": null,
			"51846816": null,
			"51304924": null,
			"51204535": null,
			"51160070": null,
			"51040488": null,
			"50981828": null,
			"50606385": null,
			"50578963": null,
			"50461645": null,
			"50362061": null,
			"50138148": null,
			"50023662": null,
			"49813519": null,
			"49736409": null,
			"49704301": null,
			"49661185": null,
			"49546447": null,
			"49507841": null,
			"48988134": null,
			"48695060": null,
			"48443627": null,
			"48325520": null,
			"46902693": null,
			"46654662": null,
			"46395938": null,
			"46291693": null,
			"46217151": null,
			"46181233": null,
			"46165602": null,
			"46165437": null,
			"41886905": null,
			"41806851": null,
			"41419160": null,
			"40386074": null
		},
		"manga": {
			"53517282": {
				"id": "53517282",
				"title": "COMITIA114",
				"illustType": 1,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2015\/11\/13\/20\/05\/08\/53517282_p0_square1200.jpg",
				"tags": ["\u6f2b\u753b", "COMITIA114", "COMITIA", "U\u306e\u5b57\u53e3", "\u30b8\u30e3\u30fc\u30b8", "\u5973\u306e\u5b50\u5ea7\u308a", "\u732b\u3068\u5973\u306e\u5b50", "\u30aa\u30ea\u30b8\u30ca\u30eb3000users\u5165\u308a"],
				"userId": "1039353",
				"width": 640,
				"height": 900,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null
			},
			"49332107": {
				"id": "49332107",
				"title": "\u8266\u3053\u308c\u30ef\u30f3\u30c9\u30ed\u307e\u3068\u3081",
				"illustType": 1,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2015\/03\/17\/22\/33\/59\/49332107_p0_square1200.jpg",
				"tags": ["\u6f2b\u753b", "\u8266\u968a\u3053\u308c\u304f\u3057\u3087\u3093", "\u8266\u3053\u308c", "\u9f8d\u9a64", "\u6e05\u971c", "\u5c71\u57ce", "\u9234\u8c37", "\u30ef\u30f3\u30c9\u30ed", "RJT", "\u8266\u3053\u308c1000users\u5165\u308a"],
				"userId": "1039353",
				"width": 665,
				"height": 888,
				"pageCount": 4,
				"isBookmarkable": true,
				"bookmarkData": null
			},
			"42411133": {
				"id": "42411133",
				"title": "\u98ef\u30c6\u30ed\u3053\u308c\u304f\u3057\u3087\u3093\uff0b\u03b1",
				"illustType": 1,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2014\/03\/22\/23\/07\/54\/42411133_p0_square1200.jpg",
				"tags": ["\u8266\u3053\u308c", "\u98ef\u30c6\u30ed", "\u98ef\u30c6\u30ed\u3053\u308c\u304f\u3057\u3087\u3093", "\u6df1\u591c\u306e\u771f\u5263\u304a\u7d75\u63cf\u304d60\u5206\u4e00\u672c\u52dd\u8ca0", "\u5cf6\u98a8", "\u611b\u5b95", "\u5927\u9cf3", "\u5929\u9f8d", "\u8266\u968a\u3053\u308c\u304f\u3057\u3087\u3093", "\u8266\u3053\u308c100users\u5165\u308a"],
				"userId": "1039353",
				"width": 1104,
				"height": 719,
				"pageCount": 7,
				"isBookmarkable": true,
				"bookmarkData": null
			}
		},
		"novels": [],
		"mangaSeries": [],
		"pickup": [],
		"bookmarkCount": {
			"public": {
				"illust": 1,
				"novel": 0
			},
			"private": {
				"illust": 0,
				"novel": 0
			}
		},
		"zoneConfig": {
			"header": {
				"url": "https:\/\/d.pixiv.org\/show?zone_id=header\u0026format=js\u0026s=1\u0026up=0\u0026a=30\u0026ng=g\u0026l=en\u0026K=1eea5779bab72\u0026ab_test_digits_first=9\u0026ab_test_digits_second=2\u0026Yuid=g2gwZTA95\u0026suid=Pfu72fcjde2aioa7o\u0026num=5b700399130"
			},
			"footer": {
				"url": "https:\/\/d.pixiv.org\/show?zone_id=footer\u0026format=js\u0026s=1\u0026up=0\u0026a=30\u0026ng=g\u0026l=en\u0026K=1eea5779bab72\u0026ab_test_digits_first=9\u0026ab_test_digits_second=2\u0026Yuid=g2gwZTA95\u0026suid=Pfu72fcjdiu4b6k5c\u0026num=5b700399363"
			},
			"logo": {
				"url": "https:\/\/d.pixiv.org\/show?zone_id=logo_side\u0026format=js\u0026s=1\u0026up=0\u0026a=30\u0026ng=g\u0026l=en\u0026K=1eea5779bab72\u0026ab_test_digits_first=9\u0026ab_test_digits_second=2\u0026Yuid=g2gwZTA95\u0026suid=Pfu72fcjdmg2soixy\u0026num=5b700399396"
			}
		}
	}
}
```
</details>

## Other Endpoint
* Illust details, with other illust ids = https://www.pixiv.net/ajax/illust/<work_id> 
   
    Example: https://www.pixiv.net/ajax/illust/69925083

* Illust bookmark data? https://www.pixiv.net/ajax/illust/69925083/bookmarkData
   
* User Info: https://www.pixiv.net/ajax/user/27517

anyone know any endpoint that will list the works id?