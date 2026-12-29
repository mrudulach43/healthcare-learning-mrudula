Synthea Patient Data Analysis

Patient Generation

I used Synthea to generate 15 fictional living patients in FHIR JSON and C-CDA XML formats. Synthea generated a total of 18 patients, including three deceased patients.

Selected Patient

Name: Stuart913 Tillman293

Age: 81

Gender: Male

Date of birth: August 19, 1945

Patient ID: dfb4eef2-905c-044f-1cd2-bb0288f638e9

I selected this patient because the records contain several healthcare visits, medical conditions, laboratory results and medication orders.

Both the FHIR and C-CDA files contain matching patient identification and demographic information.

FHIR Resource Count

Resource

Count

Patient

1

Encounter

58

Condition

50

Observation

287

Procedure

173

DiagnosticReport

109

MedicationRequest

39

Medication

5

MedicationAdministration

5

Claim

97

ExplanationOfBenefit

97

DocumentReference

58

SupplyDelivery

41

Immunization

12

Device

9

CareTeam

7

CarePlan

7

ImagingStudy

5

Provenance

1

Total

1061

These counts are based on the top-level resources in Bundle.entry. There are also 97 ServiceRequest and 97 Coverage resources nested inside other resources.

Relationship Between Resources

I noticed that Encounter, Condition, Observation and MedicationRequest resources reference the same patient using subject.reference.

For example:

Patient at Bundle.entry[0] contains the patient ID.

Encounter at Bundle.entry[215] represents a general examination on February 19, 2017.

Observation at Bundle.entry[220] records an HbA1c result of 6.02% and references the same encounter.

MedicationRequest at Bundle.entry[257] records an amlodipine prescription and references the same encounter.

The medication's reasonReference points to the hypertension Condition at Bundle.entry[27].

The encounter reference shared by the Observation and MedicationRequest is urn:uuid:dfb4eef2-905c-044f-eed9-54b6a31d5b76.

This helped me understand how multiple resources belonging to the same patient can be connected through references.

Patient Medical History

Date

Medical event

FHIR evidence

1951-05-14

Chronic sinusitis

Bundle.entry[2].resource.onsetDateTime

1985-08-25

High blood pressure

Bundle.entry[27].resource.onsetDateTime

1990-09-23

Prediabetes

Bundle.entry[41].resource.onsetDateTime

2004-12-19

Heart attack and hospital admission

Bundle.entry[59] and Bundle.entry[64]

2004-12-19

Aspirin prescription recorded

Bundle.entry[66].resource.authoredOn

2010-01-10

Ischemic heart disease

Bundle.entry[96].resource.onsetDateTime

2017-01-12

Hip fracture and pelvic X-ray

Bundle.entry[173] and Bundle.entry[175]

2017-02-19

HbA1c result of 6.02%

Bundle.entry[220].resource.valueQuantity

2022-07-23

Concussion

Bundle.entry[749].resource.onsetDateTime

2026-04-12

Blood pressure recorded as 118/67

Bundle.entry[984].resource.component

FHIR and C-CDA Comparison

When I compared both files, I noticed that FHIR stores the patient's information as individual resources, whereas C-CDA organizes the information into different sections.

Some matching information I found:

Hypertension appears as a Condition in FHIR and under Problems in C-CDA. Both use SNOMED CT code 59621000.

Aspirin appears as a MedicationRequest in FHIR and under Medications in C-CDA. Both use RxNorm code 243670.

A blood glucose result of 72.58 mg/dL appears in both FHIR Observation and the C-CDA Diagnostic Results section, using LOINC code 2339-0.

Hospital admission is recorded as an Encounter in FHIR and under Encounters in C-CDA.

Although both files represent the same patient, not all information is identical. For example, the HbA1c observations in the FHIR file were not found in the C-CDA document.

My Understanding

After looking at both files, I have a better understanding of how patient information is structured and how FHIR references connect different parts of a patient's medical history.

FHIR makes it easier to access individual pieces of information, while C-CDA provides patient information organized as a clinical document.
