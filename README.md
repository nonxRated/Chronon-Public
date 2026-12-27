<img src="logo.png" alt="Logo von Chronon" width="160">

# Chronon - Gaming Capture & Replay

**Chronon - Capture the moment.**

Chronon nimmt deine Spiele auf und speichert auf Tastendruck, was gerade passiert ist. Du spielst einfach weiter, der Clip liegt danach fertig in deiner Bibliothek. Dort kannst du ihn ansehen, schneiden und direkt an Discord schicken.

### [⬇ Chronon 1.0.7 herunterladen](https://github.com/nonxRated/Chronon-Public/releases/latest/download/Chronon-Capture.zip)

Für Windows 11 (64 Bit), 83 MB, keine Installation nötig.

![Hauptfenster von Chronon mit geöffneten Einstellungen](hauptfenster.png)

## Neu in Version 1.0.7

### Neu

- **Lieblingsclips markieren:** Mit dem Stern oben rechts auf einer Clip-Kachel markierst du den Clip als Favorit. Ein zweiter Klick entfernt den Stern wieder, und deine Markierung bleibt nach einem Neustart erhalten.
- **Ton nachträglich mischen:** Discord, Mikrofon und Systemton liegen jetzt als eigene Spuren im Video. Beim Schneiden hat jede einen Regler: Discord stumm, Spiel lauter, und du hörst es sofort in der Vorschau. Das klappt mit neuen Aufnahmen, bei denen mindestens zwei Tonquellen an waren. Ältere Videos haben weiter einen Regler für alles.
- **Desktop, Spiel oder Fenster:** Mit einem Klick wechselst du direkt zwischen einem ganzen Monitor, dem laufenden Spiel und einem einzelnen Fenster. Am Anfang ist „Spiel“ an, und Chronon merkt sich deine Wahl.
- **Replay wartet auf dein Spiel:** Du kannst Replay einschalten, bevor das Spiel läuft. Sobald es startet, zeigt dir ein Popup „Spiel erkannt“, und ab da wird mitgeschnitten. Minimierst du das Spiel, wird der Puffer verworfen und beginnt von vorne, wenn du zurückkommst.
- **Anzeige im Spiel:** Ein kleines Schild mit „Chronon“ am linken Bildrand zeigt dir, dass gerade aufgenommen wird: türkis bei Replay, rot bei einer Aufnahme. Im Video ist es nicht zu sehen, und in den Einstellungen kannst du es abschalten. Im exklusiven Vollbild kann das Spiel es verdecken.
- **Mikrofon auswählen:** Neben „Mikrofon“ steht jetzt, welches aufgenommen wird. Ein Klick zeigt alle angeschlossenen Mikrofone. Du kannst sogar mitten in der Aufnahme wechseln. Ist dein Mikrofon einmal nicht angeschlossen, läuft die Aufnahme trotzdem und nimmt es dazu, sobald es wieder da ist.
- **Keine Musik mehr im Clip:** Mit dem Knopf „Spotify“ neben dem Systemton lässt du Spotify weg, das Spiel ist weiter zu hören. Das geht auch während der Aufnahme. Gemeint ist die Spotify-App, nicht Spotify im Browser.
- **Lautstärke beim Schneiden:** Ein Regler macht den Clip leiser oder bis zu dreimal so laut. Du hörst es sofort in der Vorschau, und laute Stellen werden begrenzt, damit nichts kratzt.
- **Fehler melden:** Unten in den Einstellungen und bei Fehlermeldungen erstellst du mit einem Klick einen Bericht mit PC, Encoder, Einstellungen und den letzten Fehlern. Ordner, Namen und Links sind entfernt. Verschickt wird nichts, bis du ihn selbst kopierst und einfügst.

### Verbessert

