このエントリでは MasterStreamObject.codecs について説明します。

## Codec の10進/16進表記について

AVC(H.264) のコーデックは、`avc1.99.99` のように 10進数で表記されたり、 `avc1.abcdef` のように 16進数で表記されたりしますが、実はこれらは同じものです。

10進表記されている場合は profile_idc と level_idc のみで `avc1.66.30` のように表現されており、
16進表記されている場合は profile_idc 〜 level_idc の 3byte を使い `avc1.42c01e` のように表現されています。

以下は、 AVC(H.264) Profile と Level のデコード方法を定義している AccessUnit SPS のビットフィールドです。

```js
seq_parameter_set_data() {
    profile_idc           // UINT8 Baseline profile = 66 (0x42)
    constraint_set0_flag  // UINT1 Baseline profile = 1
    constraint_set1_flag  // UINT1 Baseline profile = 1
    constraint_set2_flag  // UINT1 Baseline profile = 0
    constraint_set3_flag  // UINT1 Baseline profile = 0
    constraint_set4_flag  // UINT1 Baseline profile = 0
    constraint_set5_flag  // UINT1 Baseline profile = 0
    reserved_zero_2bits   // UINT2 every `00`
    level_idc             // UINT8 Level 3.0 = 30 (0x1e)
}
```

## canPlayType

HTML の Audio や Video 要素には、 `video.canPlayType(type:String):String` メソッドがあります。 canPlayType 使うと、その環境で再生可能なコーデックかどうかを判断することができます。

戻り値が "maybe" なら(恐らく)再生可能です。 "probably" であれば確実に再生可能です。

```js
// AVC Main profile Lv3.0 + AAC-LC がデコードできるか確認します
var video = document.createElement("video");

video.canPlayType('application/x-mpegURL; codecs="avc1.4D401E, mp4a.40.2"');
// -> "probably" (Safari, Chrome for Android)
// -> "" (Chrome)

video.canPlayType('video/mp4; codecs="avc1.4D401E, mp4a.40.2"');
// -> "probably" (major browser)
```

iPhone が対応している Audio/Video Codec は、iPhone の仕様ページ([例: iPhone 6s](http://www.apple.com/jp/iphone-6s/specs/))に記載されています。

> - オーディオ再生
>     - 対応するオーディオフォーマット：**AAC（8〜320Kbps）**、保護されたAAC（iTunes Storeから購入したコンテンツ）、**HE-AAC**、MP3（8〜320Kbps）、MP3 VBR、Audible（フォーマット2、3、4、Audible Enhanced Audio、AAX、AAX+）、Apple Lossless、AIFF、WAV
>
> - TVとビデオ
>     - Apple TV（第2世代以降）へのAirPlayミラーリング、写真、音声、ビデオ出力
>     - 対応するビデオミラーリングとビデオ出力：Lightning - Digital AVアダプタおよびLightning - VGAアダプタ経由で最大1080p（アダプタは別売り）
>
> - 対応するビデオフォーマット：
>     - **H.264ビデオ**：
>         - 最大4K、毎秒30フレーム、ハイプロファイルレベル4.2（最大160KbpsのAAC-LCオーディオ）、48kHz、.m4v、.mp4、.movファイルフォーマットのステレオオーディオ
>     - MPEG-4ビデオ:
>         - 最大2.5Mbps、640 x 480ピクセル、毎秒30フレーム、シンプルプロファイル（1チャンネルあたり最大160KbpsのAAC-LCオーディオ）、48kHz、.m4v、.mp4、.movファイルフォーマットのステレオオーディオ
>     - Motion JPEG（M-JPEG)：
>         - 最大35Mbps、1,280 x 720ピクセル、毎秒30フレーム、ulawオーディオ、.aviファイルフォーマットのPCMステレオオーディオ
>

## Select Codec

MasterPlayList には複数のストリームが提示される場合があります。

これらをよく見ると、BANDWIDTH(bitrate)の違いの他にも、コーデックが異なっている事に気がつくでしょう。

```
#EXTM3U
#EXT-X-STREAM-INF:PROGRAM-ID=1,BANDWIDTH=232370,CODECS="mp4a.40.2, avc1.4d4015" index1.m3u8
#EXT-X-STREAM-INF:PROGRAM-ID=1,BANDWIDTH=649879,CODECS="mp4a.40.2, avc1.42c01e" index2.m3u8
```

この MasterStreamObject は、以下の情報を提示しています。自分がデコード可能かつ適切なビットレートのストリームを選択する必要があります。

- index1.m3u8 は Bitrate が 232370 で、 Main profile Lv 2.1, AAC-LC
- index2.m3u8 は Bitrate が 649879 で、 Baseline profile Lv3.0、 AAC-LC

## Video/Audio Codec

以下は多用されるコーデック文字列です

- AVC Baseline profile Lv1.3
    - `avc1.66.13`  (10進)
    - `avc1.42c00d` (16進)
- AVC Baseline profile Lv3.0
    - `avc1.66.30`  (10進)
    - `avc1.42c01e` (16進)
- AVC Baseline profile Lv3.1
    - `avc1.42c01f` (16進)
- AVC Main profile Lv3.0
    - `avc1.77.30`  (10進)
    - `avc1.4d401e` (16進)
- AVC Main profile Lv3.1
    - `avc1.4d401f` (16進)
- AVC High profile Lv4.1
    - `avc1.640029` (16進)
- AAC-LC
    - `mp4a.40.2`
- AAC-HC
    - `mp4a.40.5`