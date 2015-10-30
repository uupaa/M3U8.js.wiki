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

var obj = M3U.parse(m3u8); // -> JSON Object. { version: 3, duration: 2, ... }
var m3u = M3U.build(obj);  // -> M3U8 String. "EXTM3U\n...."

obj.version           // -> 3
obj.duration          // -> 2
obj.sequence          // -> 1459
obj.file[0].duration  // -> 0.858
obj.file[0].url       // -> media_w1360442349_1459.ts
```