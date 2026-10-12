# Windows Server 2025 & Active Directory Homelab 
## Projektübersicht 
In diesem Projekt habe ich mithilfe von VMware Fusion eine virtuelle Windows-Domänenumgebung aufgebaut, um praktische Erfahrungen in der IT-Systemadministration und im IT-Support zu sammeln.

Das Homelab simuliert eine kleine Unternehmensumgebung mit einem Windows Server als Domain Controller und einem Windows 11 Pro Client.

Schwerpunkte des Projekts:
- Installation und Konfiguration von Windows Server 2025 
- Einrichtung von Active Directory Domain Services (AD DS) und DNS
- Verwaltung von Benutzern, Gruppen und Organisationseinheiten (OUs) 
- Einbindung eines Windows 11 Clients in die Domäne 
- Konfiguration von Gruppenrichtlinien (GPOs) 
- Einrichtung einer SMB-Dateifreigabe mit NTFS-Berechtigungen 
- Systematische Fehleranalyse und Behebung eines DNS-Problems 

## Verwendete Technologien 
- VMware Fusion 
- Windows Server 2025 
- Windows 11 Pro 
- Active Directory
- DNS 
- Group Policy Management 
- SMB / NTFS 
- Windows-Kommandozeile 

## Lab-Umgebung 
| Komponente | Konfiguration |
|---|---|
| Domain Controller | DC01 | 
| Client | CLIENT01 |
| Domäne | corp.example.test |
| IP-Adresse DC01 | 192.168.42.10 |
| Virtualisierung | VMware Fusion | 


## Netzwerkarchitektur 
Die virtuelle Testumgebung besteht aus zwei virtuellen Maschinen, die über ein gemeinsames VMware-Netzwerk miteinander kommunizieren.

DC01 übernimmt die Rolle des Domain Controllers und stellt Active Directory sowie DNS bereit.

CLIENT01 ist ein Windows 11 Pro Client, der Mitglied der Domäne corp.example.test ist.
Als DNS-Server verwendet Client01 die IP-Adresse 192.168.42.10 von DC01.


## Active Directory - Benutzer und Gruppenverwaltung
Zur strukturierten Verwaltung der Benutzer und Computer habe ich in Active Directory eine Organisationseinheit namens Company erstellt.

Innerhalb von Company habe ich folgende Organisationseinheiten angelegt:

- Accounting
- IT
- Management
- Sales 
- Groups
- Workstations 

Zusätzlich habe ich mehrere Domänenbenutzer erstellt und die Sicherheitsgruppe GG_IT eingerichtet.

Über die Gruppe GG_IT werden Zugriffsrechte auf die IT-Dateifreigabe zentral verwaltet.


## Windows 11 - Domain Join 
Den Windows 11 Pro Client CLIENT01 habe ich in die Active-Directory-Domäne corp.example.test aufgenommen.

Dafür wurde als DNS-Server die IP-Adresse 192.168.42.10 des Domain Controllers DC01 konfiguriert.

Nach dem erfolgreichen Domain Join habe ich die Anmeldung mit verschiedenen Domänenbenutzerkonten getestet.

Die erfolgreiche Anmeldung bestätigte, dass die Domänenanbindung und die Benutzerauthentifizierung funktionieren.


## Gruppenrichtlinien (Group Policy)
Zur zentralen Verwaltung der Windows-Clients habe ich eine Gruppenrichtlinie mit dem Namen Workstation Security Policy erstellt.

Die Richtlinie dient dazu, Sicherheitseinstellungen für Domänencomputer zentral zu verwalten.

Zur Überprüfung der Gruppenrichtlinien habe ich auf CLIENT01 das Windows-Werkzeug gpresult verwendet.


## SMB-Dateifreigabe und NTFS-Berechtigungen
Auf dem Domain Controller DC01 habe ich den Ordner C:\Shares\IT erstellt und als Netzwerkfreigabe bereitgestellt.

Freigabepfad: \\DC01\IT

Die Zugriffsrechte wurden über die Active-Directory-Sicherheitsgruppe GG_IT verwaltet.

Konfigurierte Berechtigungen:

- Freigabeberechtigung: Ändern und Lesen
- NTFS-Berechtigung: Ändern (Modify) 
- Kein Vollzugriff für GG_IT 

Anschließend habe ich den Zugriff von CLIENT_01 aus getestet.

Ein berechtigter IT_Benutzer konnte auf die Freigabe zugreifen und eine Testdatei erstellen.

Zusätzlich wurde der Zugriff mit einem Benutzer ohne entsprechende Berechtigung getestet.

Ziel war es, das Prinzip der minimalen Rechtevergabe (Least Privilege) praktisch umzusetzen. 


## Troubleshooting - DNS-Fehler (INC-001) 

### Problembeschreibung 
Auf CLIENT01 wurde ein DNS-Problem simuliert. 
Die DNS-Serveradresse wurde absichtlich von 192.168.42.10 auf 8.8.8.8 geändert.

Dadurch konnte die interne Domäne corp.example.test nicht mehr aufgelöst werden.

### Fehleranalyse 
Zur Eingrenzung des Problems habe ich folgende Befehle verwendet:

- ipconfig /flushdns
- ping 192.168.42.10 
- nslookup corp.example.test

Der Ping auf den Domain Controller war erfolgreich. Die Netzwerkverbindung funktionierte somit weiterhin.

Die DNS-Namensauflösung schlug jedoch fehl.

### Fehlerbehebung 
Ich habe den DNS-Server auf CLIENT01 wieder auf 192.168.42.10 geändert.

Anschließend habe ich den DNS-Cache geleert und die Namensauflösung erneut überprüft.

### Ergebnis 
- nslookup corp.example.test erfolgreich 
- pimg DC01 erfolgreich 
- DNS-Namensauflösung wiederhergestellt 

Der Fehler konnte auf eine falsche DNS-Serverkonfiguration zurückgeführt und erfolgreich behoben werden.

## Fazit und Lernergebnisse 
Durch dieses Homelab konnte ich praktische Erfahrungen mit der Administration einer Windows-Domänenumgebung sammeln.

Dabei habe ich gelernt: 

- Active Directory und DNS einzurichten 
- Benutzer und Sicherheitsgruppen zu verwalten 
- Windows-Clients in eine Domäne aufzunehmen 
- Gruppenrichtlinien zu konfigurieren 
- SMB- und NTFS-Berechtigungen einzurichten 
- Zugriffsberechtigungen praktisch zu testen 
- DNS-Probleme systematisch zu analysieren und zu beheben 

Besonders hilfreich war der simulierte Helpdesk-Fall INC-001, bei dem ich die Fehlerursache selbstständig ermitteln und die Funktion anschließend überprüfen konnte.

Das Projekt hat mein Verständnis für Windows-Systemadministration, IT-Sicherheit und strukturiertes Troubleshooting vertieft.


## Screenshots 

### Active Directory Structure 
![Active Directory Structure](screenshots/01-active%20directory-structure%20.png) 

### Windows 11 Domain Join 
![Windows 11 Domain Join](screenshots/02-windows11-domain-join.png)

### Group Policy Configuration
![Group Policy](screenshots/03-gpo-verification.png)

### SMB File Share 
![SMB File Share](screenshots/04-smb-file-share-test.png)

### DNS Troubleshooting - Before
![DNS Error](screenshots/05-dns-error-before.png)

### DNS Troubleshooting - After 
![DNS Resolved](screenshots/06-dns-error-resolved..png)