- **Replay im Mittelpunkt:** Der große Knopf im Hauptfenster startet jetzt Replay. Die normale Aufnahme liegt direkt darunter neben „Clip speichern“.
- **H.264 und H.265 können jetzt so viel wie AV1:** Programme, die du erst während der Aufnahme startest, sind mit Ton dabei. Fällt eine Tonquelle aus, läuft die Aufnahme weiter. Nach einem Absturz rettet Chronon das Video beim nächsten Start. Der Prozessor hat bei diesen Aufnahmen etwas mehr zu tun als vorher.
- **Weniger Last auf AMD-Karten:** Bei Replay und AV1 rechnet jetzt die Grafikkarte die Farben um. Das nimmt dem Prozessor einen großen Teil der Arbeit ab.

### Behoben

- **Bildqualität bei schnellen Bewegungen:** Die eingestellte Bitrate wird bei Aufnahmen und Replay-Clips nicht mehr durch eine zu hoch gemeldete Bildrate ausgebremst. Das war besonders bei AMD-AV1 sichtbar.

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
- **Normale Aufnahme:** Starten, spielen, stoppen. Die Länge ist nur durch deinen Speicherplatz begrenzt.
- **Desktop, Spiel oder Fenster:** Du bestimmst, was im Video landet. Bei **Spiel** erkennt Chronon dein Spiel von selbst, zeigt dir „Spiel erkannt“ und nimmt nie deinen Bildschirm auf. **Desktop** nimmt einen ganzen Monitor auf, **Fenster** ein einzelnes Programm.
- **Ton nach Wahl:** Discord, Mikrofon und Systemton lassen sich einzeln einschalten und von 0 bis 200 % regeln, auch während der Aufnahme. Du wählst dein Mikrofon aus und kannst Spotify weglassen, damit keine Musik im Clip landet.
- **Kurze Meldungen im Spiel:** Ein Popup zeigt, dass der Clip gespeichert ist. In der Aufnahme ist es nicht zu sehen.

**Verwalten und teilen**
- **Bibliothek:** Alle Clips nach Tagen sortiert, mit Vorschaubild, Suche und Filter nach Spiel.
- **Schneiden:** Anfang und Ende ziehen, Discord, Mikrofon und Systemton einzeln lauter oder leiser stellen, speichern. Das Original bleibt erhalten.
- **An Discord senden:** Clips mit einem Klick in einen Channel posten. Zu große Clips verkleinert Chronon vorher selbst.

## Läuft es auf meinem PC?

Du brauchst **Windows 11 (64 Bit)**. Was geht, hängt von der Grafikkarte ab:

| Grafikkarte | Aufnahme und Replay | Passender Encoder |
|---|---|---|
| NVIDIA ab RTX 40, AMD Radeon ab RX 7000, Intel Arc | ✅ | AV1 |
| Ältere Karten von NVIDIA, AMD und Intel | ✅ | H.264 |
| Ohne passende Grafikkarte | ⚠️ der Prozessor nimmt auf | H.264 |

Beim ersten Start testet das Quick Setup deinen PC und stellt alles passend ein. Wiederholen kannst du das in den Einstellungen mit **Automatisch einstellen**, zum Beispiel nach dem Einbau einer neuen Grafikkarte. Intel ist neu dabei und noch nicht getestet. Bei Problemen hilft oft ein aktueller Grafiktreiber.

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
4. Schalte im Hauptfenster ein, was zu hören sein soll. Der Systemton mit dem Spielton ist am Anfang **aus**. Neben „Mikrofon“ wählst du dein Mikrofon, und mit **Spotify an/aus** neben „Systemton“ bestimmst du, ob deine Musik in den Clips landet.
5. Klicke auf **Replay starten** und spiele. Das Spiel muss noch nicht laufen, Replay wartet darauf. Minimierst du das Spiel, beginnt der Puffer danach von vorne.
6. Drücke nach einer guten Szene deine Taste. Das war's, der Puffer läuft weiter.

