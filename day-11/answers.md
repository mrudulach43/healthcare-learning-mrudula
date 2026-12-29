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
