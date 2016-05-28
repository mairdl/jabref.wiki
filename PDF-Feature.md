## PDF Feature ##

Ziel |	Notiz in PDF einfügen
-----|-----------------------
Akteure |	User
Vorbedingung |	PDF ist in JabRef verlinkt
Normalablauf |	 <ul><li>User öffnet die PDF in JabRef durch Doppelklick oder durch Anklicken mit der rechten Maustaste und wählt „Öffnen“</li><li>Es öffnet sich ein Fenster in dem die PDF angezeigt wird</li><li>User scrollt zu gewünschten Stelle und klickt mit der rechten Maustaste und wählt „Notiz einfügen“</li><li>User kann nun die Notiz schreiben und mit ENTER bestätigen</li></ul>
Nachbedingungen |	Notiz wurde eingefügt
Sonderfälle |	Notiz ist leer
Nachbedingungen | im Sonderfall	Notiz wird nicht erstellt

Ziel |	Notiz in PDF bearbeiten
-----|-----------------------
Akteure |	User
Vorbedingung |	PDF ist in JabRef verlinkt und enthält Notizen
Normalablauf |	 <ul><li> User öffnet die PDF in JabRef durch Doppelklick oder durch Anklicken mit der rechten Maustaste und wählt „Öffnen“</li><li>Es öffnet sich ein Fenster in dem die PDF angezeigt wird</li><li>User scrollt zu gewünschten Stelle und wählt die zu bearbeitende Notiz aus und klickt auf Sie mit der rechten Maustaste und wählt „Notiz bearbeiten“</li><li>Der User kann nun die Notiz bearbeiten und dann mit ENTER bestätigen</li></ul>
Nachbedingungen |	Notiz wurde entsprechend bearbeitet
Sonderfälle |	Notiz ist leer
Nachbedingungen| Dialog erscheint, wo der User das Löschen der Notiz bestätigt

Ziel |	Notiz in PDF löschen
-----|-----------------------
Akteure |	User
Vorbedingung |	PDF ist in JabRef verlinkt und enthält Notizen
Normalablauf |	 <ul><li>User öffnet die PDF in JabRef durch Doppelklick oder durch Anklicken mit der rechten Maustaste und wählt „Öffnen“</li><li>Es öffnet sich ein Fenster in dem die PDF angezeigt wird</li><li>User scrollt zu gewünschten Stelle und wählt die zu löschende Notiz aus und klickt auf Sie mit der rechten Maustaste und wählt „Notiz löschen“</li><li>Ein Dialog öffnet sich um das Löschen zu bestätigen oder abzubrechen</li><li>Der User wählt „Ja“, der Dialog schließt sich und die Notiz wurde gelöscht</li></ul>
Nachbedingungen |	Notiz wurde gelöscht
Sonderfälle |	User wählt „Nein“ im Dialog
Nachbedingungen| Notiz wird nicht gelöscht

Ziel |	Text-Markierung  in PDF einfügen
-----|-----------------------
Akteure |	User
Vorbedingung |	PDF ist in JabRef verlinkt
Normalablauf |	 <ul><li>User öffnet die PDF in JabRef durch Doppelklick oder durch Anklicken mit der rechten Maustaste und wählt „Öffnen“</li><li>Es öffnet sich ein Fenster in dem die PDF angezeigt wird</li><li>User scrollt zu gewünschten Stelle und markiert die gewünschte Stelle durch ziehen der Maus mit gedrückter linker Maustaste über den Text und lässt die Maustaste am Ende der Markierung los</li><li>User klickt mit der rechten Maustaste und wählt „Markierung erstellen“</li></ul>
Nachbedingungen |	Markierung wurde gespeichert
Sonderfälle |	Markierung enthält keinen Text
Nachbedingungen| Dialog öffnet sich und zeigt dem User an das nichts markiert wurde und deshalb keine Markierung erstellt wurde