Lieber alles am Stück? Klicke auf **Aufnahme starten** oder lege dafür einen eigenen Hotkey fest. Replay und normale Aufnahme gehen nicht gleichzeitig.

> **Tipp:** Mit **Automatisch starten** in den Einstellungen läuft Chronon ab der nächsten Anmeldung im Hintergrund, und Replay ist sofort an. Du findest es dann als Symbol neben der Uhr. Beenden kannst du es dort per Rechtsklick. Replay startet dabei nur, wenn deine Grafikkarte den eingestellten Encoder kann oder du **Kodieren auf** selbst auf CPU gestellt hast.

## Clips ansehen, schneiden und teilen

Klicke im Hauptfenster auf **Bibliothek**. Ein Klick auf einen Clip spielt ihn ab, ein Rechtsklick oder `⋯` zeigt alles, was du damit machen kannst. Mit dem Kreis oben links am Clip wählst du mehrere aus, um sie zusammen zu kopieren oder zu löschen.

- **Umbenennen:** Im Player auf den Titel klicken.
- **Schneiden:** Im Player auf „Schneiden“ klicken, Anfang und Ende ziehen und speichern. Für Discord, Mikrofon und Systemton gibt es je einen Regler, von stumm bis dreimal so laut. Dafür müssen bei der Aufnahme mindestens zwei davon an gewesen sein, sonst gibt es einen Regler für alles. „Schnell“ geht sofort und ohne Qualitätsverlust beim Bild, der Clip kann aber etwas früher beginnen.
- **Kopieren:** Legt den Clip in die Zwischenablage. In Discord mit `Strg + V` einfügen, dann gilt das Upload-Limit deines eigenen Kontos.
- **Für Discord verkleinern:** Speichert eine Kopie mit 20, 50 oder 100 MB.
- **Löschen:** Verschiebt den Clip in den Papierkorb.

### Direkt in einen Discord-Channel senden

Dafür braucht der Channel einmalig einen Webhook. Du brauchst auf dem Server das Recht „Webhooks verwalten“.

1. In Discord: Zahnrad am Channel → **Integrationen** → **Webhooks** → **Neuer Webhook** → **Webhook-URL kopieren**.
2. In Chronon: Clip öffnen → **Senden** → **Channel hinzufügen** und die URL einfügen.

Gib die Webhook-URL nicht weiter. Wer sie kennt, kann in den Channel schreiben. Discord nimmt auf diesem Weg höchstens 20 MB an, auch mit Nitro. Größere Clips verkleinert Chronon dafür selbst.

### Tasten im Player

| Taste | Wirkung |
|---|---|
| `Leertaste` | Wiedergabe und Pause |
| `←` / `→` | 5 Sekunden zurück oder vor, beim Schneiden 1 Sekunde |
| `F` | Vollbild |
| `M` | Ton aus |
| `I` / `O` | Beim Schneiden: Anfang oder Ende auf das aktuelle Bild setzen |
| `Esc` | Schneiden abbrechen oder zurück zur Bibliothek |

## Einstellungen

