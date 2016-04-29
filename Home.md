M3U8.js は、HSL(HTTP Live Streaming) で使用する M3U/M3U8 フォーマット文字列を分解し復元する機能を提供します。


以下は、IndexPlaylist (断片化されたファイル(ts file)を格納したリスト)を M3U.parse でパースする例です。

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

var indexPlaylistObject = M3U8.parse(m3u8); // -> { version: 3, duration: 2, stream: ... }

indexPlaylistObject.version     // -> 3
indexPlaylistObject.duration    // -> 2
indexPlaylistObject.sequence    // -> 1459

var stream = indexPlaylistObject[0];

stream.index                    // -> 1459
stream.duration                 // -> "0.858"
stream.url                      // -> "media_w1360442349_1459.ts"

```

[M3U/M3U8 の使われ方についても御覧ください。](https://blogs.akamai.com/jp/2013/02/-1---http-live-streaminghls.html)
