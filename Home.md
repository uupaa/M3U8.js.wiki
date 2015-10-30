M3U.js は、M3U や M3U8 ファイルをパースする機能を提供します。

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

var obj = M3U.parse(m3u8); // -> Object. { VERSION: 3, DURATION: 2, ... }
var str = M3U.build(obj);  // -> M3U format string. "EXTM3U\n...."

obj.VERSION           // -> 3
obj.DURATION          // -> 2
obj.SEQUENCE          // -> 1459
obj.LINK[0].DURATION  // -> "0.858"
obj.LINK[0].URL       // -> "media_w1360442349_1459.ts"
```