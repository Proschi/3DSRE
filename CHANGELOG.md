# Änderungen / Changelog

Neueste Version zuerst. Ausführliche Hilfe zu jeder Funktion steht in der App unter Hilfe.

## 1.3.297 – Korrekturen zu 1.3.296

Der Lückenwächter markiert die gefundene Stelle als halbtransparenten Kasten in der Größe des betroffenen Bereichs statt als große Drahtkugel. Die Schräge einer Rippe ist eine einzige gerade Kante, die Rippenskizze besteht nur noch aus wenigen Elementen.

## 1.3.296 – Lückenwächter, parametrische Werkzeuge, Teile in Baugruppen einfügen

Nach jedem Konstruktionsschritt der KI prüft 3DSRE, ob am CAD eine Lücke entstanden ist, wo der Scan Material hat (zu tiefer Schnitt, Spalt zwischen Features, fehlende Fläche) – der Schritt wird dann zurückgenommen, die Stelle markiert und die KI bekommt Ort, Größe und Hinweis. Neue Gruppe „Parametrisch“: Rippe, Formschräge an mehreren Flächen (Winkel und neutrale Ebene aus dem Scan), Radien/Bohrungen entfernen, Featurebaum aus umgewandelten oder importierten Körpern, Lippe/Nut für Gehäuse, Abhängigkeiten & Reparatur. In Baugruppen lassen sich Teile einfügen – STEP/IGES als exakte Körper oder ein neues, aktives Teil. Notizen werden mit Fadenkreuz-Marker genau auf Scan oder CAD gesetzt und rasten an Kanten ein.

## 1.3.295 – Radien, Fasen und Aufdicken im nativen Kern, vollständige Werkzeugliste

Größere Verrundungen und Fasen sowie das Aufdicken und Versetzen von Freiformflächen rechnet der native Kern – mit Zeitgrenze, die Oberfläche bleibt bedienbar; bei Problemen übernimmt automatisch der eingebaute Kern. Die Claude-Erweiterung bezieht ihre Werkzeugliste immer aus der App (beim Bauen und live) und meldet Änderungen an Claude.

## 1.3.294 – Skizze auf dem zweiten Monitor, Befehlsleiste verschiebbar, schneller und stabiler

Der Skizzen-Editor lässt sich in ein eigenes Fenster holen – bei zwei Monitoren automatisch auf den anderen Bildschirm, die 3D-Ansicht bleibt im Hauptfenster. Die Befehlsleiste lässt sich am Griff verschieben: frei schwebend oder oben bzw. unten angedockt. Bearbeitet die KI eine Skizze, wird der Körper erst am Ende neu berechnet, statt nach jedem Befehl. Der native Rechenkern läuft dauerhaft im Hintergrund und rechnet auch das Trimmen an Freiformflächen; unveränderte Abweichungsmessungen werden nicht wiederholt. Hängt die Oberfläche, bietet die App „Neu laden“ mit anschließender Wiederherstellung der letzten Sicherung an.

## 1.3.293 – Eigener nativer Rechenkern

3DSRE bringt einen eigenen nativen Rechenkern mit (OpenCascade 7.8 als 64-Bit-Programm, alle Prozessorkerne, keine 2-GB-Grenze; Windows, macOS, Linux). Schwere Boolesche Operationen, vor allem mit Freiformflächen, laufen dort in einem eigenen Prozess mit Zeitgrenze – hängt eine Rechnung, wird sie abgebrochen, statt die App einzufrieren. FreeCAD wird dafür nicht mehr gebraucht. Doppelt symmetrische Teile baut die KI als Viertel und spiegelt zweimal; Bauplan und Konstruktionsabsicht stehen nebeneinander.

## 1.3.292 – Zusammenarbeit mit der KI, Parametrisch + NURBS, Symmetrie

### KI und Nutzer modellieren gemeinsam

Die KI legt vor dem Modellieren einen Bauplan an, den man ändern, ergänzen und freigeben kann. Unter „Absicht“ hält man die Konstruktionsabsicht fest (Symmetrie, Bezugsfläche, Toleranz, Normmaße); die KI richtet sich danach. Notizen am Modell können Aufträge an die KI sein und werden abgehakt. Die Fußzeile zeigt offene Punkte und den Anteil parametrischer Körper, der Verlauf färbt jeden Schritt nach seiner Abweichung zum Scan. Verwirft man einen Schritt der KI, schlägt sie ihn nicht wieder vor.

### Parametrisch zuerst

Datei → „Parametrisch + NURBS“ baut einen parametrischen Hüllkörper aus den Umrissen, setzt Bohrungen und Radien als Features und zieht freie Flächen als NURBS-Schnitte ab – Ergebnis ist ein gültiger Volumenkörper. Symmetrische Teile werden nur zur Hälfte konstruiert (doppelt symmetrische zu einem Viertel) und am Schluss gespiegelt. Die KI arbeitet in kleinen Schritten mit Kontrollen dazwischen und speichert nach fertigen Abschnitten selbstständig, die vorige Fassung bleibt als Sicherung daneben.

### Konstruieren und Bedienung

Ein Sweep läuft entlang der Leitlinie durch mehrere Skizzen („Zwischenprofile“). Skizzen, die ein Körper verwendet, sind markiert; vor dem Löschen kommt eine Warnung. Fenster lassen sich verschieben, die seitlichen Leisten in der Breite verstellen. „Projekt speichern“ fragt nur beim ersten Mal nach dem Ort.

### Korrekturen

Bei mehreren Bohrungsdurchmessern bleiben alle Bohrungen erhalten. Freiform-Schnitte aus der Abweichung hängen an gewölbten Teilen nicht mehr (rund eine Minute statt Stillstand).

## 1.3.291 – Parametrisch zuerst, Formabweichung, Verformung animieren

### KI-Strategie

Ziel der KI ist immer ein sauberes, geschlossenes, parametrisches Bauteil: Skizzen mit Maßen, Extrusion oder Rotation, Bohrungen, Fasen und Verrundungen als Features. Freie Formen entstehen als NURBS-Flächen aus dem Scan und werden vom parametrischen Hüllkörper abgezogen. Vor dem Fertigmelden prüft die KI Körperart, Gültigkeit, bestimmte Skizzen und ob genau ein Bauteil übrig ist.

### Prüfen und Bedienung

„Formabweichung zeigen“ färbt den Scan gegen eine Grundform (Ebenheit, Rundheit) mit Formfehler und RMS. „Verformung animieren“ lässt den Scan zwischen CAD-Form und überhöhter Abweichung pendeln. Die Ansicht dreht sich um den Punkt unter dem Mauszeiger; der Farbbereich der Abweichung stellt sich selbst passend ein; „Best-Fit“ richtet bei markiertem Bereich nur daran aus.

## 1.3.290 – Grundform per Klick, Maussteuerung, Statusanzeige, Bericht kopieren

### Grundform per Klick

Bezug → „Per Klick“ (Taste G): Ein Klick auf eine Fläche des Scans erkennt Ebene, Zylinder, Kegel oder Kugel und passt sie als Vorschau an. Die Art lässt sich fest wählen, Shift+Klick nimmt weitere Bereiche dazu, „Bekannter Ø“ hält den Durchmesser auf dem Nennmaß. Enter oder Mittelklick legt das Element an.

### Leichter einsteigen, Maus und Tasten

Beim Laden fragt das Programm nach der Einheit, wenn ein Netz auffällig groß oder klein ist. Die Leiste hebt den nächsten sinnvollen Schritt hervor (abschaltbar). Ansicht → „Maus“ belegt die Maustasten wie im gewohnten CAD-Programm (z. B. „Mitte dreht“), das Mausrad lässt sich umkehren. Tasten 1–4 wechseln zwischen Drehen, Pinsel, Rechteck und Lasso, `[` und `]` ändern die Pinselgröße. Dateien lassen sich per Link öffnen (`?open=<Adresse>`).

### Statusanzeige, Soll-Ist-Vergleich, Bericht

Unten links steht immer Bereit, Arbeitet (mit Sekunden) oder Fehler; ein Klick auf „Fehler“ zeigt die Meldung erneut. Max- und Min-Wert der Abweichung stehen fest im Farbbalken, ein Klick fährt die Ansicht zur Stelle. Prüfen → „Bericht kopieren“ legt einen Kurzbericht mit Scan, Bezugselementen, Körpern, Maßen, Abweichung und Max/Min-Stelle in die Zwischenablage.

### Zylinderkopf-Kanäle

Ein Klick in einen Ventilast eines Einlasskanals baut jetzt Hauptkanal, beide Äste und die Übergänge getrennt – ohne Versatz an der Gabelung. Am Testkopf sank die Abweichung im Hauptkanal von 0,84 auf 0,22 mm (RMS), die größte von 7,5 auf 1,4 mm.

## 1.3.289 – STL in CAD mit einem Klick, Smart-Auswahl, IGES-Export

### Automatisch umwandeln

Datei → „Automatisch umwandeln“ baut eine STL aus einem CAD-Programm als geschlossenen CAD-Körper neu auf: Ebenen, Zylinder, Kegel, Kugeln und Tori (Verrundungen) als exakte Flächen mit exakten Kanten; was keiner Grundfläche folgt, bleibt als Dreiecksfläche, der Körper ist immer geschlossen. Eine Umwandlungskarte färbt jede Fläche nach ihrer Art, „Vergleich“ zeigt Netz und CAD-Körper nebeneinander. Die Rechnung läuft im eigenen Kern-Prozess.

### Smart-Auswahl, IGES, PTX

Taste 5 oder Auswahl → „Smart“ wählt mit einem Klick die ganze Ebene, den Zylinder, Kegel, die Kugel oder den Torus und hält an Verrundungen an. Neu ist der Export als IGES 5.3 mit beschnittenen B-Spline-Flächen für ältere CAD- und CAM-Programme; PTX-Rasterscans werden direkt als Netz geladen.

### Kanäle, Aufräumen, Englisch

Zylinderkopf-Kanäle werden als glattes, fräsbares und nachträglich änderbares Modell gebaut (Formtreue, Glätte, Aufmaß, Stationen), Gabelungen als glatte Y-Form. Nach Befehlen bleiben keine Markierungen stehen, ein neues Teil startet in leerer Umgebung. Die englische Oberfläche ist vollständig übersetzt, auch Meldungen während der Arbeit und die Dateidialoge.

