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

Note that the work type are separated, use `https://www.pixiv.net/ajax/user/<member_id>/illustmanga/tag/<tag_name>?offset=0&limit=24` for search by tags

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

## AJAX Artist's Bookmarks
`https://www.pixiv.net/ajax/user/<member_id>/illusts/bookmarks?tag=&offset=0&limit=24&rest=show`

https://www.pixiv.net/ajax/user/1039353/illusts/bookmarks?tag=&offset=0&limit=24&rest=show
<details><summary>Result</summary>

```javascript
{
	"error": false,
	"message": "",
	"body": {
		"works": [{
				"id": "69182672",
				"title": "\u304a\u9858\u3044\u3059\u308c\u3070\u7259\u3092\u898b\u305b\u3066\u304f\u308c\u308b\u30b1\u30e2\u30df\u30df\u5a18",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2018\/06\/11\/16\/48\/13\/69182672_p0_square1200.jpg",
				"tags": ["\u9577\u9580(\u30a2\u30ba\u30fc\u30eb\u30ec\u30fc\u30f3)", "\u30a2\u30ba\u30fc\u30eb\u30ec\u30fc\u30f3", "\u53e3\u5185\u6027\u5668", "\u65e7\u9577\u9580", "\u8179\u3082\u6027\u5668", "\u5168\u8eab\u6027\u5668", "\u516b\u91cd\u6b6f", "\u5b58\u5728\u6027\u5668", "\u4eba\u5f62\u81ea\u8d70\u6027\u5668", "\u30a2\u30ba\u30fc\u30eb\u30ec\u30fc\u30f35000users\u5165\u308a"],
				"userId": "355065",
				"width": 1200,
				"height": 1695,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "\u671d\u51ea",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2012\/12\/03\/19\/32\/58\/5493338_c6bf88756db77e5ce7446d3451770f99_170.jpg"
			}, {
				"id": "66515148",
				"title": "\u304a\u306f\u3088\u30aa\u304a\u304a\u304a\u304a\u304a\u304a\u304a\u304a\u304a\u304a\u304a\u304a\u304a\u304a\u304a\u304a\u304a\u304a\u304a\u304a",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2017\/12\/29\/09\/31\/55\/66515148_p0_square1200.jpg",
				"tags": ["\u8f1d\u591c\u6708", "\u30d0\u30fc\u30c1\u30e3\u30ebYouTuber", "\u9b45\u60d1\u306e\u8c37\u9593", "\u30d0\u30fc\u30c1\u30e3\u30ebYouTuber1000users\u5165\u308a", "\u9996\u7d5e\u3081\u30cf\u30e0\u592a\u90ce"],
				"userId": "19880053",
				"width": 892,
				"height": 1200,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "\u308c\u3044\u306a\u307e",
				"profileImageUrl": "https:\/\/s.pximg.net\/common\/images\/no_profile.png"
			}, {
				"id": "68735737",
				"title": "+\uff0a\uff61\uff65\uff9f+",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2018\/05\/14\/00\/00\/07\/68735737_p0_square1200.jpg",
				"tags": ["\u521d\u97f3\u30df\u30af", "VOCALOID", "\u30de\u30b8\u30ab\u30eb\u30df\u30e9\u30a42018", "VOCALOID10000users\u5165\u308a", "\u30de\u30cb\u30ad\u30e5\u30a2"],
				"userId": "1589657",
				"width": 1069,
				"height": 1022,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "hakusai",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2012\/09\/09\/13\/06\/05\/5127538_cad7e119d963b6d0fcfee0cbb7637984_170.jpg"
			}, {
				"id": "68294849",
				"title": "SNOW MIKU 2019 \u8863\u88c5\u5e94\u63f4",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2018\/04\/19\/00\/00\/04\/68294849_p0_square1200.jpg",
				"tags": ["\u521d\u97f3\u30df\u30af", "VOCALOID", "2019\u5e74\u96ea\u30df\u30af\u8863\u88c5", "\u7f8e\u3057\u3044", "VOCALOID10000users\u5165\u308a", "\u30c1\u30e7\u30fc\u30ab\u30fc", "\u96ea\u30df\u30af", "\u96ea\u30df\u30af2019"],
				"userId": "6327914",
				"width": 744,
				"height": 1052,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "Linfi-MUU",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2016\/08\/25\/17\/43\/32\/11405573_5136e905a4f76b81f6e7da5e7fe67e5e_170.png"
			}, {
				"id": "68318262",
				"title": "\u30de\u30b8\u30ab\u30eb\u30df\u30e9\u30a42018SD",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2018\/04\/20\/20\/04\/08\/68318262_p0_square1200.jpg",
				"tags": ["\u30de\u30b8\u30ab\u30eb\u30df\u30e9\u30a4", "\u30de\u30b8\u30ab\u30eb\u30df\u30e9\u30a42018", "\u521d\u97f3\u30df\u30af", "\u30df\u30af", "VOCALOID", "\u30dc\u30fc\u30ab\u30ed\u30a4\u30c9", "\u5de1\u97f3\u30eb\u30ab", "\u93e1\u97f3\u30ea\u30f3", "\u93e1\u97f3\u30ec\u30f3", "KAITO"],
				"userId": "2764844",
				"width": 900,
				"height": 637,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "\u5bfa\u7530\u3066\u3089",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2018\/07\/06\/20\/14\/18\/14450623_1590aac45b8c94eaa84afcb2299766e8_170.jpg"
			}, {
				"id": "66453296",
				"title": "\u5148\u8f29\u4eca\u5e74\u3082\u30af\u30ea\u307c\u3063\u3061\u3059\u304b\uff5e\uff1f\uff57\u30a6\u30b1\u308b\uff57\uff57",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2017\/12\/25\/21\/24\/59\/66453296_p0_square1200.jpg",
				"tags": ["\u8f1d\u591c\u6708", "\u30d0\u30fc\u30c1\u30e3\u30ebYouTuber", "\u9996\u7d5e\u3081\u30cf\u30e0\u592a\u90ce", "\u814b", "\u5c45\u9152\u5c4b", "\u9b45\u60d1\u306e\u3075\u3068\u3082\u3082", "\u30d0\u30fc\u30c1\u30e3\u30ebYouTuber10000users\u5165\u308a", "YouTuber", "\u6a2a\u4e73", "\u9b5a\u773c"],
				"userId": "6271779",
				"width": 1242,
				"height": 1680,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "\u3050\u308c\u30fc\u3068\u3082\u3059",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2015\/01\/11\/18\/43\/45\/8832491_096fc30b2f2668fce3231c012b09cd3d_170.jpg"
			}, {
				"id": "66423991",
				"title": "\u9996\u7d5e\u3081\u516c",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2017\/12\/24\/14\/40\/19\/66423991_p0_square1200.jpg",
				"tags": ["\u8f1d\u591c\u6708", "\u9b45\u60d1\u306e\u8c37\u9593", "\u5de8\u4e73", "\u30d0\u30fc\u30c1\u30e3\u30ebYouTuber", "\u30d0\u30fc\u30c1\u30e3\u30ebYouTuber5000users\u5165\u308a", "\u304a\u3063\u3071\u3044"],
				"userId": "2960453",
				"width": 829,
				"height": 1006,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "\u667a\u5f18\uff20\u4e09\u65e5\u76ee\u6771C-30b",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2015\/06\/04\/01\/44\/52\/9447297_9e6974ae3c2f323a0a91f26dc9a645f4_170.jpg"
			}, {
				"id": "64169749",
				"title": "\u3089\u304f\u304c\u304d",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2017\/08\/01\/20\/59\/48\/64169749_p0_square1200.jpg",
				"tags": ["\u7269\u7406\u7684\u306b\u5b64\u7acb\u3057\u3066\u3044\u308b\u4ffa\u306e\u9ad8\u6821\u751f\u6d3b", "\u7adc\u7530\u5ddd\u30a8\u30ea\u30a2\u30b9"],
				"userId": "26091532",
				"width": 1479,
				"height": 1785,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "\u3042\u307e\u304f\u3061",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2017\/07\/13\/17\/58\/10\/12852292_c8eedd254bbafe41b01b238020b4b2a0_170.png"
			}, {
				"id": "65398586",
				"title": "Roman",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2017\/10\/12\/14\/43\/54\/65398586_p0_square1200.jpg",
				"tags": ["SoundHorizon", "Roman", "\u9ed2\u30bf\u30a4\u30c4", "\u53cc\u5b50", "\u30f4\u30a3\u30aa\u30ec\u30c3\u30c8", "\u30aa\u30eb\u30bf\u30f3\u30b9", "\u30d5\u30ea\u30eb", "SoundHorizon10000users\u5165\u308a"],
				"userId": "2948941",
				"width": 798,
				"height": 911,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "\u30b7\u30a8\u30e9",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2017\/11\/20\/19\/31\/03\/13477921_208f2483fa5d6b041b344a04065c3f7b_170.jpg"
			}, {
				"id": "65140724",
				"title": "\u5f92\u7136",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2017\/09\/26\/04\/38\/51\/65140724_p0_square1200.jpg",
				"tags": ["\u30aa\u30ea\u30b8\u30ca\u30eb", "\u7537\u306e\u5b50", "\u6559\u5ba4", "\u30aa\u30ea\u30b8\u30ca\u30eb3000users\u5165\u308a"],
				"userId": "63727",
				"width": 1500,
				"height": 1000,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "\u30cf\u30ca",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2015\/10\/02\/15\/33\/46\/9949183_aa395995bd23c3c3563a0b4d0c6c0ed7_170.png"
			}, {
				"id": "65014408",
				"title": "RE:BEL ROBOTIKA",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2017\/09\/18\/00\/33\/52\/65014408_p0_square1200.jpg",
				"tags": ["\u30aa\u30ea\u30b8\u30ca\u30eb", "\u5275\u4f5c", "RE:BEL_ROBOTIKA"],
				"userId": "1249098",
				"width": 2537,
				"height": 1713,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "\u30b5\u30a4\u30c8\u30fc@FANBOX\u958b\u8a2d\uff01",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2015\/04\/21\/00\/34\/41\/9262731_c59b2d62d8f4693ac246403ff6b4e1ed_170.png"
			}, {
				"id": "64908838",
				"title": "\u3010\u5275\u4f5cBL\u3011\u3046\u3057\u308d\u306e\u4e8c\u968e\u5802",
				"illustType": 1,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2017\/09\/11\/18\/47\/55\/64908838_p0_square1200.jpg",
				"tags": ["\u6f2b\u753b", "\u5275\u4f5cBL", "\u9752\u6625", "\u4e8c\u968e\u5802\u541b\u9811\u5f35\u308c", "\u30aa\u30ea\u30b8\u30ca\u30eb\u6f2b\u753b", "\u304b\u308f\u3044\u3044", "\u885d\u6483\u306e\u5c55\u958b", "\u7d9a\u7de8\u5e0c\u671b", "\u30aa\u30ea\u30b8\u30ca\u30eb50000users\u5165\u308a"],
				"userId": "17601154",
				"width": 1240,
				"height": 1754,
				"pageCount": 23,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "\u25c7\u25c6",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2017\/06\/12\/23\/32\/06\/12693113_ce2834263ab37f74322f1d04eafbe2c3_170.jpg"
			}, {
				"id": "64702530",
				"title": "\u3058\u3085\u3063\u3057\u3085\u3046\u306d\u3093\uff01",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2017\/08\/31\/00\/12\/58\/64702530_p0_square1200.jpg",
				"tags": ["VOCALOID", "\u521d\u97f3\u30df\u30af", "\u521d\u97f3\u30df\u30af\u751f\u8a95\u796d2017", "VOCALOID1000users\u5165\u308a"],
				"userId": "4234106",
				"width": 1800,
				"height": 3087,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "MACOZI@\u304a\u4ed5\u4e8b\u52df\u96c6\u4e2d",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2014\/04\/06\/14\/42\/32\/7706855_0bbbb5431a86721e722bbc492dadb4fd_170.png"
			}, {
				"id": "64515352",
				"title": "\u2764\u25b3",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2017\/08\/20\/00\/04\/38\/64515352_p0_square1200.jpg",
				"tags": ["\u30ac\u30f4\u30ea\u30fc\u30eb\u30c9\u30ed\u30c3\u30d7\u30a2\u30a6\u30c8", "\u5929\u771f=\u30ac\u30f4\u30ea\u30fc\u30eb=\u30db\u30ef\u30a4\u30c8", "Gabriel", "\u6c34\u7740", "\u5c3b\u795e\u69d8", "\u30d1\u30e9\u30bd\u30eb", "\u91d1\u9aea\u30ed\u30f3\u30b0", "\u814b", "\u30ac\u30f4\u30ea\u30fc\u30eb\u30c9\u30ed\u30c3\u30d7\u30a2\u30a6\u30c85000users\u5165\u308a"],
				"userId": "9927548",
				"width": 2480,
				"height": 3507,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "KENTllaall",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2017\/11\/09\/15\/37\/24\/13436402_cc32e7211edee41480f57fdac49e861d_170.jpg"
			}, {
				"id": "64535234",
				"title": "\u6d74\u8863\u3068\u91d1\u9b5a",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2017\/08\/21\/00\/03\/22\/64535234_p0_square1200.jpg",
				"tags": ["\u30aa\u30ea\u30b8\u30ca\u30eb", "\u6d74\u8863", "\u91d1\u9b5a", "\u6c34\u65cf\u9928", "\u30a2\u30c3\u30d7\u30b9\u30bf\u30a4\u30eb", "\u7c2a", "\u3046\u306a\u3058", "\u6c34\u69fd", "\u30aa\u30ea\u30b8\u30ca\u30eb30000users\u5165\u308a"],
				"userId": "9427",
				"width": 1800,
				"height": 1037,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "\u30a2\u30de\u30ac\u30a4\u30bf\u30ed\u30fc",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2013\/02\/26\/10\/51\/13\/5881325_62d6c9920851ae22e9de9822cd5f0b40_170.jpg"
			}, {
				"id": "64526945",
				"title": "\u30e1\u30ed\u30a6\u30fb\u30a4\u30a8\u30ed\u30fc",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2017\/08\/20\/17\/47\/53\/64526945_p0_square1200.jpg",
				"tags": ["\u30a2\u30a4\u30c9\u30eb\u30de\u30b9\u30bf\u30fc\u30b7\u30f3\u30c7\u30ec\u30e9\u30ac\u30fc\u30eb\u30ba", "\u3086\u304b\u3086\u304b\u306e\u308a\u3053", "\u6c34\u672c\u3086\u304b\u308a", "\u4e2d\u91ce\u6709\u9999", "\u690e\u540d\u6cd5\u5b50", "\u30e1\u30ed\u30a6\u30fb\u30a4\u30a8\u30ed\u30fc", "\u30a2\u30a4\u30de\u30b910000users\u5165\u308a", "\u4ef0\u81e5", "Kawaii_make_MY_day!", "\u30a6\u30a3\u30f3\u30af"],
				"userId": "4501146",
				"width": 850,
				"height": 1201,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "\u30bd\u30f3\u30bd\u30bd",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2013\/07\/13\/01\/23\/44\/6500356_3a9d1a60ff7dc96220598e25f5589b9c_170.jpg"
			}, {
				"id": "64529896",
				"title": "\u504f\u611b\u30aa\u30ed\u30b8\u30fc",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2017\/08\/20\/20\/37\/38\/64529896_p0_square1200.jpg",
				"tags": ["\u30aa\u30ea\u30b8\u30ca\u30eb", "\u504f\u611b\u30aa\u30ed\u30b8\u30fc", "\u672c\u5bb6", "\u30aa\u30ea\u30b8\u30ca\u30eb100users\u5165\u308a"],
				"userId": "2308426",
				"width": 1200,
				"height": 674,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "\u3059\u305a\u304b",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2017\/10\/19\/11\/31\/52\/13358734_a38691939aa86953da88d2e56749f291_170.png"
			}, {
				"id": "64489105",
				"title": "FGO\u307e\u3068\u3081\uff12",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2017\/08\/18\/20\/19\/45\/64489105_p0_square1200.jpg",
				"tags": ["Fate\/GrandOrder", "\u30cd\u30ed\u30fb\u30af\u30e9\u30a6\u30c7\u30a3\u30a6\u30b9", "\u30cb\u30c8\u30af\u30ea\u30b9", "\u6c96\u7530", "\u5c3b\u795e\u69d8", "Fate\/GO1000users\u5165\u308a"],
				"userId": "924732",
				"width": 786,
				"height": 1100,
				"pageCount": 4,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "\u30b3\u30d0\u30b7\u30b3",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2012\/02\/07\/14\/29\/21\/4175634_41f9805548ded10ef556de7117ea1963_170.gif"
			}, {
				"id": "63611087",
				"title": "\u96e8\u306e\u65e5\u306e\u30b8\u30e3\u30f3\u30cc\u30fb\u30aa\u30eb\u30bf",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2017\/06\/29\/00\/06\/55\/63611087_p0_square1200.jpg",
				"tags": ["\u30b8\u30e3\u30f3\u30cc\u30fb\u30aa\u30eb\u30bf", "FGO", "Fate\/GrandOrder", "\u30d3\u30cb\u30fc\u30eb\u5098", "\u732b\u3068\u5973\u306e\u5b50", "\u3057\u3083\u304c\u307f", "\u3053\u308c\u306f\u3044\u3044\u3075\u3068\u3082\u3082", "Fate\/GO20000users\u5165\u308a"],
				"userId": "3079252",
				"width": 640,
				"height": 1018,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "\u6797\u3051\u3090@1\u65e5\u76eeA45b",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2017\/12\/07\/20\/45\/33\/13537069_411706a314caee76cb9840d05479804f_170.jpg"
			}, {
				"id": "64166790",
				"title": "152cm",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2017\/08\/01\/18\/00\/38\/64166790_p0_square1200.jpg",
				"tags": ["FGO", "Fate\/GrandOrder", "\u7e54\u7530\u4fe1\u9577", "\u7e54\u7530\u4fe1\u9577(Fate)", "\u6c96\u7530\u7dcf\u53f8", "\u6c96\u7530\u7dcf\u53f8(Fate)", "\u30ce\u30c3\u30d6", "\u3061\u3073\u30ce\u30d6", "\u30de\u30f3\u30c8", "Fate\/GO30000users\u5165\u308a"],
				"userId": "3869665",
				"width": 1024,
				"height": 609,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "\u6cb3CY",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2016\/05\/31\/14\/38\/50\/11002845_8506eb1a3648f39fdf399e749988688b_170.jpg"
			}, {
				"id": "59893669",
				"title": "\u300c\u4ed5\u4e8b\u7d75\u300d\u9b51\u9b45\u4e4b\u5377",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2016\/11\/11\/11\/30\/00\/59893669_p0_square1200.jpg",
				"tags": ["\u9634\u9633\u5e08", "\u4ed5\u4e8b\u7d75", "\u9670\u967d\u5e2b", "\u516b\u767e\u6bd4\u4e18\u5c3c", "\u30af\u30ea\u30c3\u30af\u63a8\u5968", "\u5973\u306e\u5b50", "\u30e1\u30a4\u30ad\u30f3\u30b0\u5e0c\u671b!", "\u4e00\u76ee\u8fde", "\u9670\u967d\u5e2b50000users\u5165\u308a"],
				"userId": "74184",
				"width": 1500,
				"height": 2113,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "\u96f6\uff20\u901a\u8ca9\u59cb\u3081\u305f",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2017\/04\/27\/10\/00\/38\/12474975_a0a699ea19f387df0f98bc5a9b7d26d3_170.png"
			}, {
				"id": "63506345",
				"title": "\u30ab\u30eb\u30ca\u3055\u3093",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2017\/06\/26\/14\/00\/22\/63506345_p0_square1200.jpg",
				"tags": ["\u30ab\u30eb\u30ca(Fate)", "Fate\/GrandOrder", "FGO", "\u3075\u3064\u304f\u3057\u3044", "\u5c0a\u3044", "Fate\/GO1000users\u5165\u308a", "Fate\/Apocrypha1000users\u5165\u308a"],
				"userId": "88095",
				"width": 879,
				"height": 1500,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "\u590f\u5b50",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2017\/12\/26\/21\/24\/56\/13607064_ba50d967a07ee80297daa01553f10dab_170.png"
			}, {
				"id": "63181921",
				"title": "\u6620\u753b\u300e\u30dd\u30c3\u30d4\u30f3Q\u300f\u30c6\u30a3\u30b6\u30fc\u30dd\u30b9\u30bf\u30fc\u4f5c\u696d\u5de5\u7a0b",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2017\/06\/02\/12\/18\/41\/63181921_p0_square1200.jpg",
				"tags": ["\u30dd\u30c3\u30d4\u30f3Q", "\u4f5c\u696d\u5de5\u7a0b", "\u30dd\u30c3\u30d4\u30f3Q1000users\u5165\u308a", "\u5c0f\u6e4a\u4f0a\u7d14", "\u65e5\u5ca1\u84bc", "\u53cb\u7acb\u5c0f\u590f", "\u5927\u9053\u3042\u3055\u3072", "\u90fd\u4e45\u4e95\u6c99\u7d00"],
				"userId": "178217",
				"width": 827,
				"height": 1170,
				"pageCount": 7,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "\u9ed2\u661f\u7d05\u767d",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2017\/05\/18\/16\/46\/03\/12574379_c10a3d47a4e80ac77352b9ab536381e4_170.jpg"
			}, {
				"id": "63139149",
				"title": "\u3057\u304d\u3057\u3076\u30e9\u30f3\u30b8\u30a7\u30ea\u30fc",
				"illustType": 0,
				"xRestrict": 0,
				"url": "https:\/\/i.pximg.net\/c\/250x250_80_a2\/img-master\/img\/2017\/05\/30\/10\/30\/45\/63139149_p0_square1200.jpg",
				"tags": ["\u30a2\u30a4\u30c9\u30eb\u30de\u30b9\u30bf\u30fc\u30b7\u30f3\u30c7\u30ec\u30e9\u30ac\u30fc\u30eb\u30ba", "\u4e0b\u7740", "\u6e0b\u8c37\u51db", "\u4e00\u30ce\u702c\u5fd7\u5e0c", "\u5c3b\u795e\u69d8", "\u30e9\u30f3\u30b8\u30a7\u30ea\u30fc", "\u30a2\u30a4\u30de\u30b91000users\u5165\u308a", "\u3057\u304d\u308a\u3093"],
				"userId": "2681670",
				"width": 800,
				"height": 1130,
				"pageCount": 1,
				"isBookmarkable": true,
				"bookmarkData": null,
				"userName": "ERIMO",
				"profileImageUrl": "https:\/\/i.pximg.net\/user-profile\/img\/2015\/04\/19\/16\/42\/00\/9255846_f420c41fb36bffcdc1c4b12332713069_170.png"
			}
		],
		"total": 390
	}
}
```
</details>

## Other Endpoint
* Illust details, with other illust ids = https://www.pixiv.net/ajax/illust/<work_id> 
   
    Example: https://www.pixiv.net/ajax/illust/69925083

* Illust bookmark data? https://www.pixiv.net/ajax/illust/69925083/bookmarkData
   
* User Info: https://www.pixiv.net/ajax/user/27517
