<!-- markdownlint-disable MD041 -->

This page shows how the resources of the Medikation module work together over one hospital stay, from admission to discharge. It is meant for readers who know FHIR but are unsure when to use which medication resource and how the resources reference and overlap each other.

The example: a patient is admitted with three home medications (Ramipril, Metformin and Ibuprofen as self-medication). Ibuprofen is stopped on admission, Ramipril is continued, Metformin is held and later resumed, and an intravenous antibiotic (piperacillin/tazobactam, "Pip/Taz") is started. At discharge the patient goes home with Ramipril and Metformin.

Read Figures 1 and 2 left to right for the clinical sequence. Arrows labelled `entry.item`, `basedOn`, `request` or `priorPrescription` point from the resource that contains the reference to the referenced resource. The arrow labelled "updated" connects two views of the same inpatient List.

<figure>
<a href="medication-process-en.svg" title="Open the figure at full size"><img src="medication-process-en.svg" alt="Medication resources over a hospital stay: lists, statements, an order and administrations from admission to discharge" style="width:100%;max-width:1200px"/></a>
<figcaption><b>Figure 1:</b> Medication resources over one hospital stay, from admission to discharge. Columns are the phases of the stay, rows the resource types; arrows are FHIR references labelled with the referencing element.</figcaption>
</figure>

### Reading the diagram

The rows answer four different questions: which medications belong together (List), what medication use is reported or documented (MedicationStatement), what was ordered (MedicationRequest), and what was actually given (MedicationAdministration).

* _Admission_ — the medication history is taken: one [MedicationStatement](StructureDefinition-mii-pr-medikation-medication-statement.html) per medication the patient reports, here with `informationSource` = the patient. A [List](StructureDefinition-mii-pr-medikation-medikationsliste.html) with the context code E210 groups them as the admission medication through `List.entry.item`; because it records the state at one point in time, its `mode` must be `snapshot`. The statements may carry the same context code in `category`; Figure 1 shows this once.
* _Inpatient stay_ — the inpatient List (E200) is a `working` list: the same List resource is updated during the stay. Figure 1 shows it at two times. While Metformin is held, its entry points to a statement with `status` = `on-hold`; after resumption, the entry points to a new statement with `status` = `active`. The admission List keeps pointing to the admission statements throughout, so what the patient reported on admission is preserved. Why a pause is recorded in several statements, and the open question of which status the held statement takes after resumption, are described on the [MedicationStatement profile page](StructureDefinition-mii-pr-medikation-medication-statement.html). Ibuprofen, stopped on admission, is not on the working list.
* _Inpatient stay, the antibiotic_ — the new therapy is ordered with a [MedicationRequest](StructureDefinition-mii-pr-medikation-medication-request.html) whose `dosageInstruction` carries the schedule as clock times (`timing.repeat.timeOfDay` 06:00, 14:00, 22:00), one of the timing schemes of the [Medication IG DE](https://ig.fhir.de/igs/medication/index.html) on which the module's dosage profile builds. That IG does not combine an hourly interval such as "every 8 hours" with clock times: a dosage gives either the interval or the clock times. Each dose actually given is a [MedicationAdministration](StructureDefinition-mii-pr-medikation-medication-administration.html) with its own time; in the example both administrations point to the order through `request`. The statement on the working list summarizes the regimen and, in the example, points to the order through `basedOn`. The order schedules three doses a day; administrations document the doses at 14:03 and 22:10. Whether the scheduled 06:00 dose was given is unknown: neither the order nor the statement shows that a dose was given.
* _Discharge_ — the medication in the discharge summary is recorded as statements and grouped in a `snapshot` List with the context code E230. These statements describe the regimen to continue at home; what the patient actually takes after discharge is not known. Medications that were stopped (Ibuprofen) or completed (the antibiotic) are not on it. A discharge prescription is a separate clinical record and is not shown.
* _Medication_ — statements, requests and administrations name the drug in `medication[x]`: either inline as `medicationCodeableConcept` (PZN, ATC …) or as `medicationReference` to a [Medication](StructureDefinition-mii-pr-medikation-medication.html) resource that carries the code and/or the ingredients with their strength. A List reaches the drug only through its statements.

The links drawn in Figures 1 and 2 are choices made for this example. The profiles require the List's context code and the matching `mode`, and allow only MedicationStatements as list entries. `MedicationAdministration.request`, `MedicationStatement.basedOn` and `MedicationRequest.priorPrescription` are optional Must Support references: populate them when the source system knows the relationship. A statement may also carry the context code in `category`. Which encounter each resource references is described in the [Guidance for Implementers](implementer-guidance.html).

### Worked example: changing an order

On day 3 at 10:00 the antibiotic is changed from three to four doses a day (06:00, 14:00, 22:00 → 00:00, 06:00, 12:00, 18:00). The order is not edited: a new MedicationRequest is created that points to the one it replaces through `priorPrescription`, and the old order is stopped. Each administration points to the order that was valid when the dose was given. If the regimen is also documented as statements, there is one statement per regimen, and their `effective[x]` periods follow on from one another (see the section on dose changes on the [home page](index.html)).

<figure>
<img src="medication-order-change-en.svg" alt="Changing an order: a new MedicationRequest replaces the previous one via priorPrescription; administrations before and after the change refer to their respective orders" style="width:100%;max-width:900px"/>
<figcaption><b>Figure 2:</b> Changing an order. The new MedicationRequest replaces the previous one through <code>priorPrescription</code>; each MedicationAdministration refers to the order valid at the time of the dose.</figcaption>
</figure>

### Which resource for what?

| Resource | Answers the question | Created when and by whom | Elements that set it apart | Overlaps with |
|---|---|---|---|---|
| MedicationStatement | What medication use is reported or documented? | medication history, ward round, discharge summary; by staff or from the patient's own account | `status` (`active`, `on-hold`, `stopped` …), `category` (context code, optional), `informationSource`, `effective[x]` | **MedicationAdministration**: a statement *reports* use, possibly vague or from memory; an administration *records the event* of one dose. **MedicationRequest**: a statement says what is taken, a request what should be given. |
| List | Which medications belong together at this point? | admission, during the stay, discharge | `code` (medications + context code), `mode` (`snapshot` at admission and discharge, `working` during the stay), `entry.item` → statements | **MedicationStatement**: the context code is required in the list's `code` and can also be given in each statement's `category`, so a statement can be found without its list. |
| MedicationRequest | What did a clinician order? | when a therapy is ordered or changed in hospital | `intent` (`order`), `status`, `dosageInstruction`, `priorPrescription` | **MedicationStatement**: neither an order nor a statement proves that a dose was given; for that, look for administrations. |
| MedicationAdministration | Which dose was given, when and how? | each time a dose is given; by nursing staff or recorded in the PDMS | `effective[x]` (SHOULD be to the second, see the [profile page](StructureDefinition-mii-pr-medikation-medication-administration.html)), `dosage.dose`, `status`, `request` → order (optional) | **MedicationStatement**: both describe use; use administrations where each event is documented, statements where only a summary is known. |
| Medication | What is the drug? | when the drug is not given inline; referenced through `medicationReference` | `code` (PZN, ATC …), `ingredient` with `strength`, `form` | none — it describes the product, not what happens with it. |

### See also

* [Home page](index.html): the five sub-modules, dose changes, combination packages and medication plans.
* [Guidance for Implementers](implementer-guidance.html): encounter references and relations to the Encounter, Procedure and Condition modules.
