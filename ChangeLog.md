
# version 4.0.0

- IndexPlaylistObject.type:String の返す値が "VOD" または "LIVE" になりました(以前は "MOVIE" または "LIVE" でした)
- new M3U8Spooler(eventCallback, videoCanPlay, audioCanPlay) が new M3U8Spooler(options:Object) になりました
    - durationThreshold と overthresholdCallback を追加しました
    - eventCallback が errorCallback になりました 