
## Namespace

M3U.js is located in global.WebModule.M3U.
To invoke more easily, [it can also be placed in global.M3U](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> M3U.js の名前空間は global.WebModule.M3U です。
> より手軽に呼び出せるように、[global.M3U に配置することも可能です](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)。



## API

- [M3U.parse](#m3uparse) - convert M3U formated string to M3U Object.
- [M3U.build](#m3ubuild) - convert M3U Object to M3U formated string.


## M3U.parse

M3U.parse(**str**:M3UFormatString):MasterPlayListObject|IndexPlayListObject|null は、M3U/M3U8 フォーマット文字列をパースし MasterPlayListObject または IndexPlayListObject に変換します。変換に失敗すると null を返します。

M3U/M3U8 ファイルには役割が異なる2種類のフォーマットが存在します。

- `EXT-X-STREAM-INF` を持つファイルを MasterPlayList と呼びます
    - MasterPlayList をパースすると MasterPlayListObject が得られます
    - MasterPlayList は IndexPlayList の URL のリストです

- `EXT-X-STREAM-INF` を持たないファイルを IndexPlayList と呼びます
    - IndexPlayList をパースすると IndexPlayListObject  が得られます
    - IndexPlayList は ts ファイルのリストです

### MasterPlayListObject

M3U.parse(MasterPlayList) は MasterPlayListObject を返します。

| MasterPlayListObject               | resource                            |
|------------------------------------|-------------------------------------|
| **version**:UINT8 = 0              | EXT-X-VERSION の値                  |
| **isMaster**:Boolean = true        | MasterPlayList なら true            |
| **stream**:Array                   | `[MasterPlayListStreamObject, ...]` |

### MasterPlayListStreamObject

| MasterPlayListStreamObject         |                               |
|------------------------------------|-------------------------------|
| **url**:String                     | m3u8 ファイルパス             |
| **bandwidth**:String               | 帯域                          |
| **codecs**:String                  | Video Codec                   |
| **resolution**:String              | 解像度                        |

### IndexPlayListObject

M3U.parse(IndexPlayList) は IndexPlayListObject を返します。

| IndexPlayListObject                |                               |
|------------------------------------|-------------------------------|
| **version**:UINT8 = 0              | EXT-X-VERSION の値            |
| **isIndex**:Boolean = true         | IndexPlayList なら true       |
| **end**:Boolean = false            | EXT-X-ENDLIST が有れば true   |
| **cache**:Boolean = false          | EXT-X-ALLOW-CACHE = "YES" が有れば true |
| **duration**:Number = 0.0          | EXT-X-TARGETDURATION の値     |
| **sequence**:UINT8 = 0             | EXT-X-MEDIA-SEQUENCE の値     |
| **stream**:Array                   | `[IndexPlayListStreamObject, ...]` |

### IndexPlayListStreamObject

| IndexPlayListStreamObject          |                              |
|------------------------------------|------------------------------|
| **url**:String                     | m3u8 ファイルパス            |
| **duration**:String                | 長さ                         |
| **title**:String                   | タイトル/曲目                |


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
>   isMaster:     true,
>   version:      3,
>   stream: [{
>     url:        "chunklist_w1076224352.m3u8",
>     bandwidth:  "710852",
>     codecs:     "avc1.66.30,mp4a.40.2",
>     resolution: "432x768"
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
>   index:      true,
>   version:    3,
>   duration:   2,
>   sequence:   1459,
>   end:        false,
>   cache:      false,
>   stream: [{
>     duration: "0.858",
>     url:      "media_w1360442349_1459.ts",
>     title:    ""
>   }, {
>     duration: "0.886",
>     url:      "media_w1360442349_1460.ts",
>     title:    ""
>   }, {
>     duration: "0.835",
>     url:      "media_w1360442349_1461.ts",
>     title:    ""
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