## 1.3.288 – Zylinderkopf-Kanäle, befristete Freischaltung, Tastenkürzel

### Zylinderkopf & Gussteile

Reiter Rohr → „Zylinderkopf & Kanäle …“ führt durch Ausrichten, Kanäle, Bohrungen, Ausschneiden und STEP-Export. „Kanal per Klick“ verfolgt Ein-/Auslass-, Wasser- und Ölkanäle von einem Klick auf die Innenwand in beide Richtungen und passt jeden Querschnitt einzeln an (D-, Oval-, Rundquerschnitt). Gabelungen werden erkannt; Hauptteil, Ventilkanäle und Übergang entstehen als einzelne Körper.

### Tastenkürzel, 3D-Maus, Freischaltung

Taste ? zeigt alle Kürzel (Ansichten, Messen, Schnitt, Abweichung, Skizzenwerkzeuge). Für die 3D-Maus gibt es „Zoomen mit Drücken/Ziehen“ und „Hoch/Runter umkehren“. Neben der Vollversion gibt es befristete Freischalt-Codes für ein Gerät.

### Korrekturen

Rohrbögen werden wieder als echtes Rohr gebaut, Außengewinde M3–M20 zuverlässig geschnitten, Bohrungen behalten beim Neuberechnen ihre Richtung. Der Mehrkern-CAD-Kern ist standardmäßig aus (Einstellungen → Leistung). Die Claude-Erweiterung lässt sich auch unter macOS und Linux installieren.

## 1.3.283 – Mehrkern-CAD-Kern, Rohr per Klick zuverlässiger

### Mehrkern-CAD-Kern, schnellere Symmetriesuche

Der CAD-Kern rechnet Boolesche Operationen (Vereinigen, Abziehen, Bohren, Gewinde) jetzt mit mehreren Prozessorkernen gleichzeitig – besonders spürbar bei Körpern mit vielen Flächen, etwa aus der automatischen Freiform. Der Mehrkern-Kern hat denselben Funktionsumfang wie der bisherige; startet er auf einem Rechner nicht, nimmt die App automatisch den bisherigen Kern. Die Statuszeile zeigt beim Laden „Mehrkern: n Threads“. Außerdem hängt die Symmetriesuche bei unsymmetrischen Teilen mit Millionen Dreiecken nicht mehr.

### Rohr per Klick: findet Rohre zuverlässiger

„Rohr per Klick“ und „Mittellinie per Klick“ finden das Rohr jetzt deutlich zuverlässiger: Die Richtung am Klickpunkt wird aus der Umgebung gemittelt statt aus einem einzelnen, oft verrauschten Dreieck; Scans mit nach innen zeigenden Normalen (z. B. gespiegelt exportierte STL-Dateien) werden erkannt und trotzdem verfolgt; zusätzlich schätzt die App Radius und Achse direkt aus der Krümmung um den Klickpunkt, auch wenn das Rohr nur halb gescannt ist. Große Schein-Kreise (etwa um ein ganzes Gehäuse) werden verworfen. Ein Klick in eine Bohrung verfolgt den Innendurchmesser.

### Automatische Konstruktion: feineres Netz für Guss- und Hybridteile

Guss- und Hybridteile mit vielen Details (z. B. Pumpengehäuse) bekommen bei der automatischen Konstruktion ein deutlich feineres Freiform-Netz, damit die Zieltoleranz eher erreicht wird.

## 1.3.282 – Hybride Konstruktion: Freiform + gefräste Features

„Hybrid konstruieren“ (Reiter Datei) baut Teile, die aus einem Freiform- oder Gusskörper mit gefrästen Features bestehen: Die Freiform wird als exakter Volumenkörper gebaut, danach werden die erkannten gefrästen Außen-Planflächen exakt plan geschnitten (ein Schnitt bleibt nur, wenn die Abweichung nicht schlechter wird) und die Bohrungen exakt geschnitten. Die Offline-KI erkennt hybride Teile als eigene Klasse (mit zusätzlichen Beispielteilen trainiert). „Automatisch konstruieren“ wählt den Weg selbst: reine Freiform → organisch, Freiform mit gefrästen Features → hybrid, Gussgehäuse mit vielen bearbeiteten Flächen und Bohrungen → parametrischer Guss-Weg.

## 1.3.281 – Organische Teile: eigenes Regelwerk und nachtrainierte KI

Die Offline-KI kennt jetzt die Teileklasse „organisch/Freiform“ (Griffe, Krümmer, Schalen, modellierte Formen) und wurde dafür mit zusätzlichen Beispielteilen nachtrainiert. „Organisch konstruieren“ (Reiter Datei, auch automatisch aus „Automatisch konstruieren“, wenn die KI ein organisches Teil erkennt) wertet den Scan aus – Anteil exakter Grundformen, ebene Stirnflächen, Symmetrie, offene Ränder, Bohrungen – und stellt die Freiform danach ein: Netzdichte aus der Fläche, Zieltoleranz 0,15 mm mit automatischem Verdichten, Grundformen und Stirnflächen exakt, symmetrisches Netz, große zusammengefasste Flächen (damit Bohren und Boolesch später schnell bleiben). Danach wird exaktes CAD gebaut, erkannte Bohrungen werden exakt nachgeschnitten und die Abweichung gemeldet. Die angewandten Regeln erscheinen im Assistenten.

## 1.3.280 – Flächen: Nähte, Übergang am Scan, Füllfläche, gezielt verfeinern, Spiegeln

„Alle Nähte angleichen“ findet zwischen den angehakten NURBS-Flächen alle aneinanderstoßenden Ränder und gleicht sie in einem Schritt tangenten- oder krümmungsstetig an (Rechtsklick: G2). „Übergang am Scan“ legt eine Übergangsfläche zwischen zwei Flächen und passt ihr Inneres an den Scan an, ohne die Stetigkeit an den Rändern zu verlieren – der Radius wird dabei vom Scan gemessen und angezeigt, auch wenn er sich verändert. „Füllfläche“ schließt ein Loch zwischen drei bis sechs Flächenrändern, etwa die Ecke, an der drei Verrundungen zusammenlaufen, glatt an die Nachbarn. „Gezielt verfeinern“ fügt nur dort Kontrollpunkte ein, wo die Fläche die Zieltoleranz überschreitet, und lässt die Ränder in Ruhe. „Spiegeln (glatte Naht)“ legt den Rand an der Symmetrieebene exakt in die Ebene, richtet die Fläche dort senkrecht aus und spiegelt sie – die Mittelnaht ist ohne Knick. Anschließend macht „Flächen verbinden“ daraus einen geschlossenen Körper.

## 1.3.279 – NURBS: randgetreu, Flächentyp erkennen, Glätte-Regler

NURBS-Flächen aus einer Scan-Auswahl folgen jetzt standardmäßig dem Rand der Auswahl („Form: randgetreu“): Das Kontrollnetz wird als vierseitiger Patch zwischen die Randkurven gespannt, der Rand liegt genau auf dem Scan, nur das Innere wird gefittet – keine Überstände und keine Wellen an den Rändern mehr. „Flächentyp erkennen“ prüft vorher, ob die Auswahl eigentlich eine Ebene, ein Zylinder, Kegel oder eine Kugel ist (dann exakte Grundform) oder eine Extrusionsfläche (dann einfache NURBS mit wenigen Kontrollpunkten); nur echte Freiform wird frei gefittet. Mit dem Regler „Glätte“ stellt man die gewählte Fläche live zwischen genau und glatt ein – Abweichung und Biegeenergie erscheinen sofort, bei eingeschalteter Krümmungsanalyse auch die Farben.

## 1.3.278 – Skizze: Mehrfachschnitt, Element an Scan anpassen, Konstruktionsabsicht prüfen

Im Skizzenfenster mittelt „Mehrfachschnitt“ sieben parallele Schnitte zu einer rauscharmen Kontur, bevor gefittet wird, und meldet, ob das Profil über die Tiefe gleich bleibt (sonst nicht einfach extrudieren); Rechtsklick holt den Einzelschnitt zurück. „An Scan anpassen“ legt die gewählte Linie, den Bogen oder Kreis genau auf die Scan-Kontur – verbundene Nachbarn bleiben verbunden – und zeigt die Abweichung. „Absicht prüfen …“ listet erkannte Konstruktionsabsichten (waagrecht/senkrecht, gleich lang, konzentrisch, gleicher Radius, gerundete Maße) mit ihrer Abweichung zum Abhaken; übernommen wird nur, was angehakt ist.

## 1.3.277 – Update-Hinweis, Schrauben und Muttern erkennen

3DSRE prüft beim Start (höchstens alle 6 Stunden) auf GitHub, ob es eine neuere Version gibt, und zeigt dann unten rechts einen Hinweis mit Download-Link; „Nach Updates suchen“ im Reiter Datei prüft sofort. Neu bei Erkennen: „Schraube/Mutter“ vermisst Sechskantschrauben und -muttern (Schlüsselweite, Kopfhöhe, Schaft, Länge), ordnet ISO 4017 bzw. ISO 4032 (M3–M30) zu und baut das Normteil vereinfacht nach.

## 1.3.276 – Kugellager, Scan-Qualität, Rohr-Biegetabelle

„Kugellager“ misst Innen-Ø, Außen-Ø und Breite, ordnet die Normgröße nach DIN 625 zu (z. B. 6204) und baut den Ring. „Scan-Qualität“ bewertet den Scan vor dem Modellieren: Punktabstand, Rauschen, empfohlene Toleranz, offene Ränder und Netzfehler – die KI nutzt die empfohlene Toleranz als Ziel. „Biegetabelle“ erzeugt aus der Rohr-Mittellinie die LRA-Tabelle für CNC-Biegemaschinen (gerade Länge, Drehung, Biegewinkel) und die gestreckte Länge.

## 1.3.275 – Werkzeug-Paket: Zahnrad, Keilwelle, Feder, Scan trennen, Rohteil, Trennebene, Wände verstärken, Verschleiß, Rundlauf, Toleranzkette, Maß-Assistent

