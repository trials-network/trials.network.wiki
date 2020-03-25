# Proof of Concept

## Editor Application
* API + Website + Mobile App
* Authentication/Authorization for write access, possibly per study site
* As a consideration inputing should be as fast as possible, with as little typing as possible, work well on mobile/tablet/desktop. Ideally Android/iOS/browser.

### Form for testing institution details
* Institution Name
* Address
* Principal Investigator

### Form for patient characteristics
* Patient-ID (this is translated to an anonymous patient ID)
* Sex
* DoB
* Etnicity
* Pre-existing conditions
* Pre-existing medications
* Allergies
* CovidSymptoms StartDate
* Hospitzlization Date

### Form for daily evolution 
* DateTime / Temperature
* DateTime / Oxygen level
* DateTime / BP
* DateTime / ...
* Covid19 Tests: DateTime / test-type / result
* Covid19 Staging: DateTime / Staging
* Covid19 Symptoms: DateTiem / Symptom
* Non-Covid19 Symptoms: DateTime / Symptom
* MedicalTreatement: DateTime / Treatment / Dose
* Non-MedicalTreatement: DateTime / Treatment (EG oxygen/ventilation/...)

## Data Browser and Analytics
* API + Website

### Access to detailed patient records.
* Filter on patient characteristics
* Records are anonymized  
* Web-based visualization of records + download

### Cube Browser
* Summary stats and charts given filters for various characteristics / desired measures/scores.
* Typical cube-browser style.
   
### Analytics to Identify Optimal Therapy

#### Scoring
* Scoring components:
  * Fatality rate
  * Rate of non-fatal severe complications
  * Delay in moving to worse pathology stages
  * Delay in moving to better pathology stages
  * Full recovery time
  * Penalisation for side effects (needs some weights for non-covid19 symptoms)
* Weighting of above to compute overall score TBC
* The above scores should be computed for buckets of "similar" patient characteristics/staging as well as for the overall score. Definition of similarity TBC.

#### Pairwise Therapy Stats:
* Traditional pairwise statistical test results (student's T & co): null hypothesis = therapy A > therapy B.
* Stats for Therapy A/B/Diff. 
* Stats for overal score with socre subcomponents
* Stats for each population bucket and aggregate.
* Stats: mean, median, stdev, max, min, t-student (for diff) ...

#### Groupwise Comparison
Comparison of n therapies/controls-set with n>2
Use appropriate (matrix/heatmap?) visualization TBC

#### Overall Analysis
Random forest / gradient boosting Vs therapy / patient characteristics / pathology staging
Visualization of results

#### Patient-Specific Optimal Therapy
Like above but limited to "similar" patients given filter on characteristics/staging for the selected subset of therapies.

# Authorizations (preliminary)

## Write Side

* Principal investigator per each site can assign editors/readers and edit the study site form
* Editors can fill patient forms

## Read Side

* All editors can access all records of their own site
* WHO can permission each study site to see each other data
* WHO can permission other institutions to access data

# Anonymization

Data should be anonymous. The association of the patient ID to the patient should be kept at study site level only.

E.G. we could generate a derived Anonymous Patient ID using the real patient name/ID and use the signature of that, performed with the as study site private key, as derived anonymous patient ID associated with the stored medical records.

Hence when filling the form, the real patient name/id is used at the study site, but only an anonymous ID is stored centrally.

Incidentally we could include a QR/Bar/Text reader to obtain the real patient name/ID and/or other measures.

## Study Site Storage

Some informations are kept only at study-site level being encrypted with the study site public key.

Information to be kept locally:

* Patient Names/IDs since the Anonymous Patient ID can be derived from those
* Patient Consents
* Any patient detail or imaging or file that could compromise anonymity if disclosed.


## Patient Consent Workflow

Even though patient data is anonymized, it is possible that workflows could be needed to manage and store consent. Possibly also at site level. This would be a separate extension.

See https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5676196.5/