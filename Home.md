M3U8.js は HLS(HTTP Live Streaming) で使用される M3U8 フォーマットの文字列を分解し復元する機能を提供します。


以下は Media playlist (断片化されたメディアファイルを格納したリスト)を M3U8.parse で分解する例です。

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

var mediaPlaylistObject = M3U8.parse(m3u8);

mediaPlaylistObject.version                 // -> 3
mediaPlaylistObject.targetDuration          // -> 2000 (2.0 * 1000)(msec)
mediaPlaylistObject.mediaSequence           // -> 1459
mediaPlaylistObject.mediaSegments.length    // -> 3

var mediaSegment0 = mediaPlaylistObject.mediaSegments[0];
var mediaSegment1 = mediaPlaylistObject.mediaSegments[1];

mediaSegment0.tsID                          // -> 1459
mediaSegment0.tsURL                         // -> "media_w1360442349_1459.ts"
mediaSegment0.tsDuration                    // -> 858  (0.858 * 1000)(msec)
mediaSegment0.tsTitle                       // -> ""
mediaSegment0.tsRange.beginTime             // -> 0    (0.000 * 1000)(msec)
mediaSegment0.tsRange.endTime               // -> 858  (0.858 * 1000)(msec)

mediaSegment1.tsID                          // -> 1460
mediaSegment1.tsURL                         // -> "media_w1360442349_1460.ts"
mediaSegment1.tsDuration                    // -> 886  (msec)
mediaSegment1.tsTitle                       // -> ""
mediaSegment1.tsRange.beginTime             // -> 858  (0.858 * 1000)(msec)
mediaSegment1.tsRange.endTime               // -> 1744 ((0.858 + 0.886) * 1000)(msec)
```

## Link

- [動画配信技術 その1 - HTTP Live Streaming(HLS)](https://blogs.akamai.com/jp/2013/02/-1---http-live-streaminghls.html)

