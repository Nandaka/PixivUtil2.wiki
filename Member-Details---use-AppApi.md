# Artist Details
- Url https://app-api.pixiv.net/v1/user/detail?user_id=<user_id&gt;
- Sample Response
```javascript
{
	"user" : {
		"id" : 13507477,
		"name" : "B.Bor\u72fc\u5c0f\u53c1er",
		"account" : "b_bor",
		"profile_image_urls" : {
			"medium" : "https:\/\/i3.pixiv.net\/user-profile\/img\/2015\/11\/30\/00\/51\/09\/10179654_dce86c655eef39baaec4282b2f593da2_170.jpg"
		},
		"comment" : "\u91ce\u751f\u539f\u753b\u5e08\u4e00\u53ea\uff0c\u4f4e\u4ea7\u5751\u591a\u3002",
		"is_followed" : false
	},
	"profile" : {
		"webpage" : "http:\/\/weibo.com\/678305398",
		"gender" : "male",
		"birth" : "1990-08-30",
		"region" : "",
		"job" : "Self-Employed",
		"total_follow_users" : 6,
		"total_follower" : 27114,
		"total_mypixiv_users" : 3,
		"total_illusts" : 3,
		"total_manga" : 0,
		"total_novels" : 0,
		"total_illust_bookmarks_public" : 1,
		"background_image_url" : "https:\/\/source.pixiv.net\/common\/images\/bg\/star02.png",
		"twitter_account" : "",
		"twitter_url" : null,
		"is_premium" : true
	},
	"workspace" : {
		"pc" : "",
		"monitor" : "",
		"tool" : "",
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

# Image List
- Url = https://app-api.pixiv.net/v1/user/illusts?user_id=<member_id&gt;&type=illust&offset=0
- Sample Response
```javascript
{
	"illusts" : [{
			"id" : 59590034,
			"title" : "Light",
			"type" : "illust",
			"image_urls" : {
				"square_medium" : "https:\/\/i.pximg.net\/c\/360x360_70\/img-master\/img\/2016\/10\/22\/22\/14\/30\/59590034_p0_square1200.jpg",
				"medium" : "https:\/\/i.pximg.net\/c\/540x540_70\/img-master\/img\/2016\/10\/22\/22\/14\/30\/59590034_p0_master1200.jpg",
				"large" : "https:\/\/i.pximg.net\/c\/600x1200_90\/img-master\/img\/2016\/10\/22\/22\/14\/30\/59590034_p0_master1200.jpg"
			},
			"caption" : "\u591c\u7a7a\u4e2d\u6700\u95ea\u4eae\u7684\u55b5\u003Cbr \/\u003E\u003Cbr \/\u003E\u5173\u4e8e\u6807\u7b7e\uff0c\u6211\u5b9e\u5728\u662f\u4e0d\u4f1a\u586b",
			"restrict" : 0,
			"user" : {
				"id" : 13507477,
				"name" : "B.Bor\u72fc\u5c0f\u53c1er",
				"account" : "b_bor",
				"profile_image_urls" : {
					"medium" : "https:\/\/i3.pixiv.net\/user-profile\/img\/2015\/11\/30\/00\/51\/09\/10179654_dce86c655eef39baaec4282b2f593da2_170.jpg"
				},
				"is_followed" : false
			},
			"tags" : [{
					"name" : "\u732b\u8033"
				}, {
					"name" : "\u55b5\u55b5\u55b5~"
				}
			],
			"tools" : ["Photoshop"],
			"create_date" : "2016-10-22T22:14:30+09:00",
			"page_count" : 5,
			"width" : 1828,
			"height" : 1829,
			"sanity_level" : 4,
			"meta_single_page" : {},
			"meta_pages" : [{
					"image_urls" : {
						"square_medium" : "https:\/\/i.pximg.net\/c\/360x360_70\/img-master\/img\/2016\/10\/22\/22\/14\/30\/59590034_p0_square1200.jpg",
						"medium" : "https:\/\/i.pximg.net\/c\/540x540_70\/img-master\/img\/2016\/10\/22\/22\/14\/30\/59590034_p0_master1200.jpg",
						"large" : "https:\/\/i.pximg.net\/c\/600x1200_90\/img-master\/img\/2016\/10\/22\/22\/14\/30\/59590034_p0_master1200.jpg",
						"original" : "https:\/\/i3.pixiv.net\/img-original\/img\/2016\/10\/22\/22\/14\/30\/59590034_p0.jpg"
					}
				}, {
					"image_urls" : {
						"square_medium" : "https:\/\/i.pximg.net\/c\/360x360_70\/img-master\/img\/2016\/10\/22\/22\/14\/30\/59590034_p1_square1200.jpg",
						"medium" : "https:\/\/i.pximg.net\/c\/540x540_70\/img-master\/img\/2016\/10\/22\/22\/14\/30\/59590034_p1_master1200.jpg",
						"large" : "https:\/\/i.pximg.net\/c\/600x1200_90\/img-master\/img\/2016\/10\/22\/22\/14\/30\/59590034_p1_master1200.jpg",
						"original" : "https:\/\/i3.pixiv.net\/img-original\/img\/2016\/10\/22\/22\/14\/30\/59590034_p1.jpg"
					}
				}, {
					"image_urls" : {
						"square_medium" : "https:\/\/i.pximg.net\/c\/360x360_70\/img-master\/img\/2016\/10\/22\/22\/14\/30\/59590034_p2_square1200.jpg",
						"medium" : "https:\/\/i.pximg.net\/c\/540x540_70\/img-master\/img\/2016\/10\/22\/22\/14\/30\/59590034_p2_master1200.jpg",
						"large" : "https:\/\/i.pximg.net\/c\/600x1200_90\/img-master\/img\/2016\/10\/22\/22\/14\/30\/59590034_p2_master1200.jpg",
						"original" : "https:\/\/i3.pixiv.net\/img-original\/img\/2016\/10\/22\/22\/14\/30\/59590034_p2.jpg"
					}
				}, {
					"image_urls" : {
						"square_medium" : "https:\/\/i.pximg.net\/c\/360x360_70\/img-master\/img\/2016\/10\/22\/22\/14\/30\/59590034_p3_square1200.jpg",
						"medium" : "https:\/\/i.pximg.net\/c\/540x540_70\/img-master\/img\/2016\/10\/22\/22\/14\/30\/59590034_p3_master1200.jpg",
						"large" : "https:\/\/i.pximg.net\/c\/600x1200_90\/img-master\/img\/2016\/10\/22\/22\/14\/30\/59590034_p3_master1200.jpg",
						"original" : "https:\/\/i3.pixiv.net\/img-original\/img\/2016\/10\/22\/22\/14\/30\/59590034_p3.jpg"
					}
				}, {
					"image_urls" : {
						"square_medium" : "https:\/\/i.pximg.net\/c\/360x360_70\/img-master\/img\/2016\/10\/22\/22\/14\/30\/59590034_p4_square1200.jpg",
						"medium" : "https:\/\/i.pximg.net\/c\/540x540_70\/img-master\/img\/2016\/10\/22\/22\/14\/30\/59590034_p4_master1200.jpg",
						"large" : "https:\/\/i.pximg.net\/c\/600x1200_90\/img-master\/img\/2016\/10\/22\/22\/14\/30\/59590034_p4_master1200.jpg",
						"original" : "https:\/\/i3.pixiv.net\/img-original\/img\/2016\/10\/22\/22\/14\/30\/59590034_p4.jpg"
					}
				}
			],
			"total_view" : 11419,
			"total_bookmarks" : 141,
			"is_bookmarked" : false,
			"visible" : true,
			"is_muted" : false,
			"total_comments" : 20
		}, {
			"id" : 59530998,
			"title" : "Server maintenance",
			"type" : "illust",
			"image_urls" : {
				"square_medium" : "https:\/\/i.pximg.net\/c\/360x360_70\/img-master\/img\/2016\/10\/22\/21\/32\/22\/59530998_p0_square1200.jpg",
				"medium" : "https:\/\/i.pximg.net\/c\/540x540_70\/img-master\/img\/2016\/10\/22\/21\/32\/22\/59530998_p0_master1200.jpg",
				"large" : "https:\/\/i.pximg.net\/c\/600x1200_90\/img-master\/img\/2016\/10\/22\/21\/32\/22\/59530998_p0_master1200.jpg"
			},
			"caption" : "\u670d\u52a1\u5668\u7ef4\u62a4 \u4eca\u5929\u53bb\u901b\u8857\u003Cbr \/\u003E\u003Cbr \/\u003E\u6e23\u6d6a\u9644\u58c1\u7eb8\u5c3a\u5bf8\uff08\u624b\u673a\uff06\u663e\u793a\u5668\uff09",
			"restrict" : 0,
			"user" : {
				"id" : 13507477,
				"name" : "B.Bor\u72fc\u5c0f\u53c1er",
				"account" : "b_bor",
				"profile_image_urls" : {
					"medium" : "https:\/\/i3.pixiv.net\/user-profile\/img\/2015\/11\/30\/00\/51\/09\/10179654_dce86c655eef39baaec4282b2f593da2_170.jpg"
				},
				"is_followed" : false
			},
			"tags" : [{
					"name" : "\u5c3b\u795e\u69d8"
				}, {
					"name" : "\u540c\u4eba"
				}, {
					"name" : "\u5b88\u671b\u5148\u950b"
				}, {
					"name" : "\u30aa\u30fc\u30d0\u30fc\u30a6\u30a9\u30c3\u30c1"
				}, {
					"name" : "overwatch"
				}, {
					"name" : "\u6975\u4e0a\u306e\u5c3b"
				}, {
					"name" : "\u30bf\u30e2\u30ea\u5036\u697d\u90e8"
				}, {
					"name" : "\u5468\u7f8e\u7075"
				}, {
					"name" : "Tracer"
				}, {
					"name" : "R-18"
				}
			],
			"tools" : ["Photoshop"],
			"create_date" : "2016-10-18T21:21:32+09:00",
			"page_count" : 5,
			"width" : 1081,
			"height" : 1080,
			"sanity_level" : 6,
			"meta_single_page" : {},
			"meta_pages" : [{
					"image_urls" : {
						"square_medium" : "https:\/\/i.pximg.net\/c\/360x360_70\/img-master\/img\/2016\/10\/22\/21\/32\/22\/59530998_p0_square1200.jpg",
						"medium" : "https:\/\/i.pximg.net\/c\/540x540_70\/img-master\/img\/2016\/10\/22\/21\/32\/22\/59530998_p0_master1200.jpg",
						"large" : "https:\/\/i.pximg.net\/c\/600x1200_90\/img-master\/img\/2016\/10\/22\/21\/32\/22\/59530998_p0_master1200.jpg",
						"original" : "https:\/\/i3.pixiv.net\/img-original\/img\/2016\/10\/22\/21\/32\/22\/59530998_p0.jpg"
					}
				}, {
					"image_urls" : {
						"square_medium" : "https:\/\/i.pximg.net\/c\/360x360_70\/img-master\/img\/2016\/10\/22\/21\/32\/22\/59530998_p1_square1200.jpg",
						"medium" : "https:\/\/i.pximg.net\/c\/540x540_70\/img-master\/img\/2016\/10\/22\/21\/32\/22\/59530998_p1_master1200.jpg",
						"large" : "https:\/\/i.pximg.net\/c\/600x1200_90\/img-master\/img\/2016\/10\/22\/21\/32\/22\/59530998_p1_master1200.jpg",
						"original" : "https:\/\/i3.pixiv.net\/img-original\/img\/2016\/10\/22\/21\/32\/22\/59530998_p1.jpg"
					}
				}, {
					"image_urls" : {
						"square_medium" : "https:\/\/i.pximg.net\/c\/360x360_70\/img-master\/img\/2016\/10\/22\/21\/32\/22\/59530998_p2_square1200.jpg",
						"medium" : "https:\/\/i.pximg.net\/c\/540x540_70\/img-master\/img\/2016\/10\/22\/21\/32\/22\/59530998_p2_master1200.jpg",
						"large" : "https:\/\/i.pximg.net\/c\/600x1200_90\/img-master\/img\/2016\/10\/22\/21\/32\/22\/59530998_p2_master1200.jpg",
						"original" : "https:\/\/i3.pixiv.net\/img-original\/img\/2016\/10\/22\/21\/32\/22\/59530998_p2.jpg"
					}
				}, {
					"image_urls" : {
						"square_medium" : "https:\/\/i.pximg.net\/c\/360x360_70\/img-master\/img\/2016\/10\/22\/21\/32\/22\/59530998_p3_square1200.jpg",
						"medium" : "https:\/\/i.pximg.net\/c\/540x540_70\/img-master\/img\/2016\/10\/22\/21\/32\/22\/59530998_p3_master1200.jpg",
						"large" : "https:\/\/i.pximg.net\/c\/600x1200_90\/img-master\/img\/2016\/10\/22\/21\/32\/22\/59530998_p3_master1200.jpg",
						"original" : "https:\/\/i3.pixiv.net\/img-original\/img\/2016\/10\/22\/21\/32\/22\/59530998_p3.jpg"
					}
				}, {
					"image_urls" : {
						"square_medium" : "https:\/\/i.pximg.net\/c\/360x360_70\/img-master\/img\/2016\/10\/22\/21\/32\/22\/59530998_p4_square1200.jpg",
						"medium" : "https:\/\/i.pximg.net\/c\/540x540_70\/img-master\/img\/2016\/10\/22\/21\/32\/22\/59530998_p4_master1200.jpg",
						"large" : "https:\/\/i.pximg.net\/c\/600x1200_90\/img-master\/img\/2016\/10\/22\/21\/32\/22\/59530998_p4_master1200.jpg",
						"original" : "https:\/\/i3.pixiv.net\/img-original\/img\/2016\/10\/22\/21\/32\/22\/59530998_p4.jpg"
					}
				}
			],
			"total_view" : 281782,
			"total_bookmarks" : 16623,
			"is_bookmarked" : false,
			"visible" : true,
			"is_muted" : false,
			"total_comments" : 834
		}, {
			"id" : 53951758,
			"title" : "ALL BLUE",
			"type" : "illust",
			"image_urls" : {
				"square_medium" : "https:\/\/i.pximg.net\/c\/360x360_70\/img-master\/img\/2016\/10\/22\/21\/34\/46\/53951758_p0_square1200.jpg",
				"medium" : "https:\/\/i.pximg.net\/c\/540x540_70\/img-master\/img\/2016\/10\/22\/21\/34\/46\/53951758_p0_master1200.jpg",
				"large" : "https:\/\/i.pximg.net\/c\/600x1200_90\/img-master\/img\/2016\/10\/22\/21\/34\/46\/53951758_p0_master1200.jpg"
			},
			"caption" : "\u597d\u50cf\u5f88\u591a\u670b\u53cb\u6bd4\u8f83\u5728\u610f\u90a3\u4e2a\u65b0\u6d6a\u7684\u6c34\u5370\uff0c\u7d22\u6027\u53bb\u6389\u6c34\u5370\u91cd\u65b0\u6574\u5408\u518d\u53d1\u4e00\u4e0b\uff0c\u4e4b\u524d\u7684\u5c31\u5220\u6389\u4e86",
			"restrict" : 0,
			"user" : {
				"id" : 13507477,
				"name" : "B.Bor\u72fc\u5c0f\u53c1er",
				"account" : "b_bor",
				"profile_image_urls" : {
					"medium" : "https:\/\/i3.pixiv.net\/user-profile\/img\/2015\/11\/30\/00\/51\/09\/10179654_dce86c655eef39baaec4282b2f593da2_170.jpg"
				},
				"is_followed" : false
			},
			"tags" : [{
					"name" : "\u30ef\u30f3\u30d4\u30fc\u30b9"
				}, {
					"name" : "ONEPIECE"
				}, {
					"name" : "\u30ca\u30df"
				}, {
					"name" : "\u30da\u30ed\u30fc\u30ca"
				}, {
					"name" : "\u540c\u4eba"
				}, {
					"name" : "\u5c3b\u795e\u69d8"
				}, {
					"name" : "\u6975\u4e0a\u306e\u4e73"
				}, {
					"name" : "\u96c6\u5408\u7d75"
				}, {
					"name" : "R-18"
				}
			],
			"tools" : ["Photoshop"],
			"create_date" : "2015-12-09T03:50:35+09:00",
			"page_count" : 5,
			"width" : 1007,
			"height" : 1006,
			"sanity_level" : 4,
			"meta_single_page" : {},
			"meta_pages" : [{
					"image_urls" : {
						"square_medium" : "https:\/\/i.pximg.net\/c\/360x360_70\/img-master\/img\/2016\/10\/22\/21\/34\/46\/53951758_p0_square1200.jpg",
						"medium" : "https:\/\/i.pximg.net\/c\/540x540_70\/img-master\/img\/2016\/10\/22\/21\/34\/46\/53951758_p0_master1200.jpg",
						"large" : "https:\/\/i.pximg.net\/c\/600x1200_90\/img-master\/img\/2016\/10\/22\/21\/34\/46\/53951758_p0_master1200.jpg",
						"original" : "https:\/\/i3.pixiv.net\/img-original\/img\/2016\/10\/22\/21\/34\/46\/53951758_p0.jpg"
					}
				}, {
					"image_urls" : {
						"square_medium" : "https:\/\/i.pximg.net\/c\/360x360_70\/img-master\/img\/2016\/10\/22\/21\/34\/46\/53951758_p1_square1200.jpg",
						"medium" : "https:\/\/i.pximg.net\/c\/540x540_70\/img-master\/img\/2016\/10\/22\/21\/34\/46\/53951758_p1_master1200.jpg",
						"large" : "https:\/\/i.pximg.net\/c\/600x1200_90\/img-master\/img\/2016\/10\/22\/21\/34\/46\/53951758_p1_master1200.jpg",
						"original" : "https:\/\/i3.pixiv.net\/img-original\/img\/2016\/10\/22\/21\/34\/46\/53951758_p1.jpg"
					}
				}, {
					"image_urls" : {
						"square_medium" : "https:\/\/i.pximg.net\/c\/360x360_70\/img-master\/img\/2016\/10\/22\/21\/34\/46\/53951758_p2_square1200.jpg",
						"medium" : "https:\/\/i.pximg.net\/c\/540x540_70\/img-master\/img\/2016\/10\/22\/21\/34\/46\/53951758_p2_master1200.jpg",
						"large" : "https:\/\/i.pximg.net\/c\/600x1200_90\/img-master\/img\/2016\/10\/22\/21\/34\/46\/53951758_p2_master1200.jpg",
						"original" : "https:\/\/i3.pixiv.net\/img-original\/img\/2016\/10\/22\/21\/34\/46\/53951758_p2.jpg"
					}
				}, {
					"image_urls" : {
						"square_medium" : "https:\/\/i.pximg.net\/c\/360x360_70\/img-master\/img\/2016\/10\/22\/21\/34\/46\/53951758_p3_square1200.jpg",
						"medium" : "https:\/\/i.pximg.net\/c\/540x540_70\/img-master\/img\/2016\/10\/22\/21\/34\/46\/53951758_p3_master1200.jpg",
						"large" : "https:\/\/i.pximg.net\/c\/600x1200_90\/img-master\/img\/2016\/10\/22\/21\/34\/46\/53951758_p3_master1200.jpg",
						"original" : "https:\/\/i3.pixiv.net\/img-original\/img\/2016\/10\/22\/21\/34\/46\/53951758_p3.jpg"
					}
				}, {
					"image_urls" : {
						"square_medium" : "https:\/\/i.pximg.net\/c\/360x360_70\/img-master\/img\/2016\/10\/22\/21\/34\/46\/53951758_p4_square1200.jpg",
						"medium" : "https:\/\/i.pximg.net\/c\/540x540_70\/img-master\/img\/2016\/10\/22\/21\/34\/46\/53951758_p4_master1200.jpg",
						"large" : "https:\/\/i.pximg.net\/c\/600x1200_90\/img-master\/img\/2016\/10\/22\/21\/34\/46\/53951758_p4_master1200.jpg",
						"original" : "https:\/\/i3.pixiv.net\/img-original\/img\/2016\/10\/22\/21\/34\/46\/53951758_p4.jpg"
					}
				}
			],
			"total_view" : 90273,
			"total_bookmarks" : 3064,
			"is_bookmarked" : false,
			"visible" : true,
			"is_muted" : false,
			"total_comments" : 140
		}
	],
	"next_url" : null
}
```