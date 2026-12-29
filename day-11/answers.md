Healthcare Interoperability Assessment

Part A

B – The hospital's patient ID and insurance member ID serve different purposes, so they should be maintained separately.

B – ServiceRequest represents an order, while Procedure, Observation and DiagnosticReport can represent the service performed and its results.

A – Organization represents the healthcare organization, Location represents the place, Practitioner represents the healthcare professional, and PractitionerRole describes their role.

B – Before assuming a discharge summary is missing, we should check the original hospital system, patient matching and how the information was shared.

C – Just because a clearinghouse accepts a claim does not mean the insurance company has approved it for payment.

D – Without knowing the complete payment details, we cannot assume that the remaining $60 is what the patient owes.

B – A patient having active insurance does not mean that every treatment is automatically approved.

C – FHIR and C-CDA can exchange clinical information, while X12 837 is used for insurance claim submission.

C – If two patients have matching details, additional identifiers should be checked before connecting their records.

B – MedicationRequest tells us that a medication was ordered, but it does not confirm that the patient received it.

B – A referenced resource may exist outside the Bundle, so we need to check the reference before assuming the resource is missing.

A – C-CDA provides a clinical summary, while FHIR Observation can provide individual measurement results.

C – Even though the API returned HTTP 200, the integration failed from a healthcare perspective because the information was connected to the wrong patient.

B – An HL7 implementation guide provides technical guidance, but legal requirements depend on the applicable government regulations.

## Part B – Synthea and Java Record Inspector

I used my existing Synthea setup to generate eight fictional living patients. A total of 10 patient records were generated, including two deceased patients.

### Environment Details

- Git revision: 0857400ea
- Java version: OpenJDK Temurin 17.0.21.1
- Patient population: 8
- Random seed: 20261222
- Build status: Successful in 9 seconds

### Synthea Command

```bash
./run_synthea -s 20261222 -p 8 \
  --exporter.fhir.export=true \
  --exporter.ccda.export=true \
  --exporter.baseDirectory=./output-dec22/
```

### Selected Patient

- Patient name: George991 Lakin515
- Age: 82
- Gender: Female
- Date of birth: November 25, 1944
- Patient ID: 932b67e5-3f09-46ba-0c25-cc1e15d3908d

FHIR file:
George991_Lakin515_932b67e5-3f09-46ba-0c25-cc1e15d3908d.json

C-CDA file:
George991_Lakin515_932b67e5-3f09-46ba-0c25-cc1e15d3908d.xml

Both files contain matching patient identification, name and date of birth. The Patient.id in FHIR matches the patientRole ID extension in C-CDA.

### Java Inspector Output

I created RecordInspector.java, compiled it using javac and ran it against the selected patient's JSON and XML files.

| Resource Type | Occurrences |
|---|---:|
| Bundle | 1 |
| CarePlan | 4 |
| CareTeam | 4 |
| Claim | 52 |
| Condition | 35 |
| Coverage | 52 |
| Device | 5 |
| DiagnosticReport | 129 |
| DocumentReference | 39 |
| Encounter | 39 |
| ExplanationOfBenefit | 52 |
| ImagingStudy | 6 |
| Immunization | 13 |
| Medication | 12 |
| MedicationAdministration | 12 |
| MedicationRequest | 13 |
| Observation | 537 |
| Patient | 1 |
| Procedure | 180 |
| Provenance | 1 |
| ServiceRequest | 52 |
| SupplyDelivery | 31 |

### C-CDA Sections

The Java program identified 11 sections:

- Allergies
- Medications
- Diagnostic Results
- Problems
- Surgeries
- Encounters
- Vital Signs
- Immunizations
- Plan of Care
- Social History
- Functional Status

One limitation of this program is that it counts resourceType occurrences, including the Bundle and contained resources, rather than only the top-level Bundle entries. It also does not validate the FHIR document.

## Part C – Evidence-Based Questions

### 15. Answer: B

The selected FHIR file contains one Patient, 39 Encounters, 35 Conditions and 537 Observations.

Evidence:

- Bundle.entry[0].resource.resourceType = Patient
- Bundle.entry[1].resource.resourceType = Encounter
- Bundle.entry[61].resource.resourceType = Observation

### 16. Answer: A

The Encounter resource contains a reference to the patient along with the start and end time of the visit.

Evidence from Bundle.entry[1].resource:

- Encounter ID: 932b67e5-3f09-46ba-b0ac-35aafda5c052
- Subject reference: urn:uuid:932b67e5-3f09-46ba-0c25-cc1e15d3908d
- Period start: 1963-01-19T11:01:07-05:00
- Period end: 1963-01-19T11:48:11-05:00

The subject reference matches the Patient resource's fullUrl.

### 17. Answer: A

The file contains both requested services and records of performed procedures or results.

The resource counts are:

- ServiceRequest: 52
- Procedure: 180
- Observation: 537
- DiagnosticReport: 129
- ImagingStudy: 6

A ServiceRequest can be found at Bundle.entry[6].resource.contained[0].

Having both types of resources does not automatically mean every requested service was completed.

### 18. Answer: A

The C-CDA document organizes patient information into different clinical sections.

For example, the Medications section contains 13 structured entries, and the Problems section contains 35 structured entries.

Both sections contain entry elements in the XML.

### 19. Answer: B

MedicationRequest represents an order or prescription, while MedicationAdministration records medication administration.

The file contains:

- MedicationRequest: 13
- MedicationAdministration: 12
- MedicationStatement: 0
- Medication: 12

For example, Bundle.entry[207].resource contains a MedicationRequest for acetaminophen, while Bundle.entry[347].resource contains a completed MedicationAdministration for sodium fluoride oral gel.

These are different medication records and should not be treated as the same event.

### 20. Answer: C

The patient's file contains insurance and claim-related information.

- Claim: 52
- ExplanationOfBenefit: 52
- Coverage: 52 contained resources

Evidence:

- Bundle.entry[5].resource.status = active
- Bundle.entry[5].resource.total.value = 136.8 USD
- Bundle.entry[6].resource.total[0].category.coding[0].code = submitted
- Bundle.entry[6].resource.contained[1].type.text = Medicaid

The $136.80 recorded in the ExplanationOfBenefit is a submitted amount. It does not automatically mean that the insurance company paid this amount.

## Real-World Issue I Identified

One possible issue is assuming that every medication prescription means the patient received the medication. Another issue is assuming that the amount submitted in a claim is the amount actually paid by the insurance company.

This assignment helped me understand the importance of checking resource types, statuses, references and financial categories before interpreting healthcare information.
