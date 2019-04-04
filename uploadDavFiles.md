# DAVINCI Dateien auf FTP / WebDAV hochladen

Du findest hier Details zum Skript `uploadDavFiles.ps1`. Dieses Skript erlaubt die Synchronisation von DAVINCI-Daten zwischen zwei DAVINCI Servern via [FTP](https://tools.ietf.org/html/rfc959), [WebDAV](https://tools.ietf.org/html/rfc4918) oder Netzwerkordner.

## Anwendungsfall

Ein DAVINCI SERVER in einem lokalen Verwaltungsnetz ohne Zugang von außen möchte seine Daten mit einem zweiten DAVINCI SERVER außerhalb des Verwaltungsnetzwerks abgleichen. Der zweite DAVINCI SERVER dient dazu, Anfragen vom DAVINCI INFOSERVER zu verarbeiten. Diese Konstellation erlaubt die Publikation von DAVINCI-Stundenplänen und -Vertretungsplänen per Webseite oder DAVINCI MOBILE.

## Wie funktioniert dieses Skript?

Das Skript `uploadDavFiles.ps1` kopiert eine DAVINCI-Datei und die DAVINCI-User-Datei auf einen FTP-Server, einen WebDAV-Server oder in einen Netzwerkordner. Sie werden jeweils nur dann kopiert, wenn sie sich seit dem letzten erfolgreichen Hochladen verändert haben. Bei Fehlern wird eine E-Mail mit der Fehlermeldung an einen Administrator geschickt.

## Installation

1. Ein funktionierender FTP-Server oder WebDAV-Server auf dem Zielcomputer wird benötigt. Oder alternativ: Ein Netzwerkordner steht zur Verfügung.

2. Eine lokale Installation des DAVINCI Servers wird benötigt.

3. Download der Dateien `uploadDavFiles.ps1` und `uploadDavFiles.params.template.json` aus dem Repository-Verzeichnis `ps` in ein Verzeichnis Deiner Wahl.

4. Konfiguration des Powershell-Skripts.

## Konfiguration des Powershell-Skripts

Lege eine Kopie der Datei `uploadDavFiles.params.template.json` an, editiere den Inhalt und speichere die Datei unter dem Namen `uploadDavFiles.params.json`. 

Hinweis: Die Konfigurationsdatei ist eine [JSON](https://www.json.org)-Datei. Das Zeichen `\` hat dabei eine spezielle Bedeutung und muss für Pfadangaben gedoppelt `\\` werden. 

Das Ergebnis des Hochladens via FTP könnte wie folgt aussehen:

```json
{
   "DavFile" : {
      "LocalPath" : "C:\\Users\\Public\\Documents\\Stueber Systems\\daVinci 6\\Arbeitsbereich\\DAV-2D7DCB8D-74A4-4513-82BD-0998FA85A25B.davinci",
      "LastSucessfullUpload" : null
   },
   "DavUserFile" : {
      "LocalPath" : "C:\\Users\\Public\\Documents\\Stueber Systems\\daVinci 6\\Arbeitsbereich\\daVinci.users",
      "LastSucessfullUpload" : null
   },
   "Ftp" : {
      "Url" : "ftp://ftp.example.de",
      "UserName" : "myUserName1",
      "Password" : "myPassword1"
   },
   "Email" : {
      "From" : "powershell@example.de",
      "To" : "admin@example.de",
      "SmtpServer" : "smtp.example.de",
      "SmtpUserName" : "myUserName2",
      "SmtpPassword" : "myPassword2",
      "UseSsl" : true
   }
}
```

Das Ergebnis des Hochladens via WebDAV könnte wie folgt aussehen:

```json
{
   "DavFile" : {
      "LocalPath" : "C:\\Users\\Public\\Documents\\Stueber Systems\\daVinci 6\\Arbeitsbereich\\DAV-2D7DCB8D-74A4-4513-82BD-0998FA85A25B.davinci",
      "LastSucessfullUpload" : null
   },
   "DavUserFile" : {
      "LocalPath" : "C:\\Users\\Public\\Documents\\Stueber Systems\\daVinci 6\\Arbeitsbereich\\daVinci.users",
      "LastSucessfullUpload" : null
   },
   "WebDav" : {
      "Url" : "https://webdav.example.de",
      "UserName" : "myUserName1",
      "Password" : "myPassword1"
   },
   "Email" : {
      "From" : "powershell@example.de",
      "To" : "admin@example.de",
      "SmtpServer" : "smtp.example.de",
      "SmtpUserName" : "myUserName2",
      "SmtpPassword" : "myPassword2",
      "UseSsl" : true
   }
}
```

Das Ergebnis des Hochladens via Netzwerkordner könnte wie folgt aussehen:

```json
{
   "DavFile" : {
      "LocalPath" : "C:\\Users\\Public\\Documents\\Stueber Systems\\daVinci 6\\Arbeitsbereich\\DAV-2D7DCB8D-74A4-4513-82BD-0998FA85A25B.davinci",
      "LastSucessfullUpload" : null
   },
   "DavUserFile" : {
      "LocalPath" : "C:\\Users\\Public\\Documents\\Stueber Systems\\daVinci 6\\Arbeitsbereich\\daVinci.users",
      "LastSucessfullUpload" : null
   },
   "Shared" : {
      "DriveName" : "S",
      "FolderName" : "\\\\server\\folder",
      "UserName" : "myUserName1",
      "Password" : "myPassword1"
   },
   "Email" : {
      "From" : "powershell@example.de",
      "To" : "admin@example.de",
      "SmtpServer" : "smtp.example.de",
      "SmtpUserName" : "myUserName2",
      "SmtpPassword" : "myPassword2",
      "UseSsl" : true
   }
}
```

## Aufruf

Zunächst musst Du die Windows Powershell starten:

1. `Start > Windows Powershell > Windows Powershell`

2. Wechsele in den Ordner, in dem sich die Powershell-Skripte aus diesem Repository befinden (z.B. `cd c:\davinci\powershell`)

3. Tippe `.\uploadDavFiles.ps1 .\uploadDavFiles.params.json` ein.

## Automation

Das Hochladen der DAVINCI-Dateien kann automatisiert werden. Beispiel:

1. Lege dazu in der Windows-Aufgabenplanung eine neue Aufgabe an und plane diese zeitlich (z.B. täglich, jeden Wochentag ab 08:00, Wiederholung alle 15 min).

2. Lege die zugehörige Aktion mit folgenden Parametern fest:

   * Programm/Skript = `Powershell.exe`
   * Argumente hinzufügen = `.\uploadDavFiles.ps1 .\uploadDavFiles.params.json > log-$(Get-Date -UFormat "%Y-%m-%d").txt`
   * Starten in (optional) = `c:\davinci\powershell`
   * Achte darauf, dass die Einstellungen unter Sicherheitsoptionen passend sind.
   
Die konfigurierte Aktion bewirkt folgendes: Sie startet das Powershell-Skript zum Hochladen der Dateien. Da dieser Prozess im Hintergrund läuft, wird die Ausgabe in einer Textdatei geloggt, so dass nachträglich geprüft werden kann, ob die Aktion erfolgreich war oder nicht. Dabei wird jeden Tag eine neue Textdatei angelegt. 
