M3U.js は、HSL(HTTP Live Streaming) で使用する M3U/M3U8 形式の文字列を分解し復元する機能を提供します。


以下は、IndexFile (tsファイルを格納し次々更新されるファイル)を M3U.parse でパースするコードです。

```js
var m3u8 = "\n\
#EXTM3U\n\
#EXT-X-VERSION:3\n\
#EXT-X-ALLOW-CACHE:NO\n\
#EXT-X-TARGETDURATION:2\n\
#EXT-X-MEDIA-SEQUENCE:1459\n\
#EXTINF:0.858,\n\
media_w1360442349_1459.ts\n\
#EXTINF:0.886,\n\
media_w1360442349_1460.ts\n\
#EXTINF:0.835,\n\
media_w1360442349_1461.ts\n\
";

var indexPlayListObject = M3U.parse(m3u8); // -> { VERSION: 3, DURATION: 2, ... }
var str = M3U.build(indexPlayListObject);  // -> M3U format string. "EXTM3U\n...."
var stream = indexPlayListObject[0];

indexPlayListObject.VERSION     // -> 3
indexPlayListObject.DURATION    // -> 2
indexPlayListObject.SEQUENCE    // -> 1459
stream.DURATION                 // -> "0.858"
stream.URL                      // -> "media_w1360442349_1459.ts"

```

[M3U/M3U8 の使われ方についても御覧ください。](https://blogs.akamai.com/jp/2013/02/-1---http-live-streaminghls.html)

