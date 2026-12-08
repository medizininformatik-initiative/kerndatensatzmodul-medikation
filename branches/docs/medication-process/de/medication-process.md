# Medikationsprozess - MII IG Medikation v2027.0.0-ballot

* [**Inhaltsverzeichnis**](toc.md)
* [**Anleitung**](guidance.md)
* **Medikationsprozess**

## Medikationsprozess

Diese Seite enthält Übersetzungen aus der Originalsprache, in der der Leitfaden verfasst wurde. Informationen zu diesen Übersetzungen und Anweisungen zum Abgeben von Feedback zu den Übersetzungen finden Sie [hier](translationinfo.md).

Diese Seite zeigt, wie die Ressourcen des Moduls Medikation über einen Krankenhausaufenthalt hinweg zusammenspielen, von der Aufnahme bis zur Entlassung. Sie richtet sich an Lesende, die FHIR kennen, aber unsicher sind, wann welche Medikationsressource zu verwenden ist und wie sich die Ressourcen gegenseitig referenzieren und überschneiden.

Das Beispiel: Ein Patient wird mit drei Hausmedikationen aufgenommen (Ramipril, Metformin und Ibuprofen als Selbstmedikation). Ibuprofen wird bei Aufnahme abgesetzt, Ramipril fortgeführt, Metformin pausiert und später wieder aufgenommen, und ein intravenöses Antibiotikum (Piperacillin/Tazobactam, „Pip/Taz“) wird begonnen. Bei der Entlassung geht der Patient mit Ramipril und Metformin nach Hause.

Abbildung 1 und 2 werden für den klinischen Ablauf von links nach rechts gelesen. Pfeile mit der Beschriftung `entry.item`, `basedOn`, `request` oder `priorPrescription` führen von der Ressource, die die Referenz enthält, zur referenzierten Ressource. Der Pfeil „aktualisiert“ verbindet zwei Stände derselben stationären List.

![](medication-process-de.svg)

**Abbildung 1:**Medikationsressourcen über einen Krankenhausaufenthalt, von der Aufnahme bis zur Entlassung. Die Spalten sind die Phasen des Aufenthalts, die Zeilen die Ressourcentypen; Pfeile sind FHIR-Referenzen, beschriftet mit dem referenzierenden Element.
### Lesehilfe

Die Zeilen beantworten vier verschiedene Fragen: welche Medikationen zusammengehören (List), welche Einnahme berichtet oder dokumentiert wird (MedicationStatement), was verordnet wurde (MedicationRequest) und was tatsächlich gegeben wurde (MedicationAdministration).