| Einstellung | Bedeutung | Am Anfang |
|---|---|---|
| Auflösung | Größe des Videos | Original |
| Framerate | Bilder pro Sekunde | 60 FPS |
| Bitrate | Mehr sieht besser aus, macht die Datei aber größer | 30 Mbit/s |
| Encoder | AV1, H.264 oder H.265, siehe [Grafikkarte](#läuft-es-auf-meinem-pc) | AV1 |
| Kodieren auf | GPU ist die Grafikkarte, CPU der Prozessor. Kann die Grafikkarte den Encoder nicht, übernimmt der Prozessor | GPU |
| Länge eines Clips | So weit reicht Replay zurück | 1 Minute |
| Hotkeys | Je eine Taste für „Clip speichern“ und „Aufnahme starten/stoppen“. Buchstaben und Zahlen nur mit Strg oder Alt | nicht belegt |
| Anzeige im Spiel | Kleines Schild „Chronon“ am linken Bildrand, solange aufgenommen wird: türkis bei Replay, rot bei einer Aufnahme. Im Video ist es nicht zu sehen | an |
| Automatisch starten | Mit Windows im Hintergrund starten | aus |
| Speicherort | Ordner für deine Videos | dein Videoordner |

Bei 30 Mbit/s braucht eine Minute Video ungefähr 225 MB.

## Updates

Chronon sucht beim Start und alle sechs Stunden nach einer neuen Version. Gibt es eine, zeigt ein Fenster die Neuerungen, und du entscheidest: **Jetzt aktualisieren** oder **Später**. Während einer Aufnahme wirst du nicht gefragt. Einstellungen und Videos bleiben erhalten.

Von Hand suchen kannst du ganz unten in den Einstellungen. Jedes Update ist signiert und wird vor dem Einbauen geprüft. Startet eine neue Version nicht, kommt automatisch die alte zurück.

## Datenschutz

- Du brauchst kein Konto, und Chronon sammelt keine Nutzungsdaten.
- Deine Clips bleiben auf deinem PC, bis du sie selbst teilst.
- Chronon verbindet sich mit GitHub, um nach Updates zu suchen, und mit Discord, wenn du einen Channel hinzufügst oder einen Clip sendest.
- Webhook-Links speichert Chronon verschlüsselt auf deinem PC.
- Der Fehlerbericht wird nie von selbst verschickt. Du siehst ihn vorher und kannst alles ändern.

Nimmst du Discord mit auf, sind auch deine Freunde im Clip zu hören. Frag sie, bevor du ihn veröffentlichst.

## Hilfe bei Problemen

<details>
<summary><b>Chronon startet nicht</b></summary>

Meist fehlt die Visual-C++-Laufzeit von Microsoft. [Hier herunterladen](https://aka.ms/vs/17/release/vc_redist.x64.exe), installieren und noch einmal versuchen. Prüfe auch, ob das ZIP komplett entpackt ist und der Ordner `Programm` neben `Chronon.exe` liegt.
</details>

<details>
<summary><b>Das Video ruckelt oder das Spiel wird langsam</b></summary>

Klicke in den Einstellungen auf **Automatisch einstellen**. Steht bei der Aufnahme danach trotzdem **CPU** unter der Zeit, aktualisiere den Grafiktreiber. Sonst hilft es, Bitrate, Framerate oder Auflösung zu senken.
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

Etwas anderes geht nicht? Klicke ganz unten in den Einstellungen auf **Fehler melden**, beschreibe kurz, was passiert ist, und klicke auf **Auf GitHub melden**. Der Bericht ist dann kopiert, du musst ihn nur noch einfügen. Startet Chronon gar nicht, [schreib ein Issue](https://github.com/nonxRated/Chronon-Public/issues) mit deiner Chronon-Version und deiner Grafikkarte.

## Chronon entfernen

1. Schalte **Automatisch starten** in den Einstellungen aus und beende Chronon.
2. Lösche den Ordner `Chronon`, den du entpackt hast.
3. Sollen auch die Einstellungen weg, lösche `%APPDATA%\Chronon` und `%LOCALAPPDATA%\Chronon`.

Deine Videos bleiben im Speicherort liegen.

## Verwendete Software

Chronon enthält [FFmpeg](https://ffmpeg.org) unter der GPL Version 3. Der Build stammt von [gyan.dev](https://www.gyan.dev/ffmpeg/builds). Im Ordner `Programm` liegen die Lizenz (`FFmpeg-Lizenz.txt`) und der Link zum Quellcode (`FFmpeg-Info.txt`). Außerdem nutzt Chronon [ScreenRecorderLib](https://github.com/sskodje/ScreenRecorderLib), [NAudio](https://github.com/naudio/NAudio) und [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/).

Der Quellcode von Chronon selbst ist nicht öffentlich.