Ziel |	Text-Markierung  in PDF löschen
-----|-----------------------
Akteure |	User
Vorbedingung |	PDF ist in JabRef verlinkt
Normalablauf |	 <ul><li>User öffnet die PDF in JabRef durch Doppelklick oder durch Anklicken mit der rechten Maustaste und wählt „Öffnen“</li><li>Es öffnet sich ein Fenster in dem die PDF angezeigt wird</li><li>User scrollt zu gewünschten Stelle und klickt mit der rechten Maustaste und wählt „Markierung löschen“</li><li>Ein Dialog öffnet sich um das Löschen zu bestätigen oder abzubrechen</li><li>Der User wählt „Ja“, der Dialog schließt sich und die Markierung wurde gelöscht</li></ul>
Nachbedingungen |	Markierung wurde gelöscht
Sonderfälle |	User wählt „Nein“ im Dialog
Nachbedingungen| Markierung wird nicht gelöscht

Ziel |	Markierung wurde in Zwischenspeicher kopiert
-----|-----------------------
Akteure |	User
Vorbedingung |	PDF ist in JabRef verlinkt
Normalablauf |	 <ul><li>User öffnet die PDF in JabRef durch Doppelklick oder durch Anklicken mit der rechten Maustaste und wählt „Öffnen“</li><li>Es öffnet sich ein Fenster in dem die PDF angezeigt wird</li><li>User scrollt zu gewünschten Stelle und klickt mit der rechten Maustaste und wählt „Markierung kopieren“</li><li>Die Markierung befindet sich im Zwischenspeicher</li></ul>
Nachbedingungen | Markierung wurde in Zwischenspeicher kopiert	
Sonderfälle |	
Nachbedingungen| 

Ziel |	PDF in JabRef öffnen
-----|-----------------------
Akteure |	User
Vorbedingung |	PDF ist in JabRef verlinkt
Normalablauf |	 <ul><li>User öffnet die PDF in JabRef durch Doppelklick oder durch Anklicken mit der rechten Maustaste und wählt „Öffnen“</li><li>Es öffnet sich ein Fenster in dem die PDF angezeigt wird</li></ul>
Nachbedingungen | PDF wird dem User in einem Fenster angezeigt
Sonderfälle |	PDF existiert nicht im Pfad
Nachbedingungen|  Dialog öffnet sich und zeigt dem User an das der Pfad der PDF ungültig ist

Ziel |	Suche nach Schlüsselwort
-----|-----------------------
Akteure |	User
Vorbedingung |	Daten sind in JabRef vorhanden
Normalablauf |	 <ul><li>User geht auf „Suchen“ und wählt „Suchen aus“</li><li>User schreibt den gesuchten Begriff und bestätigt mit ENTER</li><li>Text</li><li>Dem User werden die passenden Ergebnisse angezeigt (BibEntries und PDFs)</li></ul>
Nachbedingungen |	Ergebnisse werden dem User angezeigt
Sonderfälle |	Gesuchter Begriff wird nicht gefunden
Nachbedingungen| Keine Ergebnisse werden angezeigt

Ziel |	PDF nach links rotieren
-----|-----------------------
Akteure |	User
Vorbedingung |	PDF ist in JabRef verlinkt
Normalablauf |	  <ul><li>User öffnet die PDF in JabRef durch Doppelklick oder durch Anklicken mit der rechten Maustaste und wählt „Öffnen“</li><li>Es öffnet sich ein Fenster in dem die PDF angezeigt wird</li><li>Der User wählt den Knopf „Links Rotieren“</li><li>Die PDF wird um 90° nach links rotiert</li></ul>
Nachbedingungen |	PDF wurde nach links rotiert (90°)
Sonderfälle |	
Nachbedingungen| 

Ziel |	PDF nach rechts rotieren
-----|-----------------------
Akteure |	User
Vorbedingung |	PDF ist in JabRef verlinkt
Normalablauf |	  <ul><li>User öffnet die PDF in JabRef durch Doppelklick oder durch Anklicken mit der rechten Maustaste und wählt „Öffnen“</li><li>Es öffnet sich ein Fenster in dem die PDF angezeigt wird</li><li>Der User wählt den Knopf „Rechts Rotieren“</li><li>Die PDF wird um 90° nach links rotiert</li></ul>
Nachbedingungen |	PDF wurde nach rechts rotiert (90°)
Sonderfälle |	
Nachbedingungen| 

