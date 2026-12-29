# FHIR Resources – First 50
I went through the different types of FHIR resources to understand how healthcare information can be represented. Below are some examples of how these resources are used.

1. Account: When a patient visits a hospital, an account can be created to keep track of their medical expenses.

2. ActivityDefinition: A hospital defines how a routine blood pressure check should be carried out as part of patient care.

3. AdverseEvent: A patient experiences an unexpected reaction after receiving a medication, and the incident is recorded.

4. AllergyIntolerance: A patient tells the doctor that they are allergic to penicillin, and the doctor adds it to their medical record.

5. Appointment: A patient schedules a visit with a cardiologist.

6. AppointmentResponse: The cardiologist accepts or declines the scheduled appointment.

7. AuditEvent: When someone accesses a patient's medical record, the system keeps track of who accessed it and when.

8. Basic: A hospital needs to store some information that does not fit into an existing FHIR resource.

9. Binary: A patient's scanned medical report is stored as a PDF.

10. BiologicallyDerivedProduct: A blood bank keeps information about a donated unit of blood.

11. BodyStructure: A doctor records the exact location of a tumor in a patient's left lung.

12. Bundle: Multiple resources, such as Patient, Encounter and Observation, are grouped into a single file, similar to the Synthea JSON file.

13. CapabilityStatement: A hospital's FHIR server provides information about which resources and API operations it supports.

14. CarePlan: A doctor prepares a plan for a diabetic patient that includes regular checkups and blood sugar monitoring.

15. CareTeam: A physician, nurse and dietitian work together to take care of a patient.

16. CatalogEntry: A laboratory adds a new blood test to its list of available tests.

17. ChargeItem: A patient gets an X-ray during a hospital visit, and the service is recorded for billing.

18. ChargeItemDefinition: The hospital defines the pricing rules for that X-ray.

19. Claim: After treating a patient, the hospital sends a claim to the insurance company.

20. ClaimResponse: The insurance company reviews the claim and responds with its decision.

21. ClinicalImpression: A doctor examines a patient with chest pain and records their clinical assessment.

22. CodeSystem: A hospital defines standard codes and their meanings so different systems can understand the same information.

23. Communication: A nurse informs a patient about their test results.

24. CommunicationRequest: A doctor asks a nurse to contact the patient and explain their test results.

25. CompartmentDefinition: A FHIR system defines which types of resources can be associated with a particular patient.

26. Composition: A doctor prepares a clinical summary with sections for diagnoses, medications and treatment.

27. ConceptMap: A hospital maps its internal laboratory codes to LOINC codes so another healthcare system can understand them.

28. Condition: A doctor diagnoses a patient with high blood pressure and records it in their medical chart.

29. Consent: A patient gives permission to share their health records with another hospital.

30. Contract: A hospital and an insurance company record the terms of an agreement regarding healthcare services.

31. Coverage: A hospital records the patient's insurance policy and insurance provider details.

32. CoverageEligibilityRequest: Before an MRI, the hospital checks whether the patient's insurance is active and what benefits apply.

33. CoverageEligibilityResponse: The insurance company responds with the patient's eligibility and benefit information.

34. DetectedIssue: The system alerts a doctor about a possible interaction between two medications.

35. Device: A hospital records information about a specific medical device, such as an infusion pump.

36. DeviceDefinition: Information about the model and specifications of an infusion pump is maintained.

37. DeviceMetric: A heart monitor defines the type of measurement it provides, such as heart rate in beats per minute.

38. DeviceRequest: A doctor requests a wheelchair for a patient who needs assistance.

39. DeviceUseStatement: A patient informs the doctor that they use a CPAP machine at home.

40. DiagnosticReport: A laboratory prepares a report containing the results of a patient's blood tests.

41. DocumentManifest: A hospital groups references to several medical documents before sharing them with another hospital.

42. DocumentReference: An EHR stores information about where a patient's discharge summary can be found.

43. EffectEvidenceSynthesis: Researchers compare results from different studies to understand how effective a treatment is.

44. Encounter: A patient's visit to the emergency department is recorded.

45. Endpoint: A hospital provides the FHIR API address through which another healthcare system can connect.

46. EnrollmentRequest: A patient applies to enroll in a health insurance program.

47. EnrollmentResponse: The insurance company responds to the patient's enrollment request.

48. EpisodeOfCare: A hospital follows a patient's pregnancy-related care over several months.

49. EventDefinition: A system is configured to recognize the arrival of a new laboratory result as a workflow trigger.

50. Evidence: A researcher records evidence about how a particular treatment affects patient outcomes.

## My understanding

FHIR separates healthcare information into different resources depending on its purpose. These resources can also be connected to each other to represent a patient's overall healthcare information.

Reference: https://hl7.org/fhir/R4/resourcelist.html