Im Reiter Analyse gibt es drei neue Gruppen. Erkennen & Nachbauen: „Zahnrad“ vermisst Zähnezahl, Modul (auf Normmodul gerundet), Kopf-/Fußkreis, Breite und Bohrung und baut ein exaktes Evolventen-Zahnrad; „Keilwelle“ bestimmt Keilzahl und Durchmesser mit DIN-ISO-14-Größe bzw. DIN-5480-Näherung; „Feder“ misst Draht, Windung, Steigung und Windungszahl und baut die Feder; „Scan trennen“ zerlegt einen Scan mit mehreren Teilen. Fertigung: „Rohteil“ legt das Fertigteil mit Aufmaß rundum an, „Trennebene“ sucht die Entformrichtung mit den wenigsten Hinterschnitten, „Wände verstärken“ bringt dünne Wände des Netzes auf eine Mindeststärke. Prüfen: „Verschleiß“ zeigt fehlendes Material gegenüber dem CAD-Neuzustand mit Volumen und tiefsten Zonen, „Rundlauf“ misst Rund- und Planlauf zur Wellenachse, „Toleranzkette“ rechnet Worst Case und statistisch, der „Maß-Assistent“ schlägt nach zwei Klicks passende Maße vor und übernimmt sie in den Prüfplan. Zahnrad, Keilwelle und Feder erwarten ein achsparallel ausgerichtetes Teil.

## 1.3.274 – Verlauf nach Inventor, Live-Abweichung überall, Punktwolken aus Laserscannern

Der Konstruktionsverlauf lässt sich jetzt auch als Inventor-iLogic-Regel übergeben (Datei → „Inventor (Verlauf)“): Skizzen, Extrusionen, Rotationen, Boolesch und achsparallele Bohrungen werden in Inventor nachgebaut, Verrundungen/Fasen setzt man dort an den Kanten. „Live-Abweichung“ ist jetzt im Reiter Ansicht für alle Körper schaltbar: Nach jeder Änderung – auch beim Ziehen eines Maßes – rechnet die App die Abweichung neu und zeigt unten links „x % in ±Toleranz“ und den RMS-Wert. Neu lesbar sind Laserscanner-Punktwolken im PTX-Format (mehrere Scans samt Transformation), Punktlisten als CSV und Netze im OFF-Format.

## 1.3.273 – Prüfplan automatisch, Lochkreis-Mitte im Muster-Dialog

Im Prüfplan legt „Merkmale automatisch“ aus den erkannten Grundformen die Prüfmerkmale an: den Durchmesser jedes Zylinders und den Abstand paralleler Gegenflächen – mit gerundetem Sollwert, Toleranz nach ISO 2768 und sofort gemessenem Istwert. Zusammen mit „EMPB (VDA 2)“ entsteht so in wenigen Klicks ein Erstmusterprüfbericht. Im Muster-Dialog gibt es für Kreismuster das Feld „Mitte“, damit ein Lochkreis um einen beliebigen Punkt angelegt werden kann.

## 1.3.272 – Grafikkarte, lernende KI, Erstmusterprüfbericht

Die Abweichung Scan ↔ CAD wird jetzt auf der Grafikkarte (WebGPU) berechnet, sofern vorhanden – bei großen Scans ein Vielfaches schneller. Die App prüft das Ergebnis stichprobenartig gegen die CPU und schaltet die Grafikkarte bei Abweichung ab (Reiter Ansicht: „Grafikkarte nutzen“). Im Fenster „KI verbessern“ lernt die Offline-KI Korrekturen jetzt direkt auf diesem Rechner („Korrekturen lernen“): ähnliche Flächen werden künftig so benannt, auch der Teiletyp lässt sich korrigieren. Neu im Prüfplan: „EMPB (VDA 2)“ und „PPAP“ erzeugen einen Erstmusterprüfbericht mit Deckblatt, Ballon-Nummern im 3D-Bild und Maßprüfung (Soll, OT, UT, Ist, Bewertung) – die Kopffelder sind im Bericht direkt ausfüllbar, Druck als PDF.

## 1.3.271 – Autopilot-Bericht, gemerkte Abläufe, Lochkreis um beliebige Mitte

Nach dem Autopiloten erscheint in der Autopilot-Leiste der Knopf „Bericht“: ein Vorher-Nachher-Bericht mit Ergebnis in Toleranz, Abweichung, Bildern vorher und nachher, Verlauf der Prüfrunden, Aufbau, Arbeitsschritten und Vollständigkeits-Prüfung – als HTML, über Drucken als PDF zu sichern. Erreicht der Autopilot sein Ziel, merkt sich die App den Ablauf je Teiletyp und gibt ihn beim nächsten ähnlichen Teil als Vorlage mit. Kreismuster können jetzt um eine beliebige Mitte und Achse drehen – so lässt sich ein erkannter Lochkreis als ein parametrisches Muster anlegen statt als Einzelbohrungen. Die Abweichungsfarben in der Schnitt-Skizze gibt es bereits (Häkchen „Abweichung“ im Skizzenfenster).

## 1.3.270 – Boolesch sofort, exakt im Hintergrund

Schwere Boolesche Operationen – an Freiform-, NURBS- oder Körpern mit mehr als 150 Flächen, etwa Bohrungen und Schnitte an einer umgewandelten Auto-Freiform – erscheinen jetzt sofort als Netz-Vorschau. Das exakte Ergebnis rechnet die App nach, sobald Sie kurz nichts tun; die Statuszeile meldet „exakt nachgerechnet“. Brauchen Export, Kanten oder Verrunden das exakte Ergebnis vorher, wird es dann sofort gerechnet. Abschaltbar im Reiter Ansicht („Boolesch sofort“).

## 1.3.269 – Explosionsansicht, flüssiges Drehen großer Scans, Gewinde-Beschriftung

Im Reiter Ansicht zieht „Explosionsansicht“ alle sichtbaren Körper mit einem Schieberegler vom gemeinsamen Mittelpunkt auseinander – nur zur Darstellung, jede Bearbeitung setzt sie automatisch zurück. Große Scans (über 1,2 Mio. Dreiecke) werden beim Drehen und Zoomen vereinfacht gezeigt und im Stand wieder voll (abschaltbar). Gewinde tragen im 3D ein Etikett mit Größe und Steigung. Im Rechtsklick-Menü auf einem Körper gibt es jetzt „Krümmung anzeigen“, „Kollision prüfen“ und „Analyse-Farben aus“. Der doppelte Zebra-Modus im Reiter Flächen ist entfernt – Zebra liegt im Reiter Analyse.

## 1.3.268 – Kollisionsprüfung, schnellerer erster Schnitt

Neu im Reiter Analyse: „Kollision“ prüft alle sichtbaren Körper paarweise – bei Überschneidung mit Eindringtiefe (eingedrungene Bereiche rot), sonst mit dem kleinsten Abstand und einer Messlinie. Mit „Mindestabstand“ werden auch Paare gemeldet, die enger als gefordert stehen (z. B. Spalt zwischen Deckel und Gehäuse). Außerdem lädt die App den CAD-Rechenkern nach dem Start im Leerlauf vor, sodass die erste Boolesche Operation nicht mehr auf das Laden wartet.

## 1.3.267 – Weniger, größere Flächen für schnelleres Bohren an Freiform-CAD

Beim Umwandeln einer automatischen Freiform in CAD gibt es die Auswahl „Flächengröße“: „groß“ und „sehr groß“ fassen mehr Vierecke zu einer B-Spline-Fläche zusammen. Die Form bleibt gleich, aber der CAD-Körper hat deutlich weniger Flächen – Bohren, Gewinde und Boolesche Operationen daran gehen entsprechend schneller.

## 1.3.266 – Radien- und Bohrungserkennung auf mehreren Kernen

Die Krümmungsberechnung für „Grundformen erkennen“ und die Radien-/Bohrungserkennung – bei großen Scans der aufwendigste Teil – wird jetzt auf die vorhandenen Prozessorkerne verteilt (bis zu 8, ab 150 000 Dreiecken). Zusammen mit der parallelen Abweichungsberechnung und dem zweiten CAD-Rechenkern nutzt 3DSRE damit mehrere Kerne, wo die Rechnung es zulässt; ohne Worker-Unterstützung rechnet die App wie bisher auf einem Kern.

## 1.3.265 – Gewinde an Freiform-Körpern schneller, zweiter Rechenkern

Gewindebohrungen in Freiform- oder Vielflächen-Körpern: Kernbohrung und Gewinderillen werden vorab als kleines Werkzeug zusammengesetzt und mit einem einzigen Schnitt abgezogen; das Gewinde beginnt knapp unter der Eintrittsfläche (wie ein Gewindeauslauf), damit die Gewindewendel nur die Bohrungswand schneidet. Vorher waren es drei komplette Boolesche Operationen und fünf Volumenberechnungen am ganzen Körper. Klappt der schnelle Weg nicht, rechnet die App wie bisher. Außerdem startet bei großen Booleschen Operationen ein zweiter Rechenkern, der gleichzeitig die Variante mit Toleranz rechnet – scheitert der normale Weg, liegt die Alternative sofort bereit statt nacheinander probiert zu werden.

## 1.3.264 – Neue NURBS-Werkzeuge: Glätten mit Toleranz, Isolinien, Zebra und Krümmung

„Glätten (Toleranz)“ strakt eine NURBS-Fläche aus: Das Kontrollnetz wird schrittweise geglättet, ohne dass die Fläche schrumpft, und nur so weit, wie 95 % der Fläche innerhalb der Zieltoleranz am Scan bleiben (ohne Eingabe: 1,25 × die aktuelle Abweichung). Die Ränder bleiben fest, damit Anschlüsse erhalten bleiben. „Isolinien“ legt je drei U- und V-Linien der Fläche als 3D-Kurven an – als Leitkurven für Sweep, Loft oder Flächennetz. Unter „Analyse“ lassen sich Zebrastreifen (Übergangsgüte, Knicke) und eine Krümmungskarte (rot gewölbt, blau hohl, grün eben – Beulen werden sichtbar) einblenden; „aus“ stellt die normale Darstellung wieder her.

## 1.3.263 – Schneller bohren und schneiden an Freiform-Körpern

Bohrungen, Gewinde und Boolesche Operationen an CAD-Körpern aus der automatischen Freiform (hunderte B-Spline-Flächen) laufen deutlich schneller: Bei solchen Körpern entfallen der zusätzliche Kleben-Durchlauf, das nachträgliche Zusammenfassen von Flächen und der Volumenvergleich mit der Anzeige, der oft bis zu drei zusätzliche komplette Durchläufe auslöste; die Schnittsuche nutzt orientierte Begrenzungsquader. Ist der native 64-Bit-Kern installiert, rechnen sehr große Freiform-Körper (über 400 Flächen) zuerst dort auf mehreren Prozessorkernen.

