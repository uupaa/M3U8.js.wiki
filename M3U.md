
## Namespace

M3U8.js is located in global.WebModule.M3U8.
To invoke more easily, [it can also be placed in global.M3U](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> M3U8.js の名前空間は global.WebModule.M3U8 です。
> より手軽に呼び出せるように、[global.M3U8 に配置することも可能です](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)。



## API

- [M3U8.parse](#m3u8parse) - convert M3U8 formated string to M3U8 Object.
- [M3U8.build](#m3u8build) - convert M3U8 Object to M3U8 formated string.
- [M3U8.filter](#m3u8filter) - optimize live stream.


## M3U8.parse

M3U8.parse(**str**:M3U8FormatString):MasterPlaylistObject|IndexPlaylistObject|null は、M3U8 フォーマット文字列をパースし MasterPlaylistObject または IndexPlaylistObject に変換します。変換に失敗すると null を返します。

M3U8 ファイルには役割が異なる2種類のフォーマット(MasterIndex, IndexPlaylist)が存在します。

- `EXT-X-STREAM-INF` を持つファイルが **MasterPlaylist** です
    - MasterPlaylist をパースすると MasterPlaylistObject が得られます
    - MasterPlaylistObject には複数の ストリーム(IndexPlaylist) の URL がリストされています

- `EXT-X-STREAM-INF` を持たないファイルが **IndexPlaylist** です。ストリームとも呼ばれます
    - IndexPlaylist をパースすると IndexPlaylistObject  が得られます
    - IndexPlaylist には複数の ts ファイルの URL がリストされています

### MasterPlaylistObject

M3U8.parse(MasterPlaylist) は MasterPlaylistObject を返します。

| MasterPlaylistObject               | resource                            |
|------------------------------------|-------------------------------------|
| **type**:String                    | "MASTER"                            |
| **version**:UINT8 = 0              | EXT-X-VERSION の値                  |
| **stream**:Array                   | `[MasterPlaylistStreamObject, ...]` |

### MasterPlaylistStreamObject

| MasterPlaylistStreamObject         |                               |
|------------------------------------|-------------------------------|
| **url**:String                     | IndexPlayList の URL (拡張子はm3u8)  |
| **info**:String                    | `BANDWIDTH=710852,CODECS=...` |
| **bandwidth**:String               | 帯域                          |
| **codecs**:String                  | Video Codec                   |
| **resolution**:String              | 解像度                        |
| **video**:Object                   | `{ codec, profile, level }`  |
| **video.codec**:String             | "AVC" または ""               |
| **video.profile**:String           | "Base", "Main", "High" または "" |
| **video.level**:String             | "1.3" 〜 "5.1" または "" |
| **audio**:Object                   | `{ codec, profile }`  |
| **audio.codec**:String             | "AAC", "MP3" または ""       |
| **audio.profile**:String           | "AAC-LC", "HE-AAC", "HE-AAC v2", "MP3" または "" |
| **audio.objectType**:UINT8         | 2(AAC-LC), 5(HE-AAC), 29(HE-AAC v2), 34(MP3) または 0 |

### IndexPlaylistObject

M3U8.parse(IndexPlaylist) は IndexPlaylistObject を返します。

| IndexPlaylistObject                |                               |
|------------------------------------|-------------------------------|
| **type**:String                    | "VOD" または "LIVE"           |
| **version**:UINT8 = 0              | EXT-X-VERSION の値            |
| **cache**:Boolean = false          | EXT-X-ALLOW-CACHE = "YES" が有れば true |
| **duration**:UINT32 = 0            | EXT-X-TARGETDURATION * 1000   |
| **sequence**:UINT32 = 0             | EXT-X-MEDIA-SEQUENCE の値    |
| **stream**:Array                   | `[IndexPlaylistStreamObject, ...]` |

### IndexPlaylistStreamObject

| IndexPlaylistStreamObject          |                              |
|------------------------------------|------------------------------|
| **index**:UINT32                   | ts ファイルの通し番号<br>IndexPlaylistObject.sequence + ts file index |
| **url**:String                     | ts ファイルの URL (拡張子は ts)  |
| **duration**:UINT32                | 長さ(単位:ms)                |
| **title**:String                   | タイトル/曲目                |


### 例: MasterPlaylist のパース

MasterPlaylist を M3U8.parse() でパースする例です。

```js

var masterPlaylistString = '\n\
#EXTM3U\n\
#EXT-X-VERSION:3\n\
#EXT-X-STREAM-INF:BANDWIDTH=710852,CODECS="avc1.66.30,mp4a.40.2",RESOLUTION=432x768\n\
chunklist_w1076224352.m3u8\n\
';

console.dir( M3U8.parse(masterPlaylistString) );

> {
>   type:         "MASTER",
>   version:      3,
>   stream: [{
>     url:        "chunklist_w1076224352.m3u8",
>     info:       'BANDWIDTH=710852,CODECS="avc1.66.30,mp4a.40.2",RESOLUTION=432x768',
>     bandwidth:  "710852",
>     codecs:     "avc1.66.30,mp4a.40.2",
>     resolution: "432x768"
>   }]
> }

```


### 例: IndexPlaylist のパース

以下は Live 形式の IndexPlaylist をパースする例です。

sequence が 1000 なら、`indexPlaylist.stream[0].index` は 1000 になり、`indexPlaylist.stream[1].index` は 1001 になります。

```js
// #EXT-X-ENDLIST を持たない IndexPlaylist (live)
var indexPlaylistString = '\n\
#EXTM3U\n\
#EXT-X-VERSION:3\n\
#EXT-X-ALLOW-CACHE:NO\n\
#EXT-X-TARGETDURATION:2\n\
#EXT-X-MEDIA-SEQUENCE:1000\n\
#EXTINF:0.858,\n\
media_w1360442349_1000.ts\n\
#EXTINF:0.886,\n\
media_w1360442349_1001.ts\n\
#EXTINF:0.835,\n\
media_w1360442349_1002.ts\n\
';

console.dir( M3U8.parse(indexPlaylistString) );

> {
>   type:       "LIVE",
>   version:    3,
>   duration:   2000,           // 2 * 1000 -> 2000
>   sequence:   1000,
>   live:       true,
>   cache:      false,
>   stream: [{
>     index:    1000,
>     duration: 858,            // 0.848 * 1000 -> 848
>     url:      "media_w1360442349_1000.ts",
>     title:    ""
>   }, {
>     index:    1001,
>     duration: 886,            // 0.886 * 1000 -> 886
>     url:      "media_w1360442349_1001.ts",
>     title:    ""
>   }, {
>     index:    1002,
>     duration: 835,            // 0.835 * 1000 -> 835
>     url:      "media_w1360442349_1002.ts",
>     title:    ""
>   }]
> }
```

IndexPlaylist に `#EXT-X-ENDLIST` があれば type は "VOD" になります。無い場合は "LIVE" になります。

## M3U8.build

M3U8.build(**playlist**:MasterPlaylistObject|IndexPlaylistObject):M3U8FormatString は **playlist** を文字列に復元します。

M3U8.parse() と逆の働きをします。

- 復元時は MasterPlaylistStreamObject の string, video, audio の情報を参照しません(無視します)

```js
var file = "#EXTM3U...";

M3U8.build( M3U8.parse(file) ); // -> "#EXTM3U...";

```

## M3U8.filter

M3U8.filter(**playlist**:IndexPlaylistObject, **index**:UINT32 = 0, **threshold**:Number = 2500):IndexPlaylistStreamObject は、
Live形式の playlist の stream を最適化し、遅延時間を最小化します。VOD形式の playlist (`#EXT-X-ENDLIST` を含む playlist)は最適化せずそのまま返します。

- ts.index が **index** 以下なら、その ts ファイルを stream から削除します
    - **index** を指定することで、再生済みの ts ファイルを stream の配列から除外することができます
    - 0 を指定すると除外しません
- **threshold** には安全に再生できる最短の時間(duration)を指定します。単位はmsです
    - **threshold**を指定すると、Live再生の遅延時間を最小化するために以下の要領で stream から余計な ts ファイルを削除します
        - stream の配列を右方向(後方)から参照していき、ts ファイルの duration の合計が **threshold** を超えるか、配列の先頭に到達するまで検査します
        - duration の合計が **threshold** を越えた時点で安全に再生可能と判断し、そこより前(左側)にあるtsファイルを削除します

先に **index** による除外を行い、残った ts に対して **threshold** による除外を行います。
そのため、残った ts の duration の合計が **threshold** を下回る事があります。

```js
var source = '#EXTM3U\n\
#EXT-X-VERSION:3\n\
#EXT-X-TARGETDURATION:2\n\
#EXT-X-MEDIA-SEQUENCE:100\n\
#EXTINF:2.000,\n\
a.ts\n\
#EXTINF:2.000,\n\
b.ts\n\
#EXTINF:2.000,\n\
c.ts\n\
#EXTINF:2.000,\n\
d.ts';

var threshold = 2500;
var currentIndex = 102;
var indexPlaylistObject = M3U8.parse(source);
var stream = M3U8.filter(indexPlaylistObject, threshold, currentIndex)["stream"]; // a.ts, b.ts, c.ts がカットされる

```

```js
indexPlaylistObject.stream -> [
    { index: 100, url: "a.ts", title: "", duration: 2000 }, // index の指定が102なので除外されます
    { index: 101, url: "b.ts", title: "", duration: 2000 }, // index の指定が102なので除外されます
    { index: 102, url: "c.ts", title: "", duration: 2000 }, // index の指定が102なので除外されます
    { index: 103, url: "d.ts", title: "", duration: 2000 },
]

stream -> [
    { index: 103, url: "d.ts", title: "", duration: 2000 }, // threshold の指定は 3.0 なので本来は c.ts も残るはずですが
                                                            // 先に index で c.ts が除外されているため d.ts だけが残ります
]
```
