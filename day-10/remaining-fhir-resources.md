My Understanding of FHIR Resources – 71 to 146

These are my short notes on the remaining FHIR R4 resources.

Location: Where a patient receives care, such as a hospital, clinic or hospital room.

Measure: Defines how the quality of healthcare services is measured.

MeasureReport: Shows the results of a healthcare quality measurement.

Media: Contains medical photos, audio or video recordings.

Medication: Contains basic information about a medicine.

MedicationAdministration: Records the medication actually administered to a patient.

MedicationDispense: Records the medication provided by a pharmacy.

MedicationKnowledge: Provides general information about a medicine and its usage.

MedicationRequest: Records the medication prescribed by a doctor.

MedicationStatement: Contains information about medicines a patient is taking or has previously taken.

MedicinalProduct: Contains details about a medicine for regulatory purposes.

MedicinalProductAuthorization: Records whether a medicine has received regulatory authorization.

MedicinalProductContraindication: Explains when a particular medicine should not be used.

MedicinalProductIndication: Describes what medical conditions a medicine is intended to treat.

MedicinalProductIngredient: Contains details about the ingredients in a medicine.

MedicinalProductInteraction: Explains how a medicine may interact with other medications or substances.

MedicinalProductManufactured: Contains information about the manufactured form of a medicine.

MedicinalProductPackaged: Describes the packaging of a medicine.

MedicinalProductPharmaceutical: Describes the pharmaceutical form in which a medicine is administered.

MedicinalProductUndesirableEffect: Contains information about unwanted effects of a medicine.

MessageDefinition: Defines how a FHIR message should be organized.

MessageHeader: Provides information about where a FHIR message came from and where it is going.

MolecularSequence: Contains genetic sequence information such as DNA or RNA.

NamingSystem: Helps identify and distinguish different coding systems or identifier namespaces.

NutritionOrder: Records the diet or nutritional requirements ordered for a patient.

Observation: Records measurements like blood pressure, temperature or blood sugar.

ObservationDefinition: Defines what information is expected for a particular kind of observation.

OperationDefinition: Describes how a FHIR operation works and what inputs and outputs it uses.

OperationOutcome: Provides details about errors, warnings or other feedback from a FHIR operation.

Organization: Contains information about a hospital, clinic or insurance company.

OrganizationAffiliation: Describes how different healthcare organizations are connected.

Parameters: Passes information into and out of a FHIR operation.

Patient: Contains basic patient details such as name, date of birth and identifiers.

PaymentNotice: Provides information about a payment or its status.

PaymentReconciliation: Helps track how a payment is divided among claims or other financial items.

Person: Helps connect different records belonging to the same individual.

PlanDefinition: Defines a healthcare plan or workflow that can be reused.

Practitioner: Contains information about a healthcare professional, such as a doctor or nurse.

PractitionerRole: Describes the role, specialty and workplace of a healthcare professional.

Procedure: Records a medical procedure performed for a patient.

Provenance: Helps identify where healthcare information came from and who created or updated it.

Questionnaire: Contains questions that can be asked to a patient.

QuestionnaireResponse: Stores the answers provided for those questions.

RelatedPerson: Records information about someone connected to a patient, such as a family member or caregiver.

RequestGroup: Groups related healthcare requests together.

ResearchDefinition: Defines what a healthcare research investigation is trying to study.

ResearchElementDefinition: Defines a specific research component, such as a patient group or outcome.

ResearchStudy: Contains information about a clinical research study.

ResearchSubject: Records an individual's participation in a research study.

RiskAssessment: Records the possible risk of a patient experiencing a future medical outcome.

RiskEvidenceSynthesis: Combines research evidence to understand the likelihood of a particular outcome.

Schedule: Shows the availability of a doctor or healthcare service.

SearchParameter: Defines how we can search for specific information in FHIR resources.

ServiceRequest: Records a doctor's request for a test, examination or procedure.

Slot: Represents a particular appointment time within a schedule.

Specimen: Contains information about a sample collected from a patient, such as blood or urine.

SpecimenDefinition: Describes what type of sample is required for a medical test.

StructureDefinition: Defines the structure and requirements of FHIR resources and profiles.

StructureMap: Defines how data can be converted from one structure into another.

Subscription: Allows a system to receive notifications when relevant healthcare information changes.

Substance: Contains information about a chemical or biological substance.

SubstanceNucleicAcid: Provides structural information about DNA or RNA substances.

SubstancePolymer: Contains information about polymer substances.

SubstanceProtein: Contains information about protein substances.

SubstanceReferenceInformation: Provides reference details used to identify a substance.

SubstanceSpecification: Contains detailed information and specifications about a substance.

SubstanceSourceMaterial: Describes the original material from which a substance comes.

SupplyDelivery: Records the delivery of medical equipment or supplies.

SupplyRequest: Records a request for medical equipment or supplies.

Task: Helps track healthcare activities that need to be completed.

TerminologyCapabilities: Shows which terminology-related functions a FHIR server supports.

TestReport: Contains the results of FHIR system testing.

TestScript: Defines the steps to follow when testing a FHIR system.

ValueSet: Contains a selected group of codes that can be used for a particular purpose.

VerificationResult: Contains information about whether specific healthcare data has been verified.

VisionPrescription: Records a prescription for eyeglasses or contact lenses.

My Understanding

After going through the different FHIR resources, I understood that FHIR is not just about storing patient information. It also covers insurance, billing, medications, medical research, scheduling and different activities involved in healthcare systems.

Some of these resources were familiar from the Synthea patient data I worked with in my previous assignment.

Reference: https://hl7.org/fhir/R4/resourcelist.html
