My Understanding of FHIR Resources and Medical Codes

FHIR Resources

I focused on five FHIR resources to understand how a patient's medical information is connected.

Patient: This is where we can find the basic information about a patient, such as their name, date of birth and identification details.

Encounter: Whenever a patient visits a hospital or a doctor, the visit information can be recorded using this resource.

Condition: If a patient is diagnosed with diabetes or high blood pressure, that information can be recorded here.

Observation: This is where we can find information like blood pressure readings, blood sugar levels and other test results.

MedicationRequest: When a doctor prescribes medication to a patient, the prescription details are recorded here.

One thing I understood is that these are separate resources, but they can be connected to the same patient through references.

Medical Codes

I also looked into why different coding systems are used in healthcare.

SNOMED CT: Used to identify medical conditions and other clinical information.

LOINC: Used to identify laboratory tests and measurements.

RxNorm: Used to identify medications.

UCUM: Used to represent measurement units.

For example, if a diabetic patient visits a doctor, SNOMED CT can represent diabetes, LOINC can identify the blood sugar test, RxNorm can identify the prescribed medication, and UCUM can represent the measurement unit.

My basic understanding is that hospitals may use different systems, but these standardized codes help them understand the same medical information when exchanging data.

References

https://hl7.org/fhir/R4/resourcelist.html

https://www.snomed.org/what-is-snomed-ct

https://loinc.org/4548-4

https://www.nlm.nih.gov/research/umls/rxnorm/overview.html

Videos for reference

SNOMED CT: https://www.youtube.com/watch?v=ELgXwo324pk

LOINC: https://www.youtube.com/watch?v=RkYubYZI8gc

RxNorm: https://www.nlm.nih.gov/bsd/disted/video/clin_info/rxnorm.html