## 1.3.262 – NURBS: Zieltoleranz und Übergangs-Check

NURBS-Flächen aus einer Scan-Auswahl können jetzt auf eine Zieltoleranz hin eingefügt werden (Feld „Zieltoleranz“ im Reiter Flächen): Die Zahl der Kontrollpunkte steigt, bis 95 % der ausgewählten Scanpunkte innerhalb liegen; die genaueste Fläche bleibt. Neu ist außerdem „Übergänge prüfen“: Für alle sichtbaren Flächen zeigt es, ob benachbarte Flächen einen Spalt haben, nur aneinanderstoßen (Knick) oder tangential ineinander übergehen, dazu freie Ränder und den Abstand zum Scan – mit Hinweis, welches Werkzeug den Übergang repariert.

## 1.3.261 – Zieltoleranz im Freiform-Dialog, Claude-Erweiterung aktuell

Im Dialog „Automatische Freiform“ gibt es das Feld „Zieltoleranz mm“: Ist es größer als 0, rechnet die Freiform bis zu zwei weitere Durchgänge mit mehr Vierecken, bis 95 % der Scanpunkte innerhalb liegen; das genauere Ergebnis bleibt, und die Ergebniszeile zeigt, ob das Ziel erreicht ist. Die Claude-Erweiterung (3DSRE.mcpb) enthält jetzt alle Werkzeuge der App und wird mit jeder Version neu gebaut.

## 1.3.260 – Organische Formen mit Zieltoleranz

Die automatische Freiform kann jetzt auf eine Zieltoleranz hin rechnen: Liegen zu viele Scanpunkte außerhalb, folgen bis zu zwei weitere Durchgänge mit mehr Vierecken, und das bessere Ergebnis bleibt. Das Ergebnis meldet, wie weit 95 % der Scanpunkte von der Fläche entfernt sind und ob die Toleranz erreicht ist. Die KI nutzt das bei organischen Formen (Griffe, Figuren, Karosserieteile) statt die Viereckzahl zu raten.

## 1.3.259 – Offene Flächen-Scans parametrisch

Neu für Scans, die nur die Außenhaut zeigen (Kappen, Schalen, Abdeckungen): Die KI-Werkzeuge erkennen am offenen Rand die Schnittebene und kreisförmige Aussparungen (Radius, Achse, Tiefe) und bauen daraus Ebene und Zylinder als verknüpfte Bezugselemente – der Körper wird beschnitten und die Aussparungen abgezogen. Danach Schale mit Wandstärke. Außerdem lassen sich Kugeln, Zylinder, Kegel und Ebenen jetzt direkt über Maße anlegen.

## 1.3.258 – Prägen in einem Schritt, Flächen nach KI-Klasse auswählen

Prägen/Gravieren auf Wellen: alle Buchstaben werden jetzt in einer einzigen Booleschen Operation mit dem Körper vereinigt statt einzeln nacheinander – bei „3DSRE“ ein Durchgang statt fünf; der Volumen-Check und der Einzel-Rückfall bleiben als Sicherung. Flächen → Grundformen mit „Nach KI-Klasse einfärben“: In der Legende eine Klasse anklicken wählt alle Scan-Flächen dieser Art aus (z. B. alle Bohrungen oder alle Verrundungen), mit Strg/Shift zur Auswahl hinzufügen – danach direkt glätten, als Freiform aufbauen, ausschneiden usw.

## 1.3.257 – Abweichung auf allen Prozessorkernen

Die Abweichungsberechnung Scan ↔ CAD (Farbkarte, Autopilot-Prüfung, „Was jetzt?“, Claude-Werkzeuge) rechnet jetzt parallel auf allen Prozessorkernen (Kerne − 1, bis 16) statt auf einem. Bei großen Scans ist sie dadurch um ein Vielfaches schneller; die Statuszeile zeigt, auf wie vielen Kernen gerechnet wird. Klappt das Parallelrechnen auf einem Rechner nicht, rechnet 3DSRE wie bisher auf einem Kern.

## 1.3.256 – Neue Nachbau-Strategie in 3 Stufen: parametrisch → NURBS abziehen → Freiform

Die KI (Claude, Autopilot, „Automatisch konstruieren“) baut jetzt verbindlich in dieser Reihenfolge nach: Stufe 1 parametrisch nach Skizze (Absätze/Profile → Extrudieren/Drehen, Bohrungen, Taschen, Verrundungen). Stufe 2 nur wo Freiformen das verhindern: NURBS-Flächen aus dem Scan erzeugen und vom CAD abziehen, der Rest bleibt parametrisch. Stufe 3 erst, wenn das Teil praktisch ganz Freiform ist: Auto-Freiform als Volumenkörper, dann Bohrungen schneiden und die ebenen Flächen exakt abschneiden, damit sie im CAD nachgezeichnet werden können. Dazu Grundsätze aus der Reverse-Engineering-Praxis: 3-2-1-Ausrichtung an Funktionsflächen, analytische Flächen vor Freiform, Konstruktionsabsicht (Nennmaße, Normbohrungen, Symmetrie, gemeinsame Achsen), Freiform-Grenzen an echten Übergängen, Prüfreihenfolge Funktionsflächen → Übergänge → Freiform, und je Teiletyp (Drehteil, prismatisch, Blech, Guss) der passende Weg.

## 1.3.255 – Startfehler von 1.3.254 behoben, Bohrungen mit Normbezug

1.3.254 startete nicht („3DSRE konnte nicht vollständig starten“) – ein neues Werkzeug wurde zu früh angemeldet. Behoben; lokale Daten muss niemand löschen. Neu: Erkannte Bohrungen tragen gleich ihren Normbezug im Namen (z. B. „Kernloch M8“, „Durchgangsloch M6 mittel“), auch in „Vollständig?“ und im Flächen-Inventar für Claude. Vorbereitung für die nächste KI-Version: die Erkennung misst jetzt auch, welche Flächen aneinandergrenzen.

## 1.3.254 – Neu: „Außen glätten, Passung behalten“

Scan → Netz → „Außen glätten, Passung behalten“: glättet die Außenhaut eines Scans (Wellen, Rauschen, Riefen), während alles, was die Passung bestimmt, exakt wie gescannt bleibt. Die Offline-KI erkennt Bohrungen, Öffnungen, Lippen, Taschen, Stufen und Nuten und schützt sie, auf Wunsch auch Zapfen, Rippen und die ganze Innenseite; zum geschützten Bereich hin wird weich ausgeblendet. „Schutz anzeigen“ färbt den geschützten Bereich blau. Danach ist die Außenhaut ausgewählt – „Außenhaut → Freiform (CAD)“ baut sie als Freiform-Fläche auf, die Passungs-Features modelliert man parametrisch dazu. Auch für Claude als Werkzeug smooth_keep_fit.

## 1.3.253 – Neues Werkzeug „Vollständig?“: was fehlt noch im Modell? KI mit 727 Teilen

Prüfen → Soll-Ist-Vergleich → „Vollständig?“ legt jede von der Offline-KI erkannte Scan-Fläche (Bohrung, Querbohrung, Ringnut, Fase, Zapfen, Tasche, Rippe, Schlüsselfläche, Verrundung …) neben die sichtbaren CAD-Körper und listet im Claude-Fenster, was im Modell noch fehlt oder falsch sitzt – mit Ø, Abweichung und „zeigen“; fehlende Bohrungen lassen sich per Klick übernehmen (alle Bohrungen dieses Durchmessers aus dem Scan). Auch unter „Was jetzt?“. Der Autopilot meldet Claude nach jeder Runde die fehlenden Features, Claude hat dafür das Werkzeug feature_check. Offline-KI weiter trainiert: 727 Teile (mehr Gussgehäuse, Gussteile mit bearbeiteten Flächen, Bleche, Wellen mit Nuten), Flächen 91 %, Teiletyp 97,5 %, Guss 95 %.

## 1.3.252 – KI: realistische Gussgehäuse gelernt, Erkennung auch bei schräg liegendem Scan

Die Offline-KI hat zusätzlich an Gussgehäusen (wie Getriebegehäuse: dicke Wände mit Hohlkehlen, bearbeitete Teilfuge und Bodenfläche, Lageraugen mit Bohrungen, Rippen, Schraubdome) und an Gussteilen mit bearbeiteten Flächen gelernt (605 Teile, Flächen 91 %, Teiletyp 97 %). Liegt ein Scan schräg im Raum, rechnet die Flächen- und Teiletyp-Erkennung jetzt im Ausrichtungsrahmen des Teils – der Scan selbst bleibt unverändert; vorher war die KI bei unausgerichteten Scans unsicher.

## 1.3.251 – KI an echten Scans geprüft, Ringnut-Regel, schnellere Rundungs-Erkennung, robusterer Autopilot

An echten Scans (Krümmer, Felgenhälfte, Getriebegehäuse) getestet: Flächenklassen passen jetzt zum Teiletyp – Blech-Klassen (Blechfläche, Biegung) nur noch bei Blechteilen, Drehteil-Klassen (Schlüsselfläche, Ringnut, Stirnfläche) gedämpft, wenn das Teil kein Drehteil ist; vorher hießen große Teilzylinder im Getriebegehäuse „Biegung“. Ist der Teiletyp unsicher, rät die Statuszeile, den Scan auszurichten und neu zu erkennen. Ringnuten: zusätzliche Geometrie-Regel – ein schmaler, flacher Zylinder zwischen zwei größeren auf derselben Achse ist ein Einstich (der Einstich der Demo-Welle wird jetzt erkannt). Rundungen und Bohrungen: Doppelfunde aus beiden Suchdurchgängen werden nicht mehr ein zweites Mal nachgemessen – der langsamste Schritt der Erkennung bei großen Scans. Autopilot: hört nach 3 Runden ohne Fortschritt und nach einem einstellbaren Zeitlimit (Standard 30 min) auf, kehrt am Ende automatisch zum besten Stand zurück, wenn der letzte schlechter war, meldet Claude ein Werkzeug, das 3× mit derselben Meldung scheitert, und gibt nach je 40 Werkzeugaufrufen einen Zwischenstand.

## 1.3.250 – Prägen/Gravieren repariert, KI genauer: Nuten, Schlüsselflächen, Rippen, Einfärben nach KI-Klasse

