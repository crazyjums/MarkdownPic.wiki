{% aplayerlist %}
{
    "narrow": false,                          // Optional, narrow style
    "autoplay": true,                         // Optional, autoplay song(s), not supported by mobile browsers
    "mode": "random",                         // Optional, play mode, can be `random` `single` `circulation`(loop) `order`(no loop), default: `circulation`
    "showlrc": 3,                             // Optional, show lrc, can be 1, 2, 3
    "mutex": true,                            // Optional, pause other players when this player playing
    "theme": "#e6d0b2",	                      // Optional, theme color, default: #b7daff
    "preload": "metadata",                    // Optional, the way to load music, can be 'none' 'metadata' 'auto', default: 'auto'
    "listmaxheight": "513px",                 // Optional, max height of play list
    "music": [
        {
            "title": "CoCo",
            "author": "Jeff Williams",
            "url": "https://cdn.jsdelivr.net/gh/crazyjums/MarkdownPic@master/MP3/%E6%9D%8E%E5%BF%97%E3%80%81%E7%94%B5%E9%9F%B3%E4%B8%8E%E7%AE%A1%E5%BC%A6%E4%B9%90-%E5%92%8C%E4%BD%A0%E5%9C%A8%E4%B8%80%E8%B5%B7.mp3",
            "pic": "caffeine.jpeg",
            "lrc": "caffeine.txt"
        },
        {
            "title": "アイロニ",
            "author": "鹿乃",
            "url": "https://cdn.jsdelivr.net/gh/crazyjums/MarkdownPic@master/MP3/%E6%9D%8E%E5%BF%97%E3%80%81%E7%94%B5%E9%9F%B3%E4%B8%8E%E7%AE%A1%E5%BC%A6%E4%B9%90-%E5%92%8C%E4%BD%A0%E5%9C%A8%E4%B8%80%E8%B5%B7.mp3",
            "pic": "irony.jpg"
        }
    ]
}
{% endaplayerlist %}


