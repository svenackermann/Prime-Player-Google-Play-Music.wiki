### Warum muss immer die Google Music Seite geöffnet sein, um diese Erweiterung zu nutzen?
Google bietet kein Public API (also direkten programmatischen Zugriff) auf Play Music, deswegen muss die Erweiterung direkt auf der Webseite arbeiten.

### Die Erweiterung (oder Teile davon) funktioniert plötzlich nicht mehr. Was ist passiert?
Vermutlich hat Google die Play Music Seite geändert und die Erweiterung findet die benötigten Informationen auf der Seite nicht mehr. Natürlich kann das Problem auch durch eine neue Version der Erweiterung, die einen Fehler enthält, verursacht sein. In beiden Fällen versuche bitte zuerst Google Music neu zu laden oder starte Chrome neu. Sollte das nicht helfen, berichte bitte über den Fehler auf [GitHub](https://github.com/svenackermann/Prime-Player-Google-Play-Music/issues) oder im [Feedback-Bereich](https://chrome.google.com/webstore/detail/prime-player-for-google-p/npngaakpdgeaajbnidkkginekmnaejbi/support). Ich werde versuchen, das Problem so schnell wie möglich zu beheben und eine neue Version zur Verfügung stellen.

### Wo kann ich die Tastaturkürzel einstellen?
In den Optionen findest du einen Link zu den Tastatur-Einstellungen. In dem geöffneten Popup suche nach Prime Player und nimm deine Einstellungen vor.

### Warum funktionieren die Tastaturkürzel nur wenn das Chrome-Fenster ausgewählt ist?
Seit Chrome 35 werden globale Tastaturkürzel untertstützt. In den Tastaturkürzel-Einstellungen (s. oben) hat man nun bei jedem Kürzel die Möglichkeit, zwischen "global" und "Chrome" umzuschalten.

### Warum funktionieren die Medien-Tasten (Play, Pause, usw.) meiner Tastatur nicht?
Seit Version 31.0.1622 unterstützt Chrome die Medien-Tasten (s. [Chromium issue](https://code.google.com/p/chromium/issues/detail?id=131612)). Sollte das bei dir nicht funktionieren, versuche Chrome zu aktualisieren. Soweit ich weiß funktionieren nicht-globale Medien-Tasten nur unter Windows und für globale Medien-Tasten braucht man mind. Chrome 33.0.1726.0 (s. Frage oben), wenn du also kein Windows nutzt, brauchst du Chrome 33 für die Medien-Tasten.

### Ich finde die neuen Chrome Benachrichtigungen super, aber warum bieten diese so wenig Möglichkeiten?
Das ist eine Limitierung von Chrome. Die Benachrichtigungen können nur etwas Text, ein Bild und bis zu zwei Schaltflächen anzeigen. Du kannst die Option "Benutze Stil des Miniplayers für Toasts" wählen, um die volle Funktionalität des Miniplayers auch für Toasts zu bekommen, das geht aber nicht mit den Benachrichtigungen.

### Ich möchte den Miniplayer gerne als Panel benutzen, so wie in der Hangouts Erweiterung. Wie geht das?
Panels sind immer noch keine offizielle Funktion in Chrome, du musst sie erst aktivieren. Öffne chrome://flags und aktiviere die Option "Steuerfelder aktivieren" (suche nach "#enable-panels", Chrome muss neu gestartet werden). Jetzt bekommst du ein echtes Panel, wenn du es als Miniplayer-Typ in den Optionen der Erweiterung auswählst.

### Ich möchte den Miniplayer gerne immer im Vordergrund haben. Wie geht das?
Das geht mit den normalen Chrome-Bordmitteln leider gar nicht. Du kannst entweder Panels benutzen (s. oben) oder eine Anwendung wie "Always On Top Maker" installieren.