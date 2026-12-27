<img src="logo.png" alt="Logo von Chronon" width="160">

# Chronon - Gaming Capture & Replay

**Chronon - Capture the moment.**

Chronon nimmt deine Spiele auf und speichert auf Tastendruck, was gerade passiert ist. Du spielst einfach weiter, der Clip liegt danach fertig in deiner Bibliothek. Dort kannst du ihn ansehen, schneiden und direkt an Discord schicken.

### [⬇ Chronon 1.0.6 herunterladen](https://github.com/nonxRated/Chronon-Public/releases/latest/download/Chronon-Capture.zip)

Für Windows 11 (64 Bit), 83 MB, keine Installation nötig.

![Hauptfenster von Chronon mit geöffneten Einstellungen](hauptfenster.png)

## Neu in Version 1.0.6

### Neu

- **Quick Setup:** Beim ersten Öffnen legst du in zwei Schritten Hotkeys, Speicherort und Aufnahmequalität fest. Der Systemtest schlägt dir passende Werte vor. Nutzt du Chronon schon, siehst du es nach dem Update einmal, und deine Einstellungen bleiben, solange du nichts änderst.
- **Hotkey für normale Aufnahmen:** Eine Taste startet und stoppt die Aufnahme, auch mitten im Spiel. Ein Popup zeigt dir, ob sie läuft. Festlegen kannst du sie im Quick Setup oder in den Einstellungen, am Anfang ist sie frei.
- **Mehrere Clips auswählen:** Klicke in der Bibliothek auf den Kreis oben links am Clip, um mehrere zu markieren und zusammen zu kopieren oder zu löschen. Der Kreis neben einem Tag wählt alle Clips dieses Tages aus. Mit Umschalt+Klick markierst du einen ganzen Bereich, mit Strg+A alles.
- **Bibliothek nach Tagen sortiert:** Deine Clips stehen jetzt unter „Heute“, „Gestern“ und dem Wochentag. Daneben siehst du, was du gespielt hast. Was älter als eine Woche ist, wird nach Monaten geordnet.

### Verbessert

- **Einstellungen klappen mittig auf:** Das Fenster wächst jetzt zu beiden Seiten gleich weit, wie bei der Bibliothek. Vorher ging es nur nach rechts.
- **Neues Logo und neue Farbe:** Chronon hat ein eigenes Zeichen bekommen. Du siehst es am Programm, in der Taskleiste und im Infobereich. Schalter, Regler und Knöpfe sind jetzt passend dazu türkis statt blau.

### Behoben

- **Bibliothek bleibt nicht mehr leer:** FPS-Anzeigen wie RivaTuner (MSI Afterburner) konnten die Bibliothek zum Absturz bringen, zum Beispiel beim Wechseln mit Alt+Tab. Chronon lädt sie jetzt von selbst neu.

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
- **Automatische Spielerkennung:** Läuft ein Spiel, nimmt Chronon das Spiel auf, sonst den Hauptmonitor. Du kannst auch einen Monitor oder ein Fenster fest auswählen.
- **Ton nach Wahl:** Discord, Mikrofon und Systemton lassen sich einzeln einschalten und von 0 bis 200 % regeln, auch während der Aufnahme.
- **Kurze Meldungen im Spiel:** Ein Popup zeigt, dass der Clip gespeichert ist. In der Aufnahme ist es nicht zu sehen.

**Verwalten und teilen**
- **Bibliothek:** Alle Clips nach Tagen sortiert, mit Vorschaubild, Suche und Filter nach Spiel.
- **Schneiden:** Anfang und Ende ziehen, speichern. Das Original bleibt erhalten.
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
3. Schalte im Hauptfenster ein, was zu hören sein soll. Der Systemton mit dem Spielton ist am Anfang **aus**.
4. Klicke auf **Replay starten** und spiele.
5. Drücke nach einer guten Szene deine Taste. Das war's, der Puffer läuft weiter.

Lieber alles am Stück? Klicke auf **Aufnahme starten** oder lege dafür einen eigenen Hotkey fest. Replay und normale Aufnahme gehen nicht gleichzeitig.

> **Tipp:** Mit **Automatisch starten** in den Einstellungen läuft Chronon ab der nächsten Anmeldung im Hintergrund, und Replay ist sofort an. Du findest es dann als Symbol neben der Uhr. Beenden kannst du es dort per Rechtsklick. Replay startet dabei nur, wenn deine Grafikkarte den eingestellten Encoder kann oder du **Kodieren auf** selbst auf CPU gestellt hast.

## Clips ansehen, schneiden und teilen

Klicke im Hauptfenster auf **Bibliothek**. Ein Klick auf einen Clip spielt ihn ab, ein Rechtsklick oder `⋯` zeigt alles, was du damit machen kannst. Mit dem Kreis oben links am Clip wählst du mehrere aus, um sie zusammen zu kopieren oder zu löschen.

- **Umbenennen:** Im Player auf den Titel klicken.
- **Schneiden:** Im Player auf „Schneiden“ klicken, Anfang und Ende ziehen und speichern. „Schnell“ geht sofort und ohne Qualitätsverlust, der Clip kann aber etwas früher beginnen.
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

Schalte im Hauptfenster **Systemton aufnehmen** ein. Mit H.264 und H.265 muss das Spiel außerdem schon laufen, wenn du die Aufnahme startest.
</details>

<details>
<summary><b>Es wird das falsche Bild aufgenommen</b></summary>

Klicke auf **Aufnahmequelle** und wähle den Monitor oder das Fenster selbst aus. Minimierte Fenster lassen sich nicht aufnehmen.
</details>

<details>
<summary><b>Ich sehe im Spiel kein Popup</b></summary>

Im exklusiven Vollbild kann das Spiel das Popup verdecken. Der Clip wird trotzdem gespeichert. Stelle das Spiel auf „Randloses Fenster“, dann ist es zu sehen.
</details>

<details>
<summary><b>Die Bibliothek öffnet sich nicht</b></summary>

Dann fehlt die [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). Sie ist bei Windows 11 normalerweise schon dabei und kostenlos.
</details>

<details>
<summary><b>Das Update klappt nicht</b></summary>

Lade die neueste Version oben herunter, beende Chronon und entpacke das ZIP über den alten Ordner. Einstellungen und Videos bleiben erhalten.
</details>

Etwas anderes geht nicht? [Schreib ein Issue](https://github.com/nonxRated/Chronon-Public/issues) und nenne deine Chronon-Version, deine Grafikkarte und was du gemacht hast.

## Chronon entfernen

1. Schalte **Automatisch starten** in den Einstellungen aus und beende Chronon.
2. Lösche den Ordner `Chronon`, den du entpackt hast.
3. Sollen auch die Einstellungen weg, lösche `%APPDATA%\Chronon` und `%LOCALAPPDATA%\Chronon`.

Deine Videos bleiben im Speicherort liegen.

## Verwendete Software

Chronon enthält [FFmpeg](https://ffmpeg.org) unter der GPL Version 3. Der Build stammt von [gyan.dev](https://www.gyan.dev/ffmpeg/builds). Im Ordner `Programm` liegen die Lizenz (`FFmpeg-Lizenz.txt`) und der Link zum Quellcode (`FFmpeg-Info.txt`). Außerdem nutzt Chronon [ScreenRecorderLib](https://github.com/sskodje/ScreenRecorderLib), [NAudio](https://github.com/naudio/NAudio) und [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/).

Der Quellcode von Chronon selbst ist nicht öffentlich.
