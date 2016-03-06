
## Namespace

M3U.js is located in global.WebModule.M3U.
To invoke more easily, [it can also be placed in global.M3U](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> M3U.js の名前空間は global.WebModule.M3U です。
> より手軽に呼び出せるように、[global.M3U に配置することも可能です](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)。



## API

- [M3U.parse](#m3uparse) - convert M3U format string to M3U Object.
- [M3U.build](#m3ubuild) - convert M3U Object to M3U format string.


## M3U.parse

M3U.parse(**str**:M3UFormatString):MasterPlayListObject|IndexPlayListObject|null は、M3U/M3U8 フォーマットの文字列パースし MasterPlayListObject または IndexPlayListObject に変換します。変換に失敗すると null を返します。

M3U/M3U8 ファイルには役割が異なる2種類のフォーマットが存在します。

- `EXT-X-STREAM-INF` を持つファイルを MasterPlayList と呼びます
    - MasterPlayList には実際に読み込むm3u8ファイルのパス(リダイレクト先)を示す事ができます
    - MasterPlayList をパースすると MasterPlayListObject が得られます
- `EXT-X-STREAM-INF` を持たないファイルを IndexPlayList と呼びます
    - IndexPlayList の中では、具体的な *.ts ファイルのパスを示します
    - IndexPlayList をパースすると IndexPlayListObject  が得られます

以下は M3U.parse(MasterPlayList) が返す MasterPlayListObject の詳細です。

| MasterPlayListObject            |                               |
|------------------------------------|-------------------------------|
| **VERSION**: UINT8 = 0              | EXT-X-VERSION の値です                    |
| **MASTER**: Boolean = true          | MasterPlayList で true になります |
| **STREAM**: MasterPlayListStreamObjectArray | `[{ URL, CODECS, BANDWIDTH, RESOLUTION }, ...]` の配列です |

| MasterPlayListStreamObject         |                                  |
|------------------------------------|----------------------------------|
| **URL**: String                     | m3u8 ファイルパスです            |
| **BANDWIDTH**: String               | 帯域の指定です 省略される場合があります |
| **CODECS**: String                  | Codec の指定です 省略される場合があります |
| **RESOLUTION**: String              | 解像度の指定です 省略される場合があります |

以下は M3U.parse(IndexPlayList) が返す IndexPlayListObject の詳細です。

| IndexPlayListObject               |                               |
|------------------------------------|-------------------------------|
| **VERSION**: UINT8 = 0              | EXT-X-VERSION の値です                    |
| **INDEX**: Boolean = true           | IndexPlayList で true になります |
| **END**: Boolean = false            | EXT-X-ENDLIST が有れば true になります    |
| **CACHE**: Boolean = false          | EXT-X-ALLOW-CACHE = "YES" が有れば true になります |
| **DURATION**: Number = 0.0          | EXT-X-TARGETDURATION の値です    |
| **SEQUENCE**: UINT8 = 0             | EXT-X-MEDIA-SEQUENCE の値です    |
| **STREAM**: IndexPlayListStreamObjectArray  | `[{ URL, DURATION, TITLE }, ...]` の配列です |

| IndexPlayListStreamObject          |                                  |
|------------------------------------|----------------------------------|
| **URL**: String                     | m3u8 ファイルパスです            |
| **DURATION**: String                | 長さです                        |
| **TITLE**: String                   | タイトル/曲目です 省略される場合があります |


### 例: MasterPlayList のパース

MasterPlayList を M3U.parse() でパースする例です。

```js

var masterPlayListString = '\n\
#EXTM3U\n\
#EXT-X-VERSION:3\n\
#EXT-X-STREAM-INF:BANDWIDTH=710852,CODECS="avc1.66.30,mp4a.40.2",RESOLUTION=432x768\n\
chunklist_w1076224352.m3u8\n\
';

console.dir( M3U.parse(masterPlayListString) );

> {
>   MASTER:   true,
>   VERSION:  3,
>   STREAM: [{
>     URL:        "chunklist_w1076224352.m3u8",
>     BANDWIDTH:  "710852",
>     CODECS:     "avc1.66.30,mp4a.40.2",
>     RESOLUTION: "432x768"
>   }]
> }

```


### 例: IndexPlayList のパース

以下は、実際に読み込む ts ファイルを格納した IndexPlayList をパースする例です。

```js

var indexPlayListString = '\n\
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
';

console.dir( M3U.parse(indexPlayListString) );

> {
>   INDEX:      true,
>   VERSION:    3,
>   DURATION:   2,
>   SEQUENCE:   1459,
>   END:        false,
>   CACHE:      false,
>   STREAM: [{
>     DURATION: "0.858",
>     URL:      "media_w1360442349_1459.ts",
>     TITLE:    ""
>   }, {
>     DURATION: "0.886",
>     URL:      "media_w1360442349_1460.ts",
>     TITLE:    ""
>   }, {
>     DURATION: "0.835",
>     URL:      "media_w1360442349_1461.ts",
>     TITLE:    ""
>   }]
> }

```


## M3U.build

M3U.build(**playList**:MasterPlayListObject|IndexPlayListObject):M3UFormatString は **playList** を文字列に復元します。

M3U.parse() と逆の働きをします。

```js
var file = "#EXTM3U...";

M3U.build(M3U.parse(file)); // -> "#EXTM3U...";

```

