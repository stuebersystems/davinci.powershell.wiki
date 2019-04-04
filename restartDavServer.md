# DAVINCI SERVER neu starten

Du findest hier Details zum Skript `restartDavServer.ps1`. Dieses Skript startet den DAVINCI SERVER neu.

## Anwendungsfall

Ein DAVINCI SERVER, dessen Benutzerdatei `davinci.users` extern verändert wurde, muss neu gestartet werden, damit die neuen Benutzerdaten berücksichtigt werden.

## Wie funktioniert dieses Skript?

Das Skript `restartDavServer.ps1` startet den Windows-Dienst des DAVINCI SERVER neu. Der Neustart erfolgt nur dann, wenn sich die Benutzerdatei seit dem letzten Neustart verändert hat. Bei Fehlern wird eine E-Mail mit der Fehlermeldung an einen Administrator geschickt.

## Installation

1. Eine lokale DAVINCI SERVER-Installation wird benötigt.

2. Download der Dateien `restartDavServer.ps1` und `restartDavServer.params.template.json` aus dem Repository-Verzeichnis `ps` in ein Verzeichnis Deiner Wahl.

3. Konfiguration des Powershell-Skripts.

## Konfiguration des Powershell-Skripts

Lege eine Kopie der Datei `restartDavServer.params.template.json` an, editiere den Inhalt und speichere die Datei unter dem Namen `restartDavServer.params.json`. 

Hinweis: Die Konfigurationsdatei ist eine [JSON](https://www.json.org)-Datei. Das Zeichen `\` hat dabei eine spezielle Bedeutung und muss für Pfadangaben gedoppelt `\\` werden. 

Das Ergebnis könnte wie folgt aussehen:

```json
{
   "DavUserFile" : {
      "LocalPath" : "C:\\Users\\Public\\Documents\\Stueber Systems\\daVinci 6\\Arbeitsbereich\\daVinci.users",
      "LastSucessfullRestart" : null
   },
   "Email" : {
      "From" : "powershell@example.de",
      "To" : "admin@example.de",
      "SmtpServer" : "smtp.example.de",
      "SmtpUserName" : "myUserName",
      "SmtpPassword" : "myPassword",
      "UseSsl" : true
   }
}
```

## Aufruf

Zunächst musst Du die Windows Powershell (als Administrator) starten:

1. `Start > Windows Powershell > Windows Powershell`

2. Wechsele in den Ordner, in dem sich die Powershell-Skripte aus diesem Repository befinden (z.B. `cd c:\davinci\powershell`)

3. Tippe `.\restartDavServer.ps1 .\restartDavServer.params.json` ein.

## Automation

Das Neustarten des DAVINCI SERVER kann automatisiert werden. Beispiel:

1. Lege dazu in der Windows-Aufgabenplanung eine neue Aufgabe an und plane diese zeitlich (z.B. täglich, jeden Wochentag ab 08:00, Wiederholung alle 15 min).

2. Lege die zugehörige Aktion mit folgenden Parametern fest:

   * Programm/Skript = `Powershell.exe`
   * Argumente hinzufügen = `.\restartDavServer.ps1 .\restartDavServer.params.json > log-$(Get-Date -UFormat "%Y-%m-%d").txt`
   * Starten in (optional) = `c:\davinci\powershell`
   * Achte darauf, dass die Einstellungen unter Sicherheitsoptionen passend sind.
   
Die konfigurierte Aktion bewirkt folgendes: Sie startet das Powershell-Skript zum Hochladen der Dateien. Da dieser Prozess im Hintergrund läuft, wird die Ausgabe in einer Textdatei geloggt, so dass nachträglich geprüft werden kann, ob die Aktion erfolgreich war oder nicht. Dabei wird jeden Tag eine neue Textdatei angelegt. 
