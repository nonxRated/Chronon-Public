<img src="logo.png" alt="Logo von Chronon" width="160">

# Chronon - Gaming Capture & Replay

**Chronon - Capture the moment.**

Chronon nimmt deine Spiele auf und speichert auf Tastendruck, was gerade passiert ist. Du spielst einfach weiter, der Clip liegt danach fertig in deiner Bibliothek. Dort kannst du ihn ansehen, schneiden und direkt an Discord schicken.

### [⬇ Chronon 1.1.1 herunterladen](https://github.com/nonxRated/Chronon-Public/releases/latest/download/Chronon-Capture.zip)

Für Windows 11 (64 Bit), 86 MB, keine Installation nötig.

![Hauptfenster von Chronon mit geöffneten Einstellungen](https://raw.githubusercontent.com/nonxRated/Chronon-Public/d142912107772f64a673da47f1a87630005068ef/hauptfenster.png)

## Neu in Version 1.1.1

### Neu

- **Studio, mehrere Clips zu einem Video:** Wähle in der Bibliothek ein paar Clips aus und klicke auf „Ins Studio“. Dort ordnest, kürzt und teilst du sie auf einer Zeitleiste, siehst das Ergebnis sofort und exportierst alles als ein Video. Jeder Clip hat einen Lautstärkeregler, per Rechtsklick regelst du Discord, Mikrofon und Systemton einzeln. Projekte speichern sich von selbst, und deine Clips bleiben unverändert.
- **Clips im Hochformat (9:16):** Beim Schneiden gibt es jetzt „9:16“ für TikTok, Shorts und Reels. Den Bildausschnitt verschiebst du direkt im Video. Der Clip wird in 1080 × 1920 gespeichert, das Original bleibt erhalten.
- **Link zu GitHub:** Unten im Hauptfenster kommst du mit „GitHub“ direkt auf die Seite von Chronon, zum Beispiel für die Anleitung und neue Versionen.

### Behoben

- **Weniger verlorene Bilder auf langsameren PCs:** Lief schon ein Spiel, konnte Chronon beim Start zu früh aufgeben, das Bild ganz auf der Grafikkarte zu lassen. Aufnahmen konnten dann stark ruckeln. Jetzt bekommt die Grafikkarte dafür mehr Zeit.
- **Replay fängt sich nach einem schweren Start:** Ist der PC beim Start von Replay zu beschäftigt, zum Beispiel weil das Spiel noch lädt, probiert Chronon es in den ersten anderthalb Minuten bis zu dreimal erneut, das Bild ganz auf der Grafikkarte zu lassen. Klappt es, beginnt der Replay-Puffer einmal neu.
- **Aufnahme auch ohne Bewegung:** Bewegte sich in einem Fenster gar nichts, brach die Aufnahme oft mit einer Fehlermeldung ab. Jetzt wird sie normal gespeichert.
- **Kein fehlendes Ende mehr:** Stand das Bild in einem Fenster beim Stoppen still, fehlte manchmal die letzte halbe Sekunde davor. Jetzt ist alles im Video, und das Speichern beginnt schneller.
- **Richtiges Bild nach dem Vergrößern:** Machst du ein Fenster während der Aufnahme größer, bleibt das Bild nicht mehr verkleinert und abgeschnitten stehen.
- **Letzte Änderung fehlt nicht mehr im Clip:** Stand ein Fenster still und änderte sich nur kurz, zum Beispiel durch ein aufklappendes Menü, konnte das im Replay-Clip fehlen. Jetzt ist es dabei.
- **Browser und ähnliche Programme:** Stand ein Fenster von Edge still, scheiterte die Aufnahme oft, oder das Stoppen dauerte mehrere Sekunden. Jetzt klappt beides, auch im Replay. Das sollte auch für andere Programme mit derselben Technik gelten, zum Beispiel Chrome und Discord.
- **Neuer Versuch nach Grafikfehlern:** Bricht die Aufnahme wegen der Grafikkarte ab, zum Beispiel nach einem Neustart des Treibers, prüft Chronon beim nächsten Start neu, welcher Weg funktioniert. Bisher konnte derselbe Fehler immer wieder kommen, bis man Chronon neu startete.
- **Einstellungen gehen nicht mehr verloren:** Stürzte der PC genau beim Speichern ab, konnten Hotkeys, Speicherort und Discord-Channels auf einmal weg sein. Chronon speichert sie jetzt sicher. Ist doch einmal ein Wert beschädigt, wird nur dieser zurückgesetzt.
- **Energiesparmodus:** Geht der PC schlafen, wird eine laufende Aufnahme vorher beendet und gespeichert. Replay startet nach dem Aufwachen immer neu, bisher nur mit „Automatisch starten“.
- **Keine Reste nach einem Absturz:** Halbfertige Videos, die nach einem Absturz liegen blieben, räumt Chronon beim nächsten Start weg.

[Alle Versionen ansehen](https://github.com/nonxRated/Chronon-Public/releases)

## Inhalt

- [Was Chronon kann](#was-chronon-kann)
- [Läuft es auf meinem PC?](#läuft-es-auf-meinem-pc)
- [Installieren](#installieren)
- [Den ersten Clip speichern](#den-ersten-clip-speichern)
- [Clips ansehen, schneiden und teilen](#clips-ansehen-schneiden-und-teilen)
- [Einstellungen](#einstellungen)
- [Updates](#updates)
- [Datenschutz](#datenschutz)
- [Hilfe bei Problemen](#hilfe-bei-problemen)
- [Chronon entfernen](#chronon-entfernen)
- [Verwendete Software](#verwendete-software)

## Was Chronon kann

**Aufnehmen**
- **Replay:** Chronon merkt sich ständig die letzten 30 Sekunden bis 5 Minuten. Ein Tastendruck macht daraus einen Clip.
- **Normale Aufnahme:** Starten, spielen, stoppen. Die Länge ist nur durch deinen Speicherplatz begrenzt. Wird er knapp, warnt Chronon rechtzeitig.
- **Marker:** Halte in einer normalen Aufnahme gute Momente per Hotkey fest und springe später im Player direkt hin.
- **Screenshots:** Ein Tastendruck speichert ein Bild vom Spiel, auch während Replay oder einer Aufnahme. Es liegt danach bei deinen Clips in der Bibliothek.
- **Desktop, Spiel oder Fenster:** Du bestimmst, was im Video landet. Bei **Spiel** erkennt Chronon dein Spiel von selbst, egal ob von Steam, Epic, Riot oder Battle.net, zeigt dir „Spiel erkannt“ und nimmt nie deinen Bildschirm auf. **Desktop** nimmt einen ganzen Monitor auf, **Fenster** ein einzelnes Programm.
- **Ton nach Wahl:** Discord, Mikrofon und Systemton lassen sich einzeln einschalten und von 0 bis 200 % regeln, auch während der Aufnahme. Du wählst dein Mikrofon aus und kannst Spotify weglassen, damit keine Musik im Clip landet.
- **Kurze Meldungen im Spiel:** Ein Popup zeigt, dass der Clip gespeichert ist. In der Aufnahme ist es nicht zu sehen.

**Verwalten und teilen**
- **Bibliothek:** Alle Clips und Screenshots nach Tagen sortiert, mit Vorschaubild, Suche und Filter nach Spiel. Deine besten markierst du mit einem Stern.
- **Schneiden:** Anfang und Ende ziehen, Discord, Mikrofon und Systemton einzeln lauter oder leiser stellen, speichern. Das Original bleibt erhalten.
- **Hochformat (9:16):** Clips für TikTok, Shorts und Reels speichern, den Bildausschnitt wählst du selbst.
- **Studio:** Mehrere Clips auf einer Zeitleiste ordnen, kürzen, teilen und als ein Video exportieren.
- **An Discord senden:** Clips mit einem Klick in einen Channel posten. Zu große Clips verkleinert Chronon vorher selbst.

## Läuft es auf meinem PC?

Du brauchst **Windows 11 (64 Bit)**. Was geht, hängt von der Grafikkarte ab:

| Grafikkarte | Aufnahme und Replay | Passender Encoder |
|---|---|---|
| NVIDIA ab RTX 40, AMD Radeon ab RX 7000, Intel Arc | ✅ | AV1 |
| NVIDIA GTX 16, RTX 20 und RTX 30, ältere Karten von AMD und Intel | ✅ | H.264 |
| NVIDIA GTX 10 und älter, oder ohne passende Grafikkarte | ⚠️ der Prozessor nimmt auf | H.264 |

Beim ersten Start testet das Quick Setup deinen PC und stellt alles passend ein. Wiederholen kannst du das in den Einstellungen mit **Automatisch einstellen**, zum Beispiel nach dem Einbau einer neuen Grafikkarte. Intel ist neu dabei und bisher nur auf einem Laptop mit Intel Arc getestet. Bei Problemen hilft oft ein aktueller Grafiktreiber.

**NVIDIA:** Die Aufnahme über die Grafikkarte braucht **Treiber 610 oder neuer**. Für die GTX 10 und ältere Karten (zum Beispiel GTX 1060 oder GTX 970) bietet NVIDIA ihn nicht an. Chronon läuft dort trotzdem, aber der Prozessor nimmt auf. Das kann in Spielen Leistung kosten.

Womit gerade aufgenommen wird, steht während der Aufnahme unter der Zeit: **GPU** ist die Grafikkarte, **CPU** der Prozessor.

## Installieren

1. [Chronon-Capture.zip herunterladen](https://github.com/nonxRated/Chronon-Public/releases/latest/download/Chronon-Capture.zip).
2. Das ZIP **komplett entpacken**, zum Beispiel nach `Dokumente`. Nicht direkt aus dem ZIP starten.
3. Im Ordner `Chronon` die Datei `Chronon.exe` doppelklicken. Der Ordner `Programm` muss daneben liegen bleiben.
4. Warnt Windows vor einer unbekannten App, klicke auf „Weitere Informationen“ und dann auf „Trotzdem ausführen“. Die Warnung kommt, weil Chronon kein kostenpflichtiges Zertifikat hat.

FFmpeg und .NET sind schon dabei. Für den Desktop legst du am besten eine Verknüpfung auf `Chronon.exe` an.

## Den ersten Clip speichern

1. Beim ersten Start öffnet sich das **Quick Setup**. Klicke dort auf **Hotkey für „Clip speichern“** und drücke die gewünschte Taste, zum Beispiel `F9` oder `Alt + C`. Wähle auch den **Speicherort**.
2. In den **Einstellungen** kannst du alles später ändern, auch die **Länge eines Clips**.
3. Wähle unter **Bild**, was aufgenommen wird: **Spiel** ist am Anfang an und passt meistens. Mit **Desktop** nimmst du einen ganzen Monitor auf, mit **Fenster** ein bestimmtes Programm. Es gilt immer nur eins davon.
4. Schalte im Hauptfenster ein, was zu hören sein soll. Der Systemton mit dem Spielton ist am Anfang **aus**. Neben „Mikrofon“ wählst du dein Mikrofon und auf Wunsch **Push-to-Talk**. Dann bist du nur zu hören, solange du deine Sprechtaste hältst. Mit **Spotify an/aus** neben „Systemton“ bestimmst du, ob deine Musik in den Clips landet.
5. Klicke auf **Replay starten** und spiele. Das Spiel muss noch nicht laufen, Replay wartet darauf. Auch dafür kannst du einen Hotkey festlegen. Minimierst du das Spiel, beginnt der Puffer danach von vorne.
6. Drücke nach einer guten Szene deine Taste. Das war's, der Puffer läuft weiter.

Lieber alles am Stück? Klicke auf **Aufnahme starten** oder lege dafür einen eigenen Hotkey fest. Mit dem Hotkey für **Marker setzen** oder dem Knopf im Hauptfenster merkst du dir dabei gute Stellen. Replay und normale Aufnahme gehen nicht gleichzeitig.

Nur ein Bild? Lege in den Einstellungen unter **Hotkeys** eine Taste für **Screenshot** fest. Sie geht immer, auch wenn gerade nichts aufgenommen wird.

> **Tipp:** Mit **Automatisch starten** in den Einstellungen läuft Chronon ab der nächsten Anmeldung im Hintergrund, und Replay ist sofort an. Du findest es dann als Symbol neben der Uhr. Beenden kannst du es dort per Rechtsklick. Replay startet dabei nur, wenn deine Grafikkarte den eingestellten Encoder kann oder du **Kodieren auf** selbst auf CPU gestellt hast.

## Clips ansehen, schneiden und teilen

Klicke im Hauptfenster auf **Bibliothek**. Ein Klick auf einen Clip spielt ihn ab, ein Rechtsklick oder `⋯` zeigt alles, was du damit machen kannst. Mit dem Kreis oben links am Clip wählst du mehrere aus, um sie zusammen zu kopieren oder zu löschen. Der Stern oben rechts markiert einen Clip als Favorit. Oben in der Bibliothek zeigst du Favoriten zuerst oder nur sie an, und beim Löschen fragt Chronon bei ihnen zweimal nach.

- **Screenshots:** Sie sind mit „Bild“ gekennzeichnet. Oben in der Bibliothek kannst du nur sie anzeigen, mit `←` und `→` blätterst du weiter.
- **Marker:** Gelbe Striche auf der Zeitleiste zeigen die Stellen, die du bei der Aufnahme markiert hast. Ein Klick springt 5 Sekunden davor. Schneidest du das Video, kommen die Marker aus dem Ausschnitt mit.
- **Umbenennen:** Im Player auf den Titel klicken.
- **Schneiden:** Im Player auf „Schneiden“ klicken, Anfang und Ende ziehen und speichern. Für Discord, Mikrofon und Systemton gibt es je einen Regler, von stumm bis dreimal so laut. Dafür müssen bei der Aufnahme mindestens zwei davon an gewesen sein, sonst gibt es einen Regler für alles. „Schnell“ geht sofort und ohne Qualitätsverlust beim Bild, der Clip kann aber etwas früher beginnen.
- **Hochformat für TikTok, Shorts und Reels:** Beim Schneiden „9:16“ ankreuzen und den Rahmen im Bild an die richtige Stelle ziehen. Der Clip wird in 1080 × 1920 gespeichert. „Schnell“ geht dabei nicht.
- **Kopieren:** Legt den Clip in die Zwischenablage. In Discord mit `Strg + V` einfügen, dann gilt das Upload-Limit deines eigenen Kontos.
- **Für Discord verkleinern:** Speichert eine Kopie mit 20, 50 oder 100 MB.
- **Löschen:** Verschiebt den Clip in den Papierkorb.

### Mehrere Clips im Studio zusammenschneiden

1. In der Bibliothek Clips auswählen und auf **Ins Studio** klicken. Der Knopf **Studio** oben öffnet dein letztes Projekt.
2. Clips auf der Zeitleiste an die richtige Stelle ziehen, an den Kanten kürzen und mit **Teilen** an der Abspielposition trennen. `Strg + Z` macht alles rückgängig.
3. Unter jedem Clip stellst du seine Lautstärke ein. Per Rechtsklick oder `⋯` regelst du Discord, Mikrofon und Systemton einzeln, wenn sie einzeln aufgenommen wurden.
4. **Exportieren** speichert alles als ein Video in deiner Bibliothek. Es ist so groß wie der erste Clip, andere bekommen wenn nötig schwarze Ränder.

Projekte speichern sich von selbst. Sie enthalten keine Kopien deiner Clips: Löschst du einen Clip, fehlt er auch im Projekt. Umbenennen in Chronon ist kein Problem.

| Taste | Wirkung |
|---|---|
| `Leertaste` | Abspielen und anhalten |
| `←` und `→` | 1 Sekunde springen, mit `Umschalt` ein Bild |
| `S` | Teilen |
| `Entf` | Ausgewählten Clip entfernen |
| `Alt + ←` und `Alt + →` | Ausgewählten Clip verschieben |
| `Strg + Mausrad` | Zeitleiste vergrößern |

### Direkt in einen Discord-Channel senden

Dafür braucht der Channel einmalig einen Webhook. Du brauchst auf dem Server das Recht „Webhooks verwalten“.

1. In Discord: Zahnrad am Channel → **Integrationen** → **Webhooks** → **Neuer Webhook** → **Webhook-URL kopieren**.
2. In Chronon: Clip öffnen → **Senden** → **Channel hinzufügen** und die URL einfügen.

Gib die Webhook-URL nicht weiter. Wer sie kennt, kann in den Channel schreiben. Discord nimmt auf diesem Weg höchstens 20 MB an, auch mit Nitro. Größere Clips verkleinert Chronon dafür selbst.

### Tasten im Player

| Taste | Wirkung |
|---|---|
| `Leertaste` | Wiedergabe und Pause |
| `←` / `→` | 5 Sekunden zurück oder vor, beim Schneiden 1 Sekunde. Ist der 9:16-Rahmen ausgewählt, verschieben sie ihn. Bei Screenshots: voriges oder nächstes Bild |
| `N` / `V` | Zum nächsten oder vorigen Marker |
| `F` | Vollbild |
| `M` | Ton aus |
| `I` / `O` | Beim Schneiden: Anfang oder Ende auf das aktuelle Bild setzen |
| `Esc` | Schneiden abbrechen oder zurück zur Bibliothek |

## Einstellungen

| Einstellung | Bedeutung | Am Anfang |
|---|---|---|
| Auflösung | Größe des Videos | Original |
| Framerate | Bilder pro Sekunde: 30, 60 oder 120. Mit 120 wirken schnelle Bewegungen flüssiger, brauchen aber mehr Bitrate und Leistung | 60 FPS |
| Bitrate | Mehr sieht besser aus, macht die Datei aber größer | 30 Mbit/s |
| Encoder | AV1, H.264 oder H.265, siehe [Grafikkarte](#läuft-es-auf-meinem-pc) | AV1 |
| Kodieren auf | GPU ist die Grafikkarte, CPU der Prozessor. Kann die Grafikkarte den Encoder nicht, übernimmt der Prozessor | GPU |
| Länge eines Clips | So weit reicht Replay zurück | 1 Minute |
| Hotkeys | Eigene Seite mit je einer Taste für „Clip speichern“, „Replay starten/stoppen“, „Aufnahme starten/stoppen“, „Marker setzen“ und „Screenshot“. Buchstaben und Zahlen nur mit Strg oder Alt | nicht belegt |
| Anzeige im Spiel | Kleines Schild „Chronon“ am linken Bildrand, solange aufgenommen wird: türkis bei Replay, rot bei einer Aufnahme. Im Video ist es nicht zu sehen | an |
| Automatisch starten | Mit Windows im Hintergrund starten | aus |
| Speicherort | Ordner für deine Videos und Screenshots | dein Videoordner |

Bei 30 Mbit/s braucht eine Minute Video ungefähr 225 MB. Eine normale Aufnahme braucht beim Speichern kurz doppelt so viel Platz.

## Updates

Chronon sucht beim Start und alle sechs Stunden nach einer neuen Version. Gibt es eine, zeigt ein Fenster die Neuerungen, und du entscheidest: **Jetzt aktualisieren** oder **Später**. Während einer Aufnahme wirst du nicht gefragt. Einstellungen und Videos bleiben erhalten.

Von Hand suchen kannst du ganz unten in den Einstellungen. Jedes Update ist signiert und wird vor dem Einbauen geprüft. Startet eine neue Version nicht, kommt automatisch die alte zurück.

## Datenschutz

- Du brauchst kein Konto, und Chronon sammelt keine Nutzungsdaten.
- Deine Clips bleiben auf deinem PC, bis du sie selbst teilst.
- Chronon verbindet sich mit GitHub, um nach Updates zu suchen, und mit Discord, wenn du einen Channel hinzufügst oder einen Clip sendest.
- Für die Pegelanzeige hört Chronon die eingeschalteten Tonquellen mit, solange das Hauptfenster offen ist, auch das Mikrofon. Gespeichert wird davon nichts.
- Webhook-Links speichert Chronon verschlüsselt auf deinem PC.
- Der Fehlerbericht wird nie von selbst verschickt. Du siehst ihn vorher und kannst alles ändern.

Nimmst du Discord mit auf, sind auch deine Freunde im Clip zu hören. Frag sie, bevor du ihn veröffentlichst.

## Hilfe bei Problemen

<details>
<summary><b>Chronon startet nicht</b></summary>

Meist fehlt die Visual-C++-Laufzeit von Microsoft. [Hier herunterladen](https://aka.ms/vs/17/release/vc_redist.x64.exe), installieren und noch einmal versuchen. Prüfe auch, ob das ZIP komplett entpackt ist und der Ordner `Programm` neben `Chronon.exe` liegt.
</details>

<details>
<summary><b>Push-to-Talk reagiert im Spiel nicht</b></summary>

Läuft das Spiel als Administrator, kann Windows die Taste vor Chronon verbergen. Starte dann auch Chronon als Administrator. Ob die Taste ankommt, siehst du während der Aufnahme: Der kleine Knopf neben „Mikrofon“ leuchtet türkis, solange du sie hältst.
</details>

<details>
<summary><b>Das Video ruckelt oder das Spiel wird langsam</b></summary>

Klicke in den Einstellungen auf **Automatisch einstellen**. Steht bei der Aufnahme danach trotzdem **CPU** unter der Zeit, aktualisiere den Grafiktreiber. NVIDIA-Karten brauchen Treiber 610 oder neuer, den es für die GTX 10 und ältere nicht gibt. Sonst hilft es, Bitrate, Framerate oder Auflösung zu senken.
</details>

<details>
<summary><b>Neben Discord steht „läuft nicht“</b></summary>

Discord ist eingeschaltet, aber nicht geöffnet. Aufnehmen kannst du trotzdem. Startest du Discord später, nimmt Chronon es automatisch dazu.
</details>

<details>
<summary><b>Im Clip fehlt der Spielton</b></summary>

Schalte im Hauptfenster den **Systemton** ein.
</details>

<details>
<summary><b>Im Clip ist trotzdem Musik zu hören</b></summary>

**Spotify aus** gilt nur für die Spotify-App. Läuft Spotify im Browser, gehört die Musik zum Browser und ist mit im Systemton.
</details>

<details>
<summary><b>Es wird das falsche Bild aufgenommen</b></summary>

Schalte **Fenster** ein und wähle das Spiel selbst aus. Klappt auch das nicht, nimm mit **Desktop** den ganzen Monitor auf. Minimierte Fenster lassen sich nicht aufnehmen.
</details>

<details>
<summary><b>Ich sehe im Spiel kein Popup und keine Anzeige</b></summary>

Im exklusiven Vollbild kann das Spiel beides verdecken. Aufgenommen wird trotzdem. Stelle das Spiel auf „Randloses Fenster“, dann ist es zu sehen.
</details>

<details>
<summary><b>Die Bibliothek öffnet sich nicht</b></summary>

Dann fehlt die [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). Sie ist bei Windows 11 normalerweise schon dabei und kostenlos.
</details>

<details>
<summary><b>Das Update klappt nicht</b></summary>

Lade die neueste Version oben herunter, beende Chronon und entpacke das ZIP über den alten Ordner. Einstellungen und Videos bleiben erhalten.
</details>

Etwas anderes geht nicht? Klicke unten rechts im Hauptfenster auf **Fehler melden**, beschreibe kurz, was passiert ist, und klicke auf **Auf GitHub melden**. Der Bericht ist dann kopiert, du musst ihn nur noch einfügen. Startet Chronon gar nicht, [schreib ein Issue](https://github.com/nonxRated/Chronon-Public/issues) mit deiner Chronon-Version und deiner Grafikkarte.

## Chronon entfernen

1. Schalte **Automatisch starten** in den Einstellungen aus und beende Chronon.
2. Lösche den Ordner `Chronon`, den du entpackt hast.
3. Sollen auch die Einstellungen weg, lösche `%APPDATA%\Chronon` und `%LOCALAPPDATA%\Chronon`.

Deine Videos bleiben im Speicherort liegen.

## Verwendete Software

Chronon enthält [FFmpeg](https://ffmpeg.org) unter der GPL Version 3. Der Build stammt von [gyan.dev](https://www.gyan.dev/ffmpeg/builds). Im Ordner `Programm` liegen die Lizenz (`FFmpeg-Lizenz.txt`) und der Link zum Quellcode (`FFmpeg-Info.txt`). Außerdem nutzt Chronon [ScreenRecorderLib](https://github.com/sskodje/ScreenRecorderLib), [NAudio](https://github.com/naudio/NAudio) und [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/).

Der Quellcode von Chronon selbst ist nicht öffentlich.
