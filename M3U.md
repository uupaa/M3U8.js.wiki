## Namespace

Spec exists into the WebModule namespace.
see: [publish to global](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)

## Namespace

M3U.js is located in global.WebModule.M3U.
To invoke more easily, [it can also be placed in global.M3U](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> M3U.js の名前空間は global.WebModule.M3U です。
> より手軽に呼び出せるように、[global.M3U に配置することも可能です](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)。



## API

- [M3U.parse](#m3uparse) - convert M3U format string to M3U Object.
- [M3U.build](#m3ubuild) - convert M3U Object to M3U format string.


## M3U.parse

M3U.parse(**str**:M3UFormatString):M3UMasterObject|M3UIndexObject|null は、M3U/M3U8 フォーマットの文字列を M3UMasterObject または M3UIndexObject に変換します。

M3U/M3U8 ファイルには役割が異なる2種類のフォーマットが存在します。

- `EXT-X-STREAM-INF` を持つファイルを MasterPlayList と呼びます
    - MasterPlayList には実際に読み込むm3u8ファイルのパス(リダイレクト先)を示す事ができます
    - MasterPlayList をパースすると M3UMasterObject が得られます
- `EXT-X-STREAM-INF` を持たないファイルを IndexPlayList と呼びます
    - IndexPlayList の中では、具体的な *.ts ファイルのパスを示します
    - IndexPlayList をパースすると M3UIndexObject  が得られます

以下は M3U.parse が返すオブジェクトのプロパティです。

### M3UMasterObject properties

`{ VERSION, MASTER, LINK:[{ URL, CODECS, BANDWIDTH, RESOLUTION }, ...] }`

| properties                    |                               |
|-------------------------------|-------------------------------|
| **MASTER**:Boolean = true     | MasterPlayList で true になります |
| **VERSION**:UINT8 = 0         | EXT-X-VERSION の値です                    |
| **LINK**:StreamInfoArray = [] | `[{ URL, CODECS, BANDWIDTH, RESOLUTION }, ...]` の値の配列です |
| **LINK.URL**:String           | m3u8 ファイルパスです |
| **LINK.BANDWIDTH**:String     | 帯域の指定です 省略される場合があります |
| **LINK.CODECS**:String        | Codec の指定です 省略される場合があります |
| **LINK.RESOLUTION**:String    | 解像度の指定です 省略される場合があります |

### M3UIndexObject properties

`{ VERSION, INDEX, END, CACHE, DURATION, SEQUENCE, LINK:[{ URL, DURATION, TITLE }, ...] }`

| M3UIndexObject                |                               |
|-------------------------------|-------------------------------|
| **INDEX**:Boolean = true      | IndexPlayList で true になります |
| **VERSION**:UINT8 = 0         | EXT-X-VERSION の値です                    |
| **END**:Boolean = false       | EXT-X-ENDLIST が有れば true になります    |
| **CACHE**:Boolean = false     | EXT-X-ALLOW-CACHE = "YES" が有れば true になります |
| **DURATION**:Number = 0       | EXT-X-TARGETDURATION の値です    |
| **SEQUENCE**:UINT8 = 0        | EXT-X-MEDIA-SEQUENCE の値です    |
| **LINK**:StreamInfoArray = [] | `[{ URL, DURATION, TITLE }, ...]` の値の配列です |
| **LINK.URL**:String           | m3u8 ファイルパスです            |
| **LINK.DURATION**:String      | 再生時間の指定で                 |
| **LINK.TITLE**:String         | タイトル/曲目です 省略される場合があります |

### 例: MasterPlayList のパース

MasterPlayList を M3U.parse() でパースする例です。

```js
var source = '\n\
#EXTM3U\n\
#EXT-X-VERSION:3\n\
#EXT-X-STREAM-INF:BANDWIDTH=710852,CODECS="avc1.66.30,mp4a.40.2",RESOLUTION=432x768\n\
chunklist_w1076224352.m3u8\n\
';

console.dir( M3U.parse(source) );

> {
>   VERSION:  3,
>   MASTER:   true,
>   LINK: [
>     URL:        "chunklist_w1076224352.m3u8",
>     BANDWIDTH:  "710852",
>     CODECS:     "avc1.66.30,mp4a.40.2",
>     RESOLUTION: "432x768"
>   ]
> }

```


## M3U.build

M3U.build(**obj**:M3UMasterObject|M3UIndexObject):M3UFormatString は、**obj** から MasterPlayList または IndexPlayList を復元します。

