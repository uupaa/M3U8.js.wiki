## Namespace

Spec exists into the WebModule namespace.
see: [publish to global](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)


## API

- [M3U.parse](#m3uparse) - convert M3U format string to M3U Object.
- [M3U.build](#m3ubuild) - convert M3U Object to M3U format string.


## M3U.parse

M3U.parse(**str**:M3UFormatString):M3UObject は、M3U8 フォーマットの文字列を Object に変換します。


### M3UObject properties

| properties                |                               |
|---------------------------|-------------------------------|
| MASTER:Boolean = false    | has EXT-X-STREAM-INF          |
| VERSION:UINT8 = 0         | EXT-X-VERSION value           |
| END:Boolean = false       | has EXT-X-ENDLIST             |
| CACHE:Boolean = false     | has EXT-X-ALLOW-CACHE = "YES" |
| DURATION:Number = 0       | EXT-X-TARGETDURATION value    |
| SEQUENCE:UINT8 = 0        | EXT-X-MEDIA-SEQUENCE value    |
| LINK:StreamInfoArray = [] | `[{ URL, BANDWIDTH, CODECS, RESOLUTION }, ...]` <br> or `[{ URL, DURATION, TITLE}, ...]` |


## M3U.build

M3U.build(**obj**:M3UObject):M3UFormatString は、**obj** から m3u8 文字列を生成します。

