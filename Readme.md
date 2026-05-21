
Kopie von [https://www.gemmunity.de/community?id=community_question&sys_id=fb58722429010b9451745438c8e4154d](https://www.gemmunity.de/community?id=community_question&sys_id=fb58722429010b9451745438c8e4154d)


---

Guten Tag,

in der letzten TI2.0 Sprechstunde wurden die anwesenden Entwickler aufgefordert, hier Feedback zum neuen "Developer"-Portal zu geben. Als Software-Entwickler möchte ich das gerne tun.

Zuerst möchte ich loben, dass man bei der gematik erkannt hat, dass die Software-Entwickler der PVS mit der aktuellen Situation etwas frustriert sind, und aktiv versucht, diese zu verbessern.

**Danke dafür.**

Dies ist vor allem deshalb wichtig, da es sehr viele Entwickler von PVS-Systemen gibt und sich zusätzliche Aufwände damit vervielfachen.

**Nun zum eigentlichen Portal:** Aus meiner Sicht geht dieses Portal leider am eigentlichen Problem komplett vorbei bzw. verschlimmert es sogar noch. Um diese Aussage zu erklären, muss ich darauf eingehen, welche Probleme ich sehe.

Meiner Ansicht nach gibt es folgende große Probleme bei der Entwicklung von Software für die TI:

### 1. Verteilte Informationen

Alle Informationen, die benötigt werden, um Komponenten für die TI zu entwickeln, sind auf zu viele Orte verteilt, ohne dass diese sauber verlinkt bzw. referenziert werden. Das ist zwar schon wesentlich besser geworden als zu den Zeiten, in denen alles nur in PDFs stand, hat aber noch deutlich Luft nach oben.

Hierzu einige Beispiele: gemspec.gematik.de, fachportal.gematik.de, gematik.github.io, diverse GitHub-Repositories, einzelne Branches in GitHub-Repositories, simplifier.net, [www.ihe.net](http://www.ihe.net), kbv.de, [www.ihe-d.de](http://www.ihe-d.de), Aufteilung einer einzigen Spec in mehrere Dokumente, [www.oasis-open.org](http://www.oasis-open.org), mio.kbv.de, service.gematik.de, [www.gemmunity.de](http://www.gemmunity.de), gematikde.sharepoint.com, wiki.gematik.de.

**Verbesserungsvorschlag 1:** ALLE externen Referenzen in einem gemSpec-Dokument werden mit einem gültigen HTTP-Link versehen, der zu der referenzierten Information führt. Sofern möglich auch zur korrekten Version und zum korrekten Unterpunkt.

Beispiel: Stellen Sie sich bitte vor, Sie müssen aus folgendem Dokument die Quellen nachverfolgen: [https://gemspec.gematik.de/docs/gemSpec/gemSpec_Aktensystem_ePAfueralle/gemSpec_Aktensystem_ePAfueralle_V1.8.1/#5.5.1](https://gemspec.gematik.de/docs/gemSpec/gemSpec_Aktensystem_ePAfueralle/gemSpec_Aktensystem_ePAfueralle_V1.8.1/#5.5.1)

Suchen Sie sich oben eine der Referenzen aus und versuchen Sie herauszufinden, was sich dahinter verbirgt. Wie viel Zeit allein draufgeht, die Quelle zu finden – und dann ist nicht definiert, auf welche Version sich die Referenzen beziehen, mittlerweile passen Kapitel nicht mehr, oder die Links sind veraltet.

**Verbesserungsvorschlag 2:** Klare Definitionen, wo welche Informationen zu finden sind und wofür welche Quelle verwendet wird. Sicherstellen, dass alle Entwickler Zugriff auf alle Ressourcen haben (Tickets, Confluence, SharePoint). Wie oft hatte ich das Problem, dass ich nicht einmal wusste, dass es da noch eine Wiki-Seite gibt, oder ich keinen Zugriff darauf hatte.

### 2. Vereinheitlichung des Tech-Stacks

Die gematik schafft es immer wieder, in unterschiedlichsten Komponenten unterschiedlichste Standards für die gleichen Probleme zu verwenden.

Hierzu ein paar Stichworte: CBOR <> JSON / Brainpool-Kurve <> NIST-Kurve / SOAP 1.1 <> SOAP 1.2 / REST <> SOAP / REST <> WebSocket / .well-known <>API / .well-known <> DNS / JSON Schema <> OpenAPI.

Alles in dieser Liste sind unterschiedliche Technologien, die für den gleichen Einsatzbereich verwendet werden. Es gibt also ein Problem, eine Komponente verwendet dafür eine Lösung, eine andere für das gleiche Problem eine andere – und die PVS-Entwickler müssen einfach alle unterstützen. Das schafft viel unnötigen Aufwand.

**Verbesserungsvorschlag:** Klaren Tech-Stack definieren. Alle neuen Specs müssen diesen einhalten, außer es gibt einen zwingenden, unveränderlichen Grund, warum das nicht geht.

### 3. Kommunikation & Verbesserungen

Es ist unklar, wie Probleme oder Unklarheiten kommuniziert werden können. Keine Reaktion auf GitHub-Issues, Pull Requests oder Servicedesk-Einträge. Für Software-Entwickler ist es schwierig, Probleme oder Fehler in den Spezifikationen zu klären oder zu lösen.

**Verbesserungsvorschläge:**

- Jede Anfrage im Servicedesk wird innerhalb von 48 Stunden beantwortet. Nicht gelöst, aber wenigstens nimmt sich jemand des Themas an. In der freien Wirtschaft wäre so ein Support untragbar.
- Klärende Ergänzungen an der Spec werden direkt ergänzt, sofern sie die Spec nicht ändern, damit andere nicht am gleichen Problem hängen bleiben.
- Broadcast-Informationen zu Neuigkeiten und Änderungen an einem Thema: eine News-Seite, die ALLE Informationen und Neuigkeiten zu einem Thema bzw. einer Komponente enthält (nicht jeder hat immer Zeit, in die Sprechstunden zu gehen).

### 4. Standards

Aus teilweise unbekannten Gründen löst die gematik Probleme gerne abweichend von bereits existierenden Standards. Zugegebenermaßen wurde das in den letzten Jahren besser, ich möchte es aber trotzdem ansprechen.

**Verbesserungsvorschläge:**

- Wenn öffentliche Standards ein Problem lösen, diese ohne Anpassung verwenden.
- Definieren, wie genau die Standards zu verwenden sind.

### 5. Testumgebungen bereitstellen

Momentan ist das Testen und Verifizieren der Korrektheit einer Implementierung sehr aufwändig und ohne laufende Hardware eigentlich nicht wirklich möglich. Auch hier gibt es bereits Verbesserungen gegenüber früher, die sehr zu begrüßen sind.

**Verbesserungsvorschlag:** Vollumfängliche, softwarebasierte Testumgebung bereitstellen, mit der sich alle Funktionen eines PVS testen lassen. Diese Testumgebung gilt als verifizierte Referenz. Alle Fachdienste, Konnektoren, Kartenterminals etc. verhalten sich genau so wie diese Testumgebung.

### 6. Korrektheit der Daten

Die vielen unterschiedlichen Systeme führen momentan oft zu dem Problem, dass Datenstände auseinanderlaufen. Z. B. passen gemSpec und GitHub nicht zueinander, Beispiele sind veraltet.

**Verbesserungsvorschläge:**

- Quellen für gemSpec mit in das Git-Repository packen. Alle Änderungen dort tracken und einen koordinierten Release-Prozess für alle Informationen zu einer Komponente etablieren.
- Dies würde auch uns Entwicklern ermöglichen zu helfen, indem wir einfach PRs für die Repos einreichen und so kleinere Fehler direkt beheben können.

---

**Fazit:**

Alles in allem glaube ich, dass dieses neue Portal nur eine weitere Informationsquelle ist, die aktuell gehalten werden muss und mit den anderen konkurriert. Ich befürchte, dass es damit kontraproduktiv ist. Ich möchte stattdessen anregen, dass diese Aufwände lieber in die obenstehenden Punkte investiert werden.

Mit freundlichen Grüßen Ralf Bast