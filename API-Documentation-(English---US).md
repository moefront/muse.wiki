As a HTML5 Player, YmPlayer has provided a series of APIs to adapt the needs of different occasions. The content below will introduce them to you. 

Remember, YmPlayer is unavailable for Internet Explorer 8 and lower version, Webkit 534 and lower version... Because there browsers can not support <audio> tag and HTML 5 Audio API. Webkit 534- browser included : Tencent X5 for QQ and Wechat, UC Browser for Mobile, Baidu mobile, Android 4.3- webview...

To control a player element, you should know its name (ID). The name is also the `id` of Audio elements. That means you can use native Audio DOM APIs:

```javascript
var name = "player";
var audioElement = document.getElementById(name);

audioELement.play();        //play the audio
audioElement.pause();        //pause the audio
```

You can visit w3school to learn more about HTML5 Audio API : http://www.w3school.com.cn/html5/html5_audio.asp

------

> Init()

Params : no

Return : void

Usage : Ymplayer.Init();

Description : To construct DOM Nodes of <ymplayer> tags.

> TogglePlay(name)

Params : name@string (ID of Ymplayer)

Return : void

Usage : Ymplayer.TogglePlay(name);

Description : To play or pause the audio.

> Stop(name)

Params : name@string (ID of Ymplayer)

Return : void

Usage : Ymplayer.Stop(name);

Description : To stop the audio.

>ToggleLoop(name)

Params : name@string (ID of Ymplayer)

Return : void

Usage : Ymplayer.ToggleLoop(name);

Description : To set player loop state.

> LrcBox(name)

Params : name@string (ID of Ymplayer)

Return : void

Usage : Ymplayer.LrcBox(name);

Description : To show the lyric box of player.

> list(name)

Params : name@string (ID of Ymplayer)

Return : void

Usage : Ymplayer.list(name);

Description : To show the play list of player

> ParseLrc(name, idx)

Params : name@string (ID of Ymplayer); idx@int

Return : void

Usage : Ymplayer.ParseLrc(name, idx);

Description : seeing the name of a thing one thinks of its function.

> ToggleFixer(name)

Params : name@string (ID of Ymplayer)

Return : void

Usage : Ymplayer.ToggleFixer(name);

Description : Display the lyric fixer.

...

## EOF