Ziel |	PDF Ansicht vergrößern
-----|-----------------------
Akteure |	User
Vorbedingung |	PDF ist in JabRef verlinkt
Normalablauf |	  <ul><li>User öffnet die PDF in JabRef durch Doppelklick oder durch Anklicken mit der rechten Maustaste und wählt „Öffnen“</li><li>Es öffnet sich ein Fenster in dem die PDF angezeigt wird</li><li>Der User wählt den Knopf „Vergrößern“</li><li>Die PDF Ansichtsgröße würde erhöht</li></ul>
Nachbedingungen |	PDF wird größer angezeigt
Sonderfälle |	
Nachbedingungen| 

Ziel |	PDF Ansicht verkleinern
-----|-----------------------
Akteure |	User
Vorbedingung |	PDF ist in JabRef verlinkt
Normalablauf |	  <ul><li>User öffnet die PDF in JabRef durch Doppelklick oder durch Anklicken mit der rechten Maustaste und wählt „Öffnen“</li><li>Es öffnet sich ein Fenster in dem die PDF angezeigt wird</li><li>Der User wählt den Knopf „Verkleinern</li><li>Die PDF Ansichtsgröße würde verringert</li></ul>
Nachbedingungen |	PDF wird kleiner angezeigt
Sonderfälle |	
Nachbedingungen| 

Ziel |	Feld-Markierung  in PDF einfügen
-----|-----------------------
Akteure |	User
Vorbedingung |	PDF ist in JabRef verlinkt
Normalablauf |	  <ul><li>User öffnet die PDF in JabRef durch Doppelklick oder durch Anklicken mit der rechten Maustaste und wählt „Öffnen“</li><li>Es öffnet sich ein Fenster in dem die PDF angezeigt wird</li><li>User scrollt zu gewünschten Stelle und wählt in der Symbolleiste unter „Markieren“ „Feld markieren“ aus</li><li>User markiert die gewünschte Stelle durch ziehen der Maus mit gedrückter linker Maustaste über den Bereich und lässt die Maustaste am Ende der Markierung los</li></ul>
Nachbedingungen |	Markierung wurde gespeichert
Sonderfälle |	Es wurde nichts markiert
Nachbedingungen| Dialog öffnet sich und zeigt dem User an das nichts markiert wurde und deshalb keine Markierung erstellt wurde

Ziel |	Feld-Markierung  in PDF löschen
-----|-----------------------
Akteure |	User
Vorbedingung |	PDF ist in JabRef verlinkt
Normalablauf |	  <ul><li>User öffnet die PDF in JabRef durch Doppelklick oder durch Anklicken mit der rechten Maustaste und wählt „Öffnen“</li><li>Es öffnet sich ein Fenster in dem die PDF angezeigt wird</li><li>-	User scrollt zu gewünschten Stelle und klickt mit der rechten Maustaste und wählt „Markierung löschen“</li><li>-	Ein Dialog öffnet sich um das Löschen zu bestätigen oder abzubrechen</li><li>User wählt „Ja“, der Dialog schließt sich und die Markierung wurde gelöscht</li></ul>
Nachbedingungen |	Markierung wurde gelöscht
Sonderfälle |	User wählt im Dialog „Nein“
Nachbedingungen| Markierung wird nicht gelöscht

Ziel |	Suche in PDF
-----|-----------------------
Akteure |	User
Vorbedingung |	PDF ist in JabRef verlinkt
Normalablauf |	  <ul><li>User öffnet die PDF in JabRef durch Doppelklick oder durch Anklicken mit der rechten Maustaste und wählt „Öffnen“</li><li>Es öffnet sich ein Fenster in dem die PDF angezeigt wird</li><li>User geht in das Feld „Suche…“ gibt seine gesuchtes Schlüsselwort ein und bestätigt mit ENTER</li><li>Dem User werden die Ergebnisse in der PDF angezeigt anhand Markierungen</li></ul>
Nachbedingungen |	Ergebnisse werden dem User angezeigt
Sonderfälle |	Gesuchter Begriff wird nicht gefunden
Nachbedingungen| Keine Ergebnisse werden angezeigt