* **Aufnahme** — die Medikationsanamnese wird erhoben: ein [MedicationStatement](StructureDefinition-mii-pr-medikation-medication-statement.md) je berichteter Medikation, hier mit `informationSource` = Patient. Eine [List](StructureDefinition-mii-pr-medikation-medikationsliste.md) mit dem Kontextcode E210 fasst sie über `List.entry.item` als Aufnahmemedikation zusammen; da sie den Stand zu einem Zeitpunkt festhält, muss ihr `mode` `snapshot` sein. Die Statements können denselben Kontextcode in `category` tragen; Abbildung 1 zeigt das einmal.
* **Stationärer Aufenthalt** — die stationäre List (E200) ist eine `working`-Liste: dieselbe List-Ressource wird während des Aufenthalts aktualisiert. Abbildung 1 zeigt sie zu zwei Zeitpunkten. Solange Metformin pausiert ist, verweist ihr Eintrag auf ein Statement mit `status` = `on-hold`; nach der Wiederaufnahme verweist der Eintrag auf ein neues Statement mit `status` = `active`. Die Aufnahmeliste verweist weiterhin auf die Aufnahme-Statements, sodass erhalten bleibt, was der Patient bei Aufnahme angegeben hat. Warum eine Pausierung in mehreren Statements erfasst wird und welchen Status das pausierte Statement nach der Wiederaufnahme trägt (eine offene Frage), beschreibt die [Profilseite MedicationStatement](StructureDefinition-mii-pr-medikation-medication-statement.md). Das bei Aufnahme abgesetzte Ibuprofen steht nicht auf der Arbeitsliste.
* **Stationärer Aufenthalt, das Antibiotikum** — die neue Therapie wird mit einem [MedicationRequest](StructureDefinition-mii-pr-medikation-medication-request.md) verordnet, dessen `dosageInstruction` das Schema als Uhrzeiten trägt (`timing.repeat.timeOfDay` 06:00, 14:00, 22:00), eines der Timing-Schemata des [Medication IG DE](https://ig.fhir.de/igs/medication/index.html), auf dem das Dosierungsprofil des Moduls aufbaut. Dieser Leitfaden kombiniert ein Stundenintervall wie „alle 8 Stunden“ nicht mit Uhrzeiten: eine Dosierung nennt entweder das Intervall oder die Uhrzeiten. Jede tatsächlich gegebene Dosis ist eine [MedicationAdministration](StructureDefinition-mii-pr-medikation-medication-administration.md) mit eigenem Zeitpunkt; im Beispiel verweisen beide Verabreichungen über `request` auf die Verordnung. Das Statement auf der Arbeitsliste fasst die Medikation zusammen und verweist im Beispiel über `basedOn` auf die Verordnung. Die Verordnung sieht drei Gaben am Tag vor; Verabreichungen dokumentieren die Gaben um 14:03 und 22:10 Uhr. Ob die geplante Gabe um 06:00 Uhr erfolgte, ist unbekannt: weder die Verordnung noch das Statement belegt, dass eine Dosis gegeben wurde.
* **Entlassung** — die Medikation aus dem Entlassbrief wird als Statements erfasst und in einer `snapshot`-List mit dem Kontextcode E230 zusammengefasst. Diese Statements beschreiben die zu Hause fortzuführende Medikation; was der Patient nach der Entlassung tatsächlich einnimmt, ist nicht bekannt. Abgesetzte (Ibuprofen) oder beendete Medikationen (das Antibiotikum) stehen nicht darauf. Ein Entlassrezept ist eine eigene klinische Dokumentation und wird nicht gezeigt.
* **Medication** — Statements, Verordnungen und Verabreichungen benennen das Arzneimittel in `medication[x]`: entweder direkt als `medicationCodeableConcept` (PZN, ATC …) oder als `medicationReference` auf eine [Medication](StructureDefinition-mii-pr-medikation-medication.md)-Ressource mit Code und/oder Wirkstoffen mit Stärke. Eine List erreicht das Arzneimittel nur über ihre Statements.

Die in Abbildung 1 und 2 gezeigten Verweise sind Entscheidungen für dieses Beispiel. Die Profile fordern den Kontextcode der List und den passenden `mode` und lassen als Listeneinträge nur MedicationStatements zu. `MedicationAdministration.request`, `MedicationStatement.basedOn` und `MedicationRequest.priorPrescription` sind optionale Must-Support-Referenzen: sie werden befüllt, wenn das Quellsystem die Beziehung kennt. Ein Statement kann den Kontextcode zusätzlich in `category` tragen. Welchen Kontakt jede Ressource referenziert, beschreibt die [Anleitung für Implementierende](implementer-guidance.md).

### Beispiel: Änderung einer Verordnung

An Tag 3 um 10:00 Uhr wird das Antibiotikum von drei auf vier Gaben am Tag umgestellt (06:00, 14:00, 22:00 → 00:00, 06:00, 12:00, 18:00). Die Verordnung wird nicht bearbeitet: ein neuer MedicationRequest wird angelegt, der über `priorPrescription` auf die ersetzte Verordnung verweist, und die alte Verordnung wird beendet. Jede Verabreichung verweist auf die Verordnung, die zum Zeitpunkt der Gabe galt. Wird die Medikation auch als Statements erfasst, gibt es je Schema ein Statement, und ihre `effective[x]`-Zeiträume schließen aneinander an (siehe den Abschnitt zur Dosisänderung auf der [Startseite](index.md)).

**Abbildung 2:**Änderung einer Verordnung. Der neue MedicationRequest ersetzt den vorigen über
`priorPrescription`; jede MedicationAdministration verweist auf die zum Zeitpunkt der Gabe gültige Verordnung.
### Welche Ressource wofür?

| | | | | |
| :--- | :--- | :--- | :--- | :--- |
| MedicationStatement | Welche Einnahme wird berichtet oder dokumentiert? | Medikationsanamnese, Visite, Entlassbrief; durch Personal oder nach Angabe des Patienten | `status`(`active`,`on-hold`,`stopped`…),`category`(Kontextcode, optional),`informationSource`,`effective[x]` | **MedicationAdministration**: ein Statement**berichtet**die Einnahme, ggf. ungenau oder aus der Erinnerung; eine Verabreichung**dokumentiert das Ereignis**einer Gabe.**MedicationRequest**: ein Statement sagt, was eingenommen wird, eine Verordnung, was gegeben werden soll. |
| List | Welche Medikationen gehören zu diesem Zeitpunkt zusammen? | Aufnahme, während des Aufenthalts, Entlassung | `code`(medications + Kontextcode),`mode`(`snapshot`bei Aufnahme und Entlassung,`working`während des Aufenthalts),`entry.item`→ Statements | **MedicationStatement**: der Kontextcode ist im`code`der Liste gefordert und kann zusätzlich in der`category`jedes Statements stehen, sodass ein Statement auch ohne seine Liste gefunden wird. |
| MedicationRequest | Was hat eine Ärztin oder ein Arzt verordnet? | wenn eine Therapie im Krankenhaus angeordnet oder geändert wird | `intent`(`order`),`status`,`dosageInstruction`,`priorPrescription` | **MedicationStatement**: weder eine Verordnung noch ein Statement belegt, dass eine Dosis gegeben wurde; dafür Verabreichungen heranziehen. |
| MedicationAdministration | Welche Dosis wurde wann und wie gegeben? | bei jeder Gabe; durch die Pflege oder im PDMS | `effective[x]`(SOLL sekundengenau sein, siehe[Profilseite](StructureDefinition-mii-pr-medikation-medication-administration.md)),`dosage.dose`,`status`,`request`→ Verordnung (optional) | **MedicationStatement**: beide beschreiben eine Einnahme; Verabreichungen, wo jedes Ereignis dokumentiert ist, Statements, wo nur eine Zusammenfassung bekannt ist. |
| Medication | Was ist das Arzneimittel? | wenn das Arzneimittel nicht direkt angegeben wird; referenziert über`medicationReference` | `code`(PZN, ATC …),`ingredient`mit`strength`,`form` | keine — sie beschreibt das Produkt, nicht was damit geschieht. |

### Siehe auch

* [Startseite](index.md): die fünf Teilmodule, Dosisänderungen, Kombinationspackungen und Medikationspläne.
* [Anleitung für Implementierende](implementer-guidance.md): Kontaktreferenzen und Bezüge zu den Modulen Fall, Prozedur und Diagnose.