Aufwickeln (Prägen/Gravieren) auf Wellen: Es fehlen keine Buchstaben mehr (bei „3DSRE“ fehlte das E). Ursache war, dass die aus dem Scan gefittete Achse um Hundertstel neben der exakten Körperachse lag – solche fast gleichen Zylinder ließen die Vereinigung einzelner Konturen still scheitern. Die Achse wird jetzt auf die Körperachse gelegt, jede Kontur einzeln vereinigt und am Volumen geprüft; was sich trotzdem nicht verschmelzen lässt, bleibt als eigener Teilkörper erhalten und wird gemeldet. Schrift auf einem anderen Durchmesser als dem abgewickelten (abgesetzte Wellen) wird nicht mehr gestreckt oder gestaucht: jede Kontur liegt auf dem dort gemessenen Radius, Wörter behalten Buchstabengröße und Abstand. Offline-KI mit 150 weiteren gezielten Teilen nachtrainiert (547 Teile): Ringnut 52 % statt 18 %, Schlüsselfläche 62 % statt 36 %, Rippe 75 % statt 63 %; Teiletyp 99 %. Neu: Flächen → Grundformen → „Nach KI-Klasse einfärben“ färbt den Scan nach Flächenart mit Legende. „Automatisch konstruieren“ nutzt bei sicherem KI-Teiletyp den passenden Weg (z. B. Flansch als Drehteil). Für Claude: neues Werkzeug face_inventory (alle KI-Flächen mit Ort und Maß als Checkliste).

## 1.3.249 – KI ausgebaut: Autopilot, „Was jetzt?“, „Warum?“, genauere Flächenerkennung, Teiletyp

Autopilot (Claude-Fenster → „Autopilot“): Claude baut das Teil selbst; nach jeder Runde misst 3DSRE die Abweichung zum Scan und schickt Claude die größten Fehlerzonen, bis das Ziel erreicht ist (Toleranz, Ziel-% und Rundenzahl einstellbar, Fortschrittskurve, bester Stand als Checkpoint „autopilot-best“; braucht einen API-Schlüssel). Ohne Schlüssel: „Was jetzt?“ schlägt die nächsten Schritte passend zum Stand vor und führt sie per Klick aus; Programmfragen werden offline aus Hilfe und Anleitungen beantwortet, einfache Fragen zum Teil (Bohrungen, Maße, Volumen, Teiletyp) direkt. „Warum?“ neben Meldungen in der Statuszeile erklärt die Meldung und zeigt den Ausweg. Die Offline-Flächenerkennung wurde an 398 erzeugten Teilen mit exakt bekannten Flächen neu trainiert: 91 % Treffer statt vorher 59 % auf denselben Klassen; neue Klassen Fase, Ringnut, Rippe, Stirnfläche, Freiformfläche, Blechfläche und Biegung; auch große Scans (Arbeitskopie) werden jetzt richtig ausgewertet. Neu: Teiletyp-Erkennung (Drehteil, prismatisch, Gehäuse, Guss/Freiform, Blech, 99 % an Testteilen) – erscheint nach „Flächen erkennen“ in der Statuszeile und steuert Autopilot, „Was jetzt?“ und classify_part.

## 1.3.248 – Oberfläche geprüft: englische Texte, Esc schließt alle Fenster

Über 100 fehlende englische Texte ergänzt (Menüband, Optionen, Tooltips, Strömung, Zeichnung, Einstellungen). Beim Umschalten der Sprache werden jetzt auch die Optionen-Fenster des Menübands, der Ansichtswürfel, Maßtabelle und Genauigkeitstabelle mit übersetzt. Esc schließt auch „Scan vorbereiten“, „Stapelverarbeitung“, Maßtabelle und Genauigkeitstabelle. Stapelverarbeitung: Knopf „Scans wählen …“ statt des unformatierten Dateifelds.

## 1.3.247 – Weitere Befehle geführt: Loft zwischen Körpern, Kanten verlängern, An Scan anpassen, Ausrichten auf Referenz

Loft zwischen Körpern: Befehl öffnen, Fläche am ersten Körper (blau) und am zweiten Körper (orange) anklicken, Übergang wählen, OK – „Profil A/B“ vorher festlegen ist nicht mehr nötig. Kanten verlängern: Fläche anklicken, Randkanten anklicken, Länge, OK. „An Scan anpassen“, „Fläche ersetzen“ und „Radius am Körper“ zeigen ihre Schritte und die Gestaltungsregeln im Befehlsfenster; Abbrechen beendet den Klickmodus. „Grob (PCA)“ und „Best-Fit“ führen zuerst durch das Laden der Referenz.

## 1.3.246 – Geführte Befehle, Schale ohne Hänger, Rundungen als Bögen in der Skizze

Befehle, die vorher „Erst … wählen“ meldeten oder sofort losrechneten, öffnen jetzt ein Befehlsfenster mit nummerierten Schritten: was gewählt werden muss (Bereich auf dem Scan mit Pinsel/Fläche bis Kante/Segment, Elemente, Körper, Skizze, 3D-Kurve, Abweichung), darunter die Werte, dann OK. Erledigte Schritte bekommen einen grünen Haken, Elemente und Körper lassen sich direkt im 3D anklicken. Schale: nach dem Anklicken einer Fläche dreht sich das Teil beim Bewegen der Maus nicht mehr weiter, die Vorschau beim Überfahren ist schneller. Skizze auf einem verrundeten Körper: Rundungen kommen als ein Bogen statt als Dutzende kurzer Linien in die Skizze (auch beim Projizieren) – Extrusionen bekommen dadurch saubere Flächen.

## 1.3.245 – Text in der Skizze, Aufrollen mit direktem Skizzieren, Schale in einem Befehl

Skizze → Erstellen → „Text“ setzt Schrift als geschlossene Konturen (jede installierte Schrift, Höhe der Großbuchstaben, Winkel, fett) – zum Prägen, Gravieren oder Extrudieren. Nach „Aufrollen“ ist das Skizzenfenster gleich auf der Abwicklung offen; oben „Fertig → Aufwickeln“ nimmt die Skizze mit und öffnet Prägen/Gravieren mit vorgewählter Skizze und passendem Körper. Der Radius für die Prägung wird dort gemessen, wo der Text sitzt (bei abgesetzten Wellen verschwand sie vorher im Körper). Schale: Befehl öffnen, die Fläche(n) anklicken, die offen bleiben sollen (tangentiale Nachbarn gehen mit, Auswahl wird blau angezeigt) oder nur den Körper, Wandstärke eintippen, Enter – ohne vorheriges „Kanten wählen“.

## 1.3.244 – Maßtabelle und Genauigkeit auf Englisch

In der englischen Oberfläche zeigen Maßtabelle und „Genauigkeit je Schritt“ jetzt englische Bezeichnungen (Sketch, Length, Distance, Chamfer, Angle) und übersetzte Schrittnamen statt „Skizze“, „Länge 1“ oder „Grundkörper“. Die Kurzbeschreibung unter jedem Reiter wechselt beim Umstellen der Sprache sofort mit, statt halb übersetzt stehen zu bleiben.

## 1.3.243 – Alle Video-Tutorials neu, Flächen ziehen an verrundeten Körpern

Alle 35 Video-Tutorials sind mit der aktuellen Oberfläche neu aufgenommen – vom Ausrichten über Skizze, Extrudieren und Verrunden bis Freiform, NURBS, Mehrere Scans und Automatisch konstruieren. Behoben: Seitenflächen eines Körpers mit verrundeten Kanten ließen sich nicht ziehen, versetzen oder an den Scan anpassen (die Rundungen wurden zur Fläche gezählt). Jetzt wird die ebene Fläche erkannt, und die Regeln „koplanar“ und „symmetrisch“ nehmen auch hier die passenden Flächen mit.

## 1.3.242 – Große Projekte laden schneller, Symmetrisieren und Nuten als Knöpfe

Beim Öffnen einer Projektdatei wird der gespeicherte Scan nicht mehr neu aufbereitet (kein erneutes Verschmelzen und Kopieren), Null-Flächen werden deutlich schneller aussortiert und gepackte Dateien beim Lesen entpackt – große Projekte hängen dadurch nicht mehr lange bei „Bereite Netz vor …“ und brauchen weniger Speicher. Die Erkennung von Ebenen, Zylindern und Kugeln merkt sich ihr Ergebnis: wiederholte Aufrufe am selben Scan sind etwa zehnmal schneller. Neu als Knöpfe: „Symmetrisieren“ (Reiter Scan, neben „Scan vorbereiten“) und „Nuten aus Scan“ (neben „Radius am Körper“).

## 1.3.241 – Kern schneller und robuster, nativer Kern über FreeCAD

Mehrere Bohrungen werden in einem Rechengang abgezogen statt nacheinander (50 Bohrungen: 0,27 s statt 1,7 s). Scheitert eine Boolesche Operation, heilt ein Rettungsweg die Eingangskörper im vollen Kern und rechnet mit steigender Toleranz neu. Ist FreeCAD installiert, rechnet 3DSRE große Boolesche Operationen dort – OpenCascade als 64-Bit-Programm, schneller und ohne 2-GB-Grenze; bei Fehlern automatisch zurück auf den eingebauten Kern (Einstellungen → CAD-Kern). Verrunden zweier Linien per Mausklick funktioniert jetzt auch ohne gemeinsamen Eckpunkt.

## 1.3.240 – Verlauf an FreeCAD, Fusion 360 und SolidWorks übergeben

Reiter Datei → Exportieren: „FreeCAD (Verlauf)“, „Fusion 360 (Verlauf)“ und „SolidWorks (Verlauf)“ speichern ein Skript bzw. Makro, das den Verlauf im jeweiligen Programm parametrisch nachbaut – Skizzen mit Maßen und Bedingungen, Extrusionen, Rotationen, Vereinigen/Abziehen, Bohrungen, Verrundungen und Fasen. Freiformen und Direktbearbeitungen kommen bei FreeCAD und Fusion als exakter Körper mit; SolidWorks meldet dann, dass STEP genutzt werden soll. FreeCAD: Makro → Makros … → Ausführen. Fusion 360: Hilfsprogramme → Skripte und Zusatzmodule. SolidWorks: Extras → Makro → Neu, Inhalt einfügen, ausführen.

## 1.3.240 – Scan vorbereiten, symmetrisieren, Genauigkeit je Schritt, Stapelverarbeitung, Leitkurven

„Scan vorbereiten“ (Reiter Datei/Scan) prüft und repariert den Scan, entfernt Kleinteile, schließt kleine Löcher, dünnt große Scans aus, richtet aus und erkennt Bereiche und Symmetrie in einem Ablauf. „Scan symmetrisieren“ (Claude: symmetrize_scan) spiegelt die bessere Scanhälfte. Im Verlauf zeigt „Genauigkeit“ für jeden Konstruktionsschritt, wie gut er zum Scan passt – schlechtester zuerst, mit Hinweis „CAD zu groß/zu klein“. „Stapel“ wendet ein aufgezeichnetes Makro auf viele Scans an und speichert je Scan STEP bzw. den Verlauf plus einen CSV-Bericht. Auto-Freiform: 3D-Kurven können als Leitkanten dienen, die nicht verschliffen werden.

## 1.3.239 – Nur noch ein Kontextmenü, Oberfläche aufgeräumt

Rechtsklick im 3D öffnete zwei Menüs übereinander – jetzt gibt es ein gemeinsames Menü (Fläche ziehen/versetzen, An Scan anpassen, Radius messen, Skizze bzw. Schnittskizze auf der Fläche, Eigenschaften, Umbenennen, Ausblenden, Löschen, Notiz). Ein Rechtsklick schließt alle offenen Menüs und Ausklapper, bevor ein neues aufgeht. Die Arbeitsschritt-Reiter passen auch in schmale Fenster („Zeichnung“ war abgeschnitten), die Startseite liegt nicht mehr unter der Ansichtsleiste, lange Beschriftungen in den Zeichnungs-Eigenschaften laufen nicht mehr ins Eingabefeld.

## 1.3.238 – Verrunden zwischen zwei Linien

Im Werkzeug „Verrunden“ kann man jetzt nacheinander zwei Linien anklicken – auch wenn sie keinen gemeinsamen Eckpunkt haben (T-Stoß, Lücke, Überstand). Die Linien werden bis zum Schnittpunkt verlängert bzw. gekürzt und mit dem Radius verrundet; je Linie bleibt die angeklickte Seite stehen. Läuft eine Linie über den Schnittpunkt hinaus, wird der Rest als eigene Linie abgetrennt (bleibt fluchtend). Zwei mit Shift gewählte Linien + „Verrunden“ funktioniert genauso.

## 1.3.237 – Flächen an Scan anpassen, Gestaltungsregeln, Fläche ersetzen, Radius am Körper

„An Scan anpassen“ verschiebt eine ebene Körperfläche auf den Scan bzw. passt den Ø einer Bohrung/eines Zapfens an (parametrisch, Neigung und Achsversatz werden gemeldet). Beim Fläche ziehen/versetzen nehmen Gestaltungsregeln Flächen derselben Ebene und gleichachsige Flächen gleichen Ø mit, wahlweise auch die symmetrische Gegenfläche oder alle Bohrungen gleichen Ø. „Fläche ersetzen“: erst die zu ändernde, dann die Zielfläche anklicken – gleiche Höhe bzw. gleicher Ø. „Radius am Körper“ zeigt R/Ø einer angeklickten Fläche. Für Claude: refit_face, move_face, replace_face, measure_radius und extrude mit boolean=auto (vereinigt bzw. zieht automatisch ab).

## 1.3.236 – Intelligenter Fang in der Skizze

Beim Zeichnen zeigen blaue Fluchtlinien, wenn der Punkt waagrecht oder senkrecht mit Endpunkten, Mitten oder Kreismitten anderer Elemente fluchtet – auch mit zweien zugleich (x und y). Außerdem: Verlängerung von Linien, Tangente an Kreis/Bogen und Lotfußpunkt auf Linien vom Linienanfang aus. Abschaltbar im Fang-Menü („Fluchtlinien & Tangente“).

## 1.3.235 – Nuten aus dem Scan, Maßtabelle, Skizze in einem Schritt, verschobene Punkte sichtbar

Passfedernuten und Abflachungen an Drehteilen werden aus dem Scan erkannt, auf Normbreite gerundet und parametrisch geschnitten (Werkzeug keyways_from_scan; Demo-Welle: RMS 0,25 → 0,05 mm). Neuer Knopf „Maße“ im Verlauf: alle treibenden Maße aller Schritte (auch Skizzenmaße und Fasen) in einer Tabelle ändern. Knopf „Scan → fertige Skizze“: fitten, vereinfachen, Konstruktionsabsicht, Bedingungen, Maße und Runden in einem Klick. Nach jeder Maßänderung in der Skizze werden verschobene Punkte kurz orange markiert (alt → neu). „Maße an den Scan anpassen“ rechnet Verrundungen erst am Ende mit und ist dadurch schneller; Scan-Schnitte für Analyse und Grundkörper sind rund viermal so schnell.

## 1.3.234 – Fasenmaß in der Skizze

Eine Fase in der Skizze bekommt jetzt ein eigenes Maß (Abstand von der gedachten Ecke). Klick auf das Maß und neuer Wert ändert die Fase auf beiden Seiten gleich – die gedachte Ecke und die restliche Kontur bleiben stehen.

## 1.3.233 – „Maße an den Scan anpassen“ in Feature-Ketten

Wird ein Maß eines Teilkörpers angepasst (z. B. die Grundplatte unter Vereinigung, Bohrung und Verrundung), misst 3DSRE die Abweichung jetzt am fertigen Endkörper. Vorher wurde nur die Platte allein gegen den ganzen Scan gemessen – sie wurde dann so verändert, dass sie auch Bereiche anderer Körper „abdecken“ wollte, und das Teil passte deutlich schlechter.

## 1.3.232 – Radius über die Beschriftung ändern ohne Verzug, schnelleres Rückgängig

Ein Klick auf die Radius-Beschriftung „R …“ an einem Bogen und ein neuer Wert bewegen jetzt nur den Bogen und seine Übergangspunkte – die Ecken der übrigen Kontur bleiben stehen (vorher löste dieser Weg frei und zog sie nach oben). Rückgängig ist bei großen Modellen deutlich schneller (vorher mehrere Sekunden für den Zustandsvergleich). Technische Zeichnung mit mehreren Körpern funktioniert wieder.

## 1.3.231 – Radius nachträglich vergrößern ohne Verzug, Freiform-Glättung verstärkt

Wird ein Verrundungsradius in der Skizze nachträglich geändert – über das vorhandene Maß oder neu mit dem Bemaßen-Werkzeug auf dem Bogen –, bleiben die angrenzenden Linien und die übrige Kontur stehen; das gilt jetzt auch für Verrundungen aus älteren Versionen. Neue Maße werden ebenfalls mit möglichst wenig Bewegung gelöst. Freiform: Selbstüberschneidungen an Rippen werden kräftiger herausgeglättet (Krümmer: 55 → 19 Stellen).

## 1.3.230 – Freiform ohne Selbstüberschneidungen, Radius-Maß ändern ohne Verzug

Die automatische Freiform findet Selbstüberschneidungen (an dünnen Rippen und Stegen faltete sich die Fläche) auf dem verfeinerten Netz und glättet sie heraus. Dadurch funktionieren Boolesch und Trimmen an Freiform-Körpern wieder zuverlässig – vorher meldete der CAD-Kern dort oft „nichts geschnitten“. Die Netzverfeinerung für dünne Wände verringert die Viereckzahl nicht mehr (vorher 7 000 → 4 000), und auch fein vernetzte Freiformen bis 24 000 Vierecke werden CAD-Körper. Skizze: Ändert man das Maß eines Verrundungsradius, bleiben die angrenzenden Linien und der Rest der Kontur stehen – nur Bogen und Übergangspunkte bewegen sich.

## 1.3.229 – Skizze: Verrunden/Fasen behält die Maße, exakte Kantenverrundung an Extrusionen

Verrunden und Fasen einer Skizzenecke ändern die Kontur nicht mehr: Maße, die an der alten Ecke hingen, wandern auf einen virtuellen Eckpunkt (Hilfspunkt auf beiden Linien), „gleich lang“-Bedingungen der gekürzten Linien entfallen. Extrusionen mit Kantenverrundung/-fase (Deckfläche, Boden, senkrechte Kanten) werden jetzt exakt im Kern verrundet statt über Polygonringe – Kreise und Langlöcher bleiben echte Kreise statt hunderter Kleinstflächen. Kanten „senkrecht“ werden auch erkannt, wenn sie als B-Spline gespeichert sind. Trimmen an einer Ebene versucht es bei Fehlschlag erneut mit Toleranz. Schale: klare Meldung, wenn Verrundungen kleiner/gleich der Wandstärke das Aushöhlen verhindern. Für Claude: sketch_modify (Verrunden, Fasen, Versatz, Spiegeln in der Skizze).

## 1.3.228 – Boolesch bis zu 7× schneller, Verrunden in der Skizze repariert

Boolesche Operationen an großen Körpern sind deutlich schneller (Krümmer-Freiform minus Bohrung: 34 s statt 250 s): Volumen werden adaptiv statt über ein feines Hilfsnetz berechnet, der Kern vernetzt das Ergebnis gleich mit, Zwischenstände werden binär statt als STEP gesichert, die Körperkanten werden ohne Millionen Einzelvergleiche aufgebaut, und das Ergebnis wird nicht mehr ein zweites Mal gerechnet. Skizze: Verrunden einer Ecke verschiebt nicht mehr die ganze Kontur (Punkt-Bedingungen zeigten nach dem internen Umdrehen einer Linie auf das falsche Ende, und die Bedingung der alten Ecke blieb bestehen).

## 1.3.227 – Bezugsebenen auf gerillten Flächen, besseres Ausrichten

Große Flächen mit Rillen, Rippen oder leichter Wölbung werden jetzt als Hüllebene erkannt (Ebene durch die Rippen-Oberkanten) und als Bezugsebene angelegt (detect_primitives). Automatisch ausrichten legt solche Platten flach auf XY mit Ursprung an der Ecke – vorher hielt es die Fläche für einen Zylinder mit 2 m Durchmesser und legte das Teil weit außerhalb des Ursprungs. Der Strategie-Berater empfiehlt bei dünnwandigen Teilen den Skizzen-Weg statt build_base.

## 1.3.226 – Skizzen: Konstruktionsabsicht statt Kleinstücke

