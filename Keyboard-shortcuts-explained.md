Because users constantly have problems with keyboard shortcuts, especially when they are using the media keys (like play, fast forward) of their keyboard, here is a detailed guide for troubleshooting.

If everything works for you, then congratulations. Else you may find an answer here.

Note that Chrome cannot read keyboard inputs in a program that is running as administrator unless Chrome is also ran as administrator. This is a common issue with Steam games.

### Responsibilities
First, you should find out who or what is responsible for your non-working shortcut. There's a chain of software your pressed key goes through:

1. your operating system (OS) / keyboard driver
2. Chrome
3. Chrome shortcut settings
4. Prime Player
5. (possibly) Google Music

In almost all cases the problem is caused by 1, 2 or 3. Otherwise it's really a bug in Prime Player that I could fix. Please do not report problems in the first 3 cases to me because I just can't help you.

To find out who is responsible, try the following:

1. Try your shortcut with any other application but Chrome that can have custom shortcuts assigned. E.g. you could test it with Windows Media Player or Excel, or Skype, whatever. The shortcut action doesn't have to make sense, it's just to test if it works. E.g., you could assign your play media key to "New document" in Word. If you cannot use the shortcut with other applications, your OS or driver is most likely the problem. Try to contact your keyboard manufacturer in this case.
2. Assign the shortcut to other extensions than Prime Player. Open [chrome://extensions/configureCommands](chrome://extensions/configureCommands) in Chrome and assign your shortcut e.g. to [Downloads](https://chrome.google.com/webstore/detail/downloads/jfchnphgogjhineanplmfkofljiagjfb). If that does not work, then your version of Chrome (try to update?) does not support your shortcut (note that Chrome's shortcut support differs for several OS and also some shortcuts are generally not allowed in Chrome, like Ctrl+Alt+anykey). Make sure to set the option "in Chrome/global" for the shortcut like you want it ("global" means that the shortcut will even work when Chrome does not have focus, so you could e.g. pause the music while writing a word document).
3. So now your shortcut is working with other applications and also with other extensions but just not with Prime Player? Then you might really have found a bug, so please report an [issue](https://github.com/svenackermann/Prime-Player-Google-Play-Music/issues/new) after you made sure that you have the latest versions of Chrome and Prime Player and that no [similar issue](https://github.com/svenackermann/Prime-Player-Google-Play-Music/issues?q=) exists.
4. Please try if the action (e.g. play/pause) associated with your shortcut works if you use the according button in the miniplayer (if it has one). If this does not work either (e.g. you cannot start/stop music from the miniplayer), then the problem is not the shortcut but the action itself. Probably Google changed the Play Music site, so Prime Player does not know anymore how to handle the action.