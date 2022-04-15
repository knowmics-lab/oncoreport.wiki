# The Report
OncoReport goal is the production of a therapy report which describes all the possible annotation for the patients mutation.
It employes several databases permitting the creation of a precision medicine therapy for the patient.

![immagine](https://user-images.githubusercontent.com/57007795/163543139-4829d077-320b-46d7-b2ed-eaa0ceaf1bfd.png)

When the analysis finish the user can both visualize the report from the app or download the zip of the report. 
After the unzip of the folder, to visualize the report it is necessary to click on "index".

The report is composed by four principal section and by "other details".
![immagine](https://user-images.githubusercontent.com/57007795/163543515-19b9dd0e-055a-45f0-a57d-d58cc3e334e5.png)

**Theraputic indications**

![immagine](https://user-images.githubusercontent.com/57007795/163544477-8e6b3d1c-d7b1-4ff2-a0a6-ffb777da80b2.png)


In this section it is possible to find two tables, the first one with mutations which have clinical impact. These mutations have an evidence level that goes from Validated association, to clinical evidence arriving to FDA approved drugs. The second table is called ***other evidences*** it includes all the mutations that have as evicence level "Case study", "Preclinical evidence" and so on. This means that the evidence it is not already used in clinical context.

In both tables the user will find the **name of the gene and the variants** which have been found mutated in the patient, the **drugs** associated with this specific mutation. The presence of more than one drug per row indicates the use of these drugs in combination. 
The **evidence type**, so if the evidence is:
* predictive and so associated with a drug that can bring a response;
* Diagnostic, this undeline the impact of the mutation on the patient;
* Prognostic, the impact of a vatiant on the patient's disease;
* Predisposing, the possibility that the variant predispose the patient to the illness;
* Oncogenic, a somatic variant that it is involved in tumor pathogenesis;
* Functional, if the variant causes or not alteration to the function of the protein producted by the gene.
This information is taken from the two databases used to create this section, CIViC and Cancer Genome Interpreter (CGI).
The **Clinical Significance** changes when the evidence type change. For our purpose the most interesting are:
* Sensitivity/Response that it is associated with the possible response of the patient to the treatment with that specific drug for that specific mutation
* Resistance, the resistant to the treatment with the specific drugs in presence of that mutation. 
* Adverse Response to the drug treatment
* Reduced Sensitivity when the patients respond to the treatment, but not in the best way possible.
**Type** of mutation which can be somatic or germline.
**Details**, when details about that evidence exists the user can click on the plus and arrive to the subsection ***Clinical Evidence Details*** where it is possible to find information about the evidence and the study of that evidence. 
![immagine](https://user-images.githubusercontent.com/57007795/163546083-c46f0124-87f1-481c-941f-d2fed8197b32.png)

**Trials** Clicking on trials the users can reach the "ClinicalTrials.gov" page where they will find all the existing trials for the drug-variant combination.
**References**
**Score**
**AIFA**, **EMA**, **FDA**
**Publication year**
 