Skizze fitten und Silhouette erzeugen jetzt deutlich sauberere Konturen: benachbarte Linien und Bögen, die zusammen eine Linie oder einen Bogen ergeben, werden automatisch zusammengefasst (z. B. 51 → 19 Elemente), danach werden Waagrecht/Senkrecht/Tangente gesetzt. Auch der Knopf „Konstruktionsabsicht“ fasst zuerst zusammen. Für Claude: sketch_simplify (Toleranz oder Zielanzahl), sketch_fit_scan/sketch_silhouette mit simplify/simplify_tol.

## 1.3.225 – Hybrid schneller: cut_elements, weniger Speicher

Neues Werkzeug für Claude: cut_elements zieht erkannte Bohrungen in einem Aufruf nacheinander als exakte Zylinder vom Körper ab; abgetrennte Späne werden verworfen, unplausible Schnitte übersprungen und gemeldet. Speicher: ausgeblendete große Körper geben ihren Grafikspeicher frei, und beim Neustart des CAD-Kerns wird der alte Kern jetzt wirklich freigegeben (vorher blieben 1–2 GB belegt).

## 1.3.224 – Stabiler bei großen Freiformen, Hintergrund-Jobs für Claude

Mehrere Boolesche Operationen an großen Freiform-Körpern hintereinander stürzen nicht mehr ab: der Rechen-Hilfsprozess gibt Formen frei und startet über 700 MB frisch, Vernäh- und Netzdaten werden nicht mehr im Kern behalten, und bei großen Freiformen wird der Kern schon ab 800 MB frisch geladen. Neu für Claude: run_background startet lange Werkzeuge (Freiform, Boolesch, Export) im Hintergrund, job_status meldet Fortschritt und Ergebnis – Claude kann währenddessen Bilder holen und berichten.

## 1.3.223 – Freiform: geschlossene Körper und schnellere CAD-Anzeige

„Löcher schließen“ nutzt jetzt auch QuadriFlow (vorher altes Verfahren mit vielen fehlenden Details) und schließt am Ende verbliebene Restlöcher – so entsteht zuverlässig ein Volumenkörper. Große Freiform-Körper (über 300 Flächen, z. B. nach Boolesch) werden für die Anzeige gröber vernetzt: statt Millionen Dreiecken rund ein Siebtel – weniger Speicher, kein Absturz, schnelleres Boolesch.

## 1.3.222 – Freiform: CAD-Kern auch bei feinem Netz

Ob eine Freiform als echter CAD-Körper (mit Boolesch, Verrunden, Abschneiden) angelegt wird, hängt jetzt an der Zahl der CAD-Flächen statt an der Zahl der Vierecke: regelmäßige Bereiche werden zu größeren Flächen zusammengefasst, sodass auch feine Netze für dünne Wände meist mit einigen hundert Flächen durch den CAD-Kern gehen. Geschlossene Teile werden so zum Volumenkörper.

## 1.3.221 – Freiform: dünne Wände und geschlossene Scans

Die automatische Freiform misst jetzt die Wandstärke des Scans. Bei dünnen Wänden und Rippen wird das Vierecknetz automatisch so fein, dass Vorder- und Rückseite getrennt bleiben (keine fehlenden Stege, keine ausgefransten Ränder mehr). Hat der Scan nur kleine Löcher, werden sie für die Berechnung geschlossen – die Freiform wird eine geschlossene Hülle und das CAD ein Volumenkörper. Dein Scan bleibt unverändert. Abschalten: thin=false bzw. close_scan_holes=false.

## 1.3.220 – Freiform: Vierecknetz mit QuadriFlow

Die automatische Freiform baut ihr Vierecknetz jetzt mit QuadriFlow (Huang et al. 2018, BSD-Lizenz), als WebAssembly direkt in 3DSRE: nur Vierecke, Singularitäten global optimiert, saubere Ringe um Bohrungen und Stutzen, Innen- und Außenwand getrennt. Danach fittet 3DSRE die Fläche wie bisher an den Scan und fasst sie zu B-Spline-Flächen zusammen. Krümmer: 70 % des Scans innerhalb ±0,5 mm (vorher 53 %), nur 4 % ohne Fläche in der Nähe (vorher 15 %). Das bisherige Verfahren bleibt mit engine: own erhalten und wird bei „Löcher schließen“ verwendet.

## 1.3.219 – Freiform: ruhige große Flächen

Bei feinen Netzen (ab 3 000 Vierecken) baut die automatische Freiform zuerst ein grobes, ruhiges Netz mit wenigen Singularitäten, unterteilt es einmal und passt erst das feine Netz an den Scan an – die Kontur bleibt erfasst, die Struktur gibt große Flächen vor. Auf rauen Oberflächen (Guss) werden keine Knickkanten mehr erkannt; sie waren fast alle Scheinkanten. Beim Zusammenfassen zu CAD-Flächen wachsen die Rechtecke von der Mitte regelmäßiger Bereiche aus. Krümmer: 1,1 % unregelmäßige Netzpunkte (vorher 8 %), 162 statt 622 CAD-Flächen, Ø 0,12 mm.

## 1.3.218 – Freiform: Außenhaut ohne Löcher

Bei offenen Scans mit Innen- und Außenwand legt die automatische Freiform die Fläche wieder nur über die Außenhaut – jetzt ohne Löcher: Nur große, zusammenhängende Innenwände bleiben weg, kleine Lücken (Flanschkanten, Stege, schlecht gescannte Stellen) werden geschlossen und der Rand um zwei Dreiecksreihen erweitert. Am Krümmer: ganzes Teil, Ø 0,11 mm bei 10 000 Vierecken, ohne Falten zwischen Innen- und Außenwand. Abschalten mit outer_skin: false.

## 1.3.217 – Freiform: ganzes Teil, weniger Scheinkanten

Die automatische Freiform läuft wieder über den ganzen Scan – die Beschränkung auf die erkannte Außenhaut ist nur noch auf Wunsch aktiv (Option outer_skin), weil die Erkennung bei Gussteilen Teile weglassen kann. Auf rauen Oberflächen gelten Knickkanten erst ab 60° (vorher 35°: hunderte Scheinkanten auf Guss). Offene Ränder werden geglättet, Zacken des Scanrands bleiben nicht mehr als „Ecken“ stehen.

## 1.3.216 – Freiform: regelmäßiges Netz auch auf rauen Oberflächen

Das Richtungsfeld, an dem sich die Vierecke der automatischen Freiform ausrichten, wird jetzt aus Normalen im Maßstab einer Netzzelle berechnet statt aus einzelnen Scan-Dreiecken. Auf rauen Gussoberflächen ist die gemessene Krümmungsrichtung Rauschen – 3DSRE rechnet dann zusätzlich ein Feld ohne Krümmungsvorgabe und nimmt das ruhigere. Benachbarte Dreiecke im Grobnetz werden zu Vierecken zusammengefasst. Am Krümmer: unregelmäßige Netzpunkte 17 → 6 %, fehlende Merkmale 49 → 24 %.

## 1.3.215 – Freiform: nur die Außenhaut bei beidseitig gescannten Teilen

Bei offenen Scans, die Innen- und Außenwand enthalten (Gussgehäuse, Krümmer), legt die automatische Freiform die Fläche jetzt nur über die Außenhaut. Vorher sprang das Netz zwischen beiden Wänden hin und her – das gab Falten, Krater und Löcher. Offene Ränder werden als glatte Kurve geführt statt als Treppe, und die Fläche wird nur an die passende Scanseite gezogen.

## 1.3.214 – Freiform: geschlossene Hülle ohne Löcher und Zacken

„Löcher schließen“ schließt jetzt auch Öffnungen, deren Ränder sich in einem Punkt berühren (vorher blieben große Öffnungen offen, kein Volumenkörper). Die Füllflächen werden als glatte Membran zwischen den Rändern gespannt und nicht mehr auf die nächstbeste fremde Scanwand gezogen – das gab Zacken und Falten. Sehr große Scans werden nur noch für die Rechnung ausgedünnt; der volle Scan bleibt erhalten.

## 1.3.214 – Gewinde aus Scan: auch Rohrgewinde G

„Gewinde aus Scan“ erkennt jetzt auch Rohrgewinde nach ISO 228 (G1/8 … G1) und baut sie als echte Gewinde. Ein Zylinder-Element kann auch mit dem Namen ohne „· AI: …“-Zusatz angegeben werden.

## 1.3.214 – Skizze: Kleinstteile werden entfernt, Elemente löschen

Beim Skizzieren aus dem Scan fallen winzige Kreise (r < 0,6 mm) und lose Stückchen unter 2 mm weg. Für den Assistenten gibt es „sketch_delete“ zum Löschen einzelner Elemente. Bohrungen nacheinander heißen jetzt „Bohrung Extrusion 1 (2)“ statt „Bohrung Bohrung Bohrung …“, und die Strategie-Beratung empfiehlt bei Gussteilen mit bearbeiteten Flächen „hybrid“.

## 1.3.213 – Freiform: automatisch nachbessern

Automatische Freiform mit „mittel“: fehlen deutlich Merkmale (mehr als 15 % der Scanfläche zu weit weg), rechnet 3DSRE von selbst einen zweiten Durchgang mit mehr Vierecken und „Detail“ und behält das bessere Ergebnis. Beispiel Gussteil: mittlere Abweichung 0,10 → 0,03 mm, fehlende Merkmale 28 → 6,5 %.

## 1.3.213 – Zeichnung: Passungen, Gewinde, Stückliste

„Automatisch“ übernimmt jetzt Passungen der Bohrungen („Ø10 H7“) und Gewinde („M8“ mit ¾-Kreis für den Gewinde-Außen-Ø) direkt aus den Konstruktionsschritten. Neu unter Tabellen: „Stückliste“ – Positionen aus den sichtbaren Körpern (gleiche Benennung = eine Position, Menge, Werkstoff aus dem Schriftfeld, Volumen); Doppelklick ändert die Zeilen.

## 1.3.213 – Gewinde aus dem Scan

Bohrung & Gewinde → „Gewinde aus Scan“: misst am gescannten Gewinde Steigung, Drehsinn, Außen- und Kern-Ø, erkennt Innen-/Außengewinde und ordnet die ISO-Größe zu (M/MF). Mit gewähltem Körper wird gleich ein echtes Gewinde angelegt. Bereich am Scan auswählen oder ein Zylinder-Element wählen.

## 1.3.213 – Gewinde korrigiert

Echte Gewinde haben jetzt über die ganze Länge den exakten ISO-Querschnitt (vorher schwankte die Tiefe um bis zu 10 %). Innengewinde wurden in manchen Fällen gar nicht geschnitten (nur das Kernloch) – jetzt werden die Rillen sicher geschnitten und das Ergebnis geprüft.

## 1.3.212 – Verlauf: unterdrücken und umsortieren

Rechtsklick auf einen Schritt im Verlauf → „Unterdrücken“: der Schritt reicht seinen Ausgangskörper unverändert weiter, alles Folgende rechnet ohne ihn (durchgestrichen dargestellt). Ein unterdrücktes Werkzeug (z. B. Bohrungs-Extrusion) lässt die Boolesche Operation den Ausgangskörper zeigen. Zwei aufeinanderfolgende Schritte am selben Körper per Ziehen aufeinander oder per Rechtsklick „Vor …/Hinter … schieben“ tauschen. Alles mit Strg+Z rückgängig.

## 1.3.212 – Sicherung nach jeder Operation

3DSRE sichert jetzt nach jeder abgeschlossenen Operation (gebündelt, höchstens alle 15 s) und vor aufwendigen Rechenschritten, zusätzlich zum Zeitintervall. Die letzten 5 Stände bleiben erhalten – „Sicherung laden“ zeigt sie zur Auswahl (Zeit, Anzahl Körper). Nach einem Absturz oder „Task beenden“ wird beim nächsten Start die Wiederherstellung angeboten.

## 1.3.212 – Vernetzen im Hintergrund

Das Anzeige-Netz großer oder gerundeter Körper (Verrundungen, Freiform) wird im zweiten Kern berechnet – das Fenster friert nicht mehr ein und lässt sich abbrechen. Verrunden von 48 Kanten: Fenster vorher 11 s blockiert, jetzt unter 1 s.

## 1.3.211 – Operationen abbrechen

Rechnet 3DSRE länger, erscheint oben in der 3D-Ansicht „… Abbrechen (Esc)“. Boolesche Operationen im Hintergrund stoppen sofort; andere Schritte (z. B. Verrunden) werden nach dem laufenden Schritt angehalten und ihr Ergebnis verworfen. Ein abgebrochenes Werkzeug (z. B. die Schnitt-Extrusion) wird wieder entfernt, „Automatisch konstruieren“ baut angefangene Körper zurück, abgebrochene Neuberechnungen sind im Verlauf markiert („Anzeige aktualisieren“ rechnet neu). Auch Dezimieren ist abbrechbar.

## 1.3.210 – Boolesch ohne Einfrieren

Aufwendige Boolesche Operationen (Freiform-, Sweep- und variable Verrundungsflächen oder sehr viele Flächen) rechnen jetzt im zweiten Kern im Hintergrund – das Fenster bleibt bedienbar. Die Formen werden dafür im OCC-eigenen Binärformat übergeben (verlustfrei, ~30× schneller als über STEP).

## 1.3.209 – Schnellere Boolesche Operationen

Vereinigen, Differenz und Schnittmenge rechnen bei verrundeten Teilen und Sweeps ein Vielfaches schneller bei gleicher Genauigkeit: unveränderte Flächen behalten ihre Vernetzung, das Netz wird direkt übernommen, die Volumenprüfung rechnet exakt statt über ein Hilfsnetz, Auftrennen in Teile bleibt im Hauptkern. Rundungen werden mit exakten Flächennormalen schattiert.

## 1.3.208 – Neue Video-Tutorials

Oben rechts „Tutorials“ öffnet alle Videos (auch Einstellungen → Hilfe & Info). Neu: Zeichnung automatisch erstellen; Bemaßen mit Bemaßungsart, Fang und Ø; Schnitt, abgesetzter Schnitt, Einzelheit, Ausschnitt; Skizze mit Werkzeugleiste; Gewinde und Bohrungen (Befehl zuerst); Scan aufrollen und prägen; 3D-Skizze auf dem Körper extrudieren; direkt im Slicer öffnen. Unter dem Video springt ein Klick auf einen Schritt an die Stelle.

## 1.3.208 – Skizzierebene drehen

Reiter Skizze → Skizzierebene: „Drehen … ° um …“ (Zahl oder Schieberegler) dreht die Ebene live um Z/X/Y durch die Teilmitte oder um eine Zylinder-/Kegel-/Linien-Achse aus den Elementen – bei runden Teilen so die günstigste Schnittlage suchen. Beim Wechsel der Ebene wird die Drehung zurückgesetzt.

## 1.3.207 – Befehl zuerst, Auswahl danach

Echtes Gewinde: nach dem Öffnen des Befehls Stellen im 3D anklicken – eine vorhandene Bohrung (Größe wird passend zum Kernloch gewählt, z. B. Ø5 → M6) oder Punkte auf ebenen Flächen (neue Gewindebohrung senkrecht hinein); mehrere Stellen auf einmal, Shift+Klick entfernt die letzte. Alternativ Skizzenpunkte bzw. Kreise einer Skizze. Außengewinde: Welle anklicken. Auch Verrunden/Fasen, Körper ändern, Freiform- und NURBS-Befehle fordern jetzt zum Anklicken auf, statt mit „Erst … anklicken“ abzubrechen.

## 1.3.207 – Bemaßungsart wählen, 3D-Skizze auf Körpern

Zeichnung → Bemaßen: im Befehlsfenster „Bemaßungsart“ – Automatisch (wie Smart Dimension), Linear waagrecht, Linear senkrecht, Punkt zu Punkt (parallel), Zylindrisch (Ø linear), Durchmesser, Radius, Winkel. Die Wahl bleibt bis zur nächsten Änderung. 3D-Skizze (Flächen → NURBS → Kurve zeichnen): „Zeichnen auf“ = CAD-Körper legt die Punkte auf die Körperoberfläche (Ecken rasten ein). „Kurve extrudieren“ macht aus einer geschlossenen, ebenen 3D-Kurve eine Skizze auf ihrer Ebene und öffnet gleich das Extrudieren.

## 1.3.206 – Zeichnung: zylindrisch bemaßen

Bemaßen fängt jetzt auch Mittellinien (Bohrungs-/Wellenachsen) – z. B. im Schnitt Kante → Bohrungsachse. Zwei gegenüberliegende Mantellinien einer Bohrung oder Welle (Schnitt- oder Seitenansicht) ergeben automatisch ein Ø-Maß. Im Befehlsfenster „Vorsatz“: automatisch, immer Ø oder keiner.

## 1.3.206 – Freischalten nach Spende

Im Fenster „Vollversion freischalten“ die eigene E-Mail-Adresse eingeben und „Per E-Mail anfordern“ (öffnet das Mailprogramm mit fertiger Nachricht inkl. Geräte-ID) oder „Per Facebook-Nachricht“ (Text wird kopiert, Messenger öffnet sich). Den zurückgeschickten Code dann unten eintragen.

## 1.3.206 – Scan aufrollen / abwickeln

Scan → Netz → „Aufrollen“: Zylinder oder Kegel um ihre Achse flach aufrollen (Achse aus einem Element, aus der Auswahl oder automatisch; Naht automatisch in die größte Lücke; Breite = Umfang; Relief = Abstand zur Fläche) oder eine Freiformfläche/Blech abwickeln (braucht einen Rand; große Netze werden dafür vereinfacht; die Verzerrung wird angezeigt). Es öffnet sich eine flache Ansicht: dort skizzieren (Konstruieren → Skizze, Ebene XY; Silhouette/Alles fitten helfen) und „Zurück zum Teil“ – das Teil wird unverändert wiederhergestellt, die Skizzen werden mitgenommen. „Aufwickeln“ (Netz oder Volumen bearbeiten) prägt die Konturen exakt auf Zylinder/Kegel (erhaben), graviert sie (vertieft), legt sie als eigenen Körper an oder als 3D-Kurven aufs Teil (auch Freiform). Höhe/Tiefe rechts unter Eigenschaften änderbar.

## 1.3.205 – 3D-Druck: direkt im Slicer öffnen

Datei → 3D-Druck → „Im Slicer öffnen“ speichert die sichtbaren CAD-Körper als 3MF (ein Objekt je Körper, mit Namen, Millimeter) und startet damit den gewählten Slicer: Bambu Studio, OrcaSlicer, PrusaSlicer, UltiMaker Cura oder das Standardprogramm für .3mf. Der Slicer wird automatisch gesucht; wird er nicht gefunden, wählt man ihn einmal aus (wird gemerkt). „Scan statt Körper“ schickt den Scan. „Körper 3MF“ unter Exportieren speichert nur die Datei. Im Browser wird die 3MF heruntergeladen.

## 1.3.205 – Skizze: Werkzeugleiste wie im CAD

Das Skizzenfenster hat jetzt oben eine Werkzeugleiste wie in gängigen CAD-Programmen statt Reitern: Erstellen · Ändern · Muster · Bedingungen · Bemaßen · Aus Scan – alles gleichzeitig sichtbar, Name beim Überfahren. Seltenere Befehle (Stift, Ecke, Verlängern, Teilen, Transformieren, Hilfsgeometrie, Kontur schließen, weitere Bedingungen) im ▾ der Gruppe; Fang, Sichtbarkeit, Raster und Abweichung unter ⚙ Ansicht rechts. Die Optionen des aktiven Werkzeugs (Radius, Abstand, Ecken, Maßart) erscheinen in einer Zeile direkt unter der Leiste. Die Zeichenfläche wird breiter.

## 1.3.204 – Fang, Vorauswahl, Ausschnitte

Beim Bemaßen färbt sich das Element unter der Maus orange (Kante, Kreis, Bogen) – so sieht man vor dem Klick, was gewählt wird. Fangsymbole wie im CAD: □ Endpunkt, △ Mittelpunkt, ⊕ Zentrum, ◇ Quadrant, ✕ Schnittpunkt, ⧗ auf Kante, mit Namen am Cursor; grüne Hilfslinie, wenn der zweite Punkt waagrecht/senkrecht zum ersten liegt. Ohne Befehl zeigt die Vorauswahl Maße orange und Ansichten mit gestricheltem Rahmen. Einzelheit wahlweise als Kreis oder Rechteck; „Ausschnitt“ zeigt nur einen rechteckigen Bereich einer Ansicht (Begrenzung Freihand oder Rechteck, in den Eigenschaften aufhebbar). Das Dezimalzeichen gehört zur Zeichnung (Blatt → Dezimalzeichen: Komma nach ISO/DIN oder Punkt) und hängt nicht mehr von der Sprache der Oberfläche ab – Maßzahlen bleiben mit dem Modell verknüpft.
