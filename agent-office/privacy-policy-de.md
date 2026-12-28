# CozyBusy Datenschutzerklärung

**Gültig ab: 2026-12-29**

---

**Betreiber:** GoWeAre · **Kontakt:** go.we.are.official@gmail.com

CozyBusy („die App“) ist eine App für Windows und Mac, die ausschließlich auf Ihrem Computer läuft. Der Betreiber erhebt, überträgt oder verkauft über die App keine personenbezogenen Daten von Ihnen.

**Was die App liest.** Die lokalen Sitzungsprotokolle der KI-Coding-Tools, die Sie verbinden – Claude Code, Codex, Antigravity, Gemini CLI, OpenCode und Cursor – (Projektnamen, Aufgabenstatus, Zeitstempel, Anfragen und Tool-Aktivitäten, Nutzung), um sie auf dem Bildschirm und in Benachrichtigungen anzuzeigen. Die Originalprotokolle werden nie verändert, und die App ruft kein KI-Modell auf. Dateien im Arbeitsordner einer Sitzung werden nur gelesen, wenn Sie eine Vorschau anfordern.

**Git-Daten.** Um die Anzahl der Pushes pro Tag anzuzeigen, liest die App die lokalen Git-Push-Einträge in den Projektordnern, die in Ihren Sitzungsprotokollen vorkommen. Sie stellt keine Verbindung zu entfernten Repositorys her und ändert Ihre Projektdateien nicht.

**Informationen zu Arbeitsfenstern.** Die App liest Fensterinformationen, um Ihre Arbeitsfenster zu verknüpfen, zu öffnen und anzuordnen und um Abschlussbenachrichtigungen für Aufgaben auszulassen, die Sie bereits ansehen. Unter Windows prüft sie Titel und Programmnamen geöffneter Fenster, um unterstützte IDE- und Terminalfenster herauszufiltern; Informationen zu anderen Fenstern werden nicht aufbewahrt. Auf dem Mac liest sie die Titel unterstützter IDE- und Terminalfenster nur, wenn Sie die Berechtigung für Bedienungshilfen erteilen. Beim Anordnen werden auch Position und Größe der Fenster verwendet. Eine Fensterverknüpfung speichert nur Fenster- und Prozessnummer sowie die Startzeit des Programms, nicht den Fenstertitel. Fensterinhalte werden nicht aufgezeichnet, und nichts davon wird an den Betreiber gesendet.

**Was auf Ihrem Computer gespeichert wird.** Pfade der verbundenen Ordner, Etagenaufteilung, Anzeige- und Benachrichtigungseinstellungen, Spitznamen und Notizen zu Sitzungen, Fensterverknüpfungen und der Fortschritt der Büroeinrichtung werden unter Windows in `%LOCALAPPDATA%\AgentOffice` und auf dem Mac in `~/Library/Application Support/AgentOffice` gespeichert. Auf dem Mac legt macOS Anzeigeeinstellungen und Cache in `~/Library/WebKit/com.goweare.agentoffice` und `~/Library/Caches/com.goweare.agentoffice` ab. Nichts davon wird an den Betreiber gesendet.

**Datenweitergabe.** Die App enthält keine Analysetools, keine Werbung, keinen Kontoserver und keinen Protokoll-Upload. Benutzeroberfläche und Datensammler kommunizieren nur innerhalb dieses Computers (127.0.0.1). Windows, macOS, Microsoft Store, Steam, WebView2 und die jeweiligen KI-Coding-Tools verarbeiten Daten nach ihren eigenen Richtlinien.

**Optionale Speichersynchronisierung.** Wenn Steam Cloud aktiviert ist oder Sie einen synchronisierten Ordner wie OneDrive auswählen, überträgt der jeweilige Synchronisierungsclient (Steam, OneDrive usw.) eine gemeinsame Speicherdatei. Sie enthält Büro- und Haustiernamen, Anzeigesprache, Beleuchtung und Design, das Aussehen von Mitarbeitern, Benutzerfigur und Haustieren, vorhandene Möbel, die Lobbygestaltung, Layoutvorlagen, den Lebensfortschritt und Albumnamen. Nicht enthalten sind Original-Sitzungsprotokolle, Projektpfade, projektspezifische Etagengestaltung, Spitznamen und Notizen zu Sitzungen sowie Fensterverknüpfungen. Übertragung und Aufbewahrung richten sich nach den Richtlinien des jeweiligen Anbieters; der Betreiber erhält Ihre Speicherdatei nicht. Wenn Sie die Synchronisierung trennen oder die Daten auf Ihrem Computer löschen, bleiben bereits hochgeladene Cloud-Kopien erhalten.

**Version aus dem Mac App Store.** Diese Version läuft in der macOS-Sandbox und liest Dateien nur in Ordnern, die Sie im Ordnerauswahlfenster freigeben. Die Freigabe wird auf Ihrem Computer gespeichert, damit die App die Protokolle auch beim nächsten Start lesen kann. Sie liest keine Fensterinformationen anderer Apps und bietet weder das Verknüpfen, Öffnen oder Anordnen von Arbeitsfenstern noch die Speichersynchronisierung. Einstellungen, Fortschritt und Caches liegen nicht in den oben genannten Mac-Ordnern, sondern im eigenen Ordner der App: `~/Library/Containers/com.goweare.cozybusy`. Dieser Ordner kann nach dem Löschen der App bestehen bleiben. Um auch die Daten zu entfernen, beenden Sie die App vollständig über die Menüleiste und löschen Sie diesen Ordner.

**Löschung.** Beim Deinstallieren der Microsoft-Store-App wird ihr lokaler Paketspeicher entfernt; ein von einer früheren ZIP-Version angelegter Ordner `%LOCALAPPDATA%\AgentOffice` kann jedoch erhalten bleiben. Bei der Steam- oder ZIP-Version unter Windows beenden Sie die App vollständig und löschen den Ordner `%LOCALAPPDATA%\AgentOffice`, um die von ihr erstellten Daten zu entfernen. Auf dem Mac beenden Sie die App vollständig über die Menüleiste und löschen die Ordner `~/Library/Application Support/AgentOffice`, `~/Library/WebKit/com.goweare.agentoffice` und `~/Library/Caches/com.goweare.agentoffice`. Bleibt der Datenordner erhalten, behalten Sie bei einer Neuinstallation unter demselben Benutzer Ihren Fortschritt. Die Original-Sitzungsprotokolle werden nicht gelöscht und vom jeweiligen Coding-Tool verwaltet.

**Kontakt.** Feedback, das Sie uns per E-Mail senden, wird nur zur Beantwortung verwendet und auf Anfrage gelöscht. Bitte senden Sie keine unbearbeiteten Sitzungsprotokolle, API-Schlüssel oder vollständigen Pfade.

**Änderungen.** Sollte eine Funktion jemals das Senden von Daten von Ihrem Computer erfordern, wird diese Erklärung zuerst aktualisiert, und die App bittet Sie um Ihre Einwilligung.
