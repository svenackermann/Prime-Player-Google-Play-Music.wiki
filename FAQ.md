### Why do I need to keep the Google Music page open when using this?
Google does not provide a public API (programmatic access) to Play Music, so the extension has to work with the page directly.

### Suddenly the extension (or parts of it) does not work anymore. What happened?
Most likely, Google changed the Play Music site and the extension does not find the needed informations anymore. Of course, the problem could also be caused be a new version of the extension that introduces a bug. In both cases, please first try to reload Google Music or restart Chrome. If that doesn't help, please report the problem on [GitHub](https://github.com/svenackermann/Prime-Player-Google-Play-Music/issues) or in the [feedback area](https://chrome.google.com/webstore/detail/prime-player-for-google-p/npngaakpdgeaajbnidkkginekmnaejbi/support). I will try to fix it as soon as possible and provide a new version.

### Where can I set the keyboard shortcuts?
There's a link on the options page to open the shortcut settings. In the opened popup find Prime Player and do your settings.

### Why do keyboard shortcuts only work while Chrome has focus?
Since Chrome 35 global keyboard shortcuts are supported. In the keyboard settings (see above) you can now select for each shortcut if it should work globally or only in Chrome.

### Why are the multimedia keys (play, pause, etc.) of my keyboard not working here?
Since version 31.0.1622 Chrome supports media keys (see [Chromium issue](https://code.google.com/p/chromium/issues/detail?id=131612)). If it does not work for you, try updating Chrome. As far as I know, non-global media keys only work on Windows and for global media keys you need at least Chrome 33.0.1726.0 (see question above), so if you're not on Windows you will need Chrome 33 for the media keys to work., See alse [[Keyboard-shortcuts-explained]].

### I like the new Chrome notifications, but why do they provide that little information about the song?
It's a limitation of Chrome. The new notifications can only display some Text, a single image and up to two buttons. You can use the option "Use miniplayer style for toasts" to have the full functionality of the miniplayer also for toasts, but I can't use the notifications for that.

### I want to use the miniplayer as a panel like it is for the Hangouts extension. How do I do that?
Panels are still not an official feature of Chrome, you need to activate them first. Go to chrome://flags and activate "Panels" (search for "#enable-panels", Chrome must be restarted). Now you get a real panel when you select it as miniplayer type in the extension options.

### I'd like to have the miniplayer always on top. How do I do that?
That is not possible with standard Chrome features. You can either use panels (see above) or install a tool like "Always On Top Maker" on your computer.

### Can I have this extension in my language?
I only speak German and English, but you can help me to translate it to your language. Download [this file](https://raw.githubusercontent.com/svenackermann/Prime-Player-Google-Play-Music/develop/src/_locales/en/messages.json). Then go to [Chrome Extension Localizer](http://www.mixesoft.com/localizer.html) and paste the content of this file in the big text box, choose the language you want to translate into and click "translate". On the next page fill out the empty fields in column "message" (do not change the other columns, except for "description" if you like) and click "generate". Copy the generated text and send it to me (use GitHub, the feedback area or Google+). Of course, if you are familiar with GitHub the easiest way would be to send me a pull request.