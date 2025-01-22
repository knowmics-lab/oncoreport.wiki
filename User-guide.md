**OncoReport** allows users to easily generate rich reports to support clinical interpretation of variants and their association to prognosis and therapy. 

### Patients creation

After installing the app, it is possible to start immediately the analysis.
First of all, the user has to create a new patient using the "+" in the patients screen.
You can see from the image the specific of the patients page.


![immagine](https://github.com/user-attachments/assets/f439b440-c3c2-433f-b37a-e393a8ea7955)


The information needed to add a new patient are:
- The Patient's Code*
- Patient's First and Last Name*
- Patient's Age*
- Patient's Gender*
- Fiscal Number
- Email*
- Telephone
- City
- Primary Disease* The disease that the user wants to analyze
- Disease type
- Diagnosis Date
- T, the stage of the patient's tumor
- N, the lymph node number
- M, the presence or absence of metastasis


The information indicated with the asterisk are mandatory.

![immagine](https://github.com/user-attachments/assets/f337c326-6754-43ae-89f9-793c7c72831f)


After the patient creation, it is also possible to add information about other diseases of the patient and about the drugs already taken. 
In this way OncoReport is able to discover possible drug-drug interactions.

![immagine](https://github.com/user-attachments/assets/6e2140e2-a5eb-4ae2-b47f-26f8e1b1687d)

### Analysis creation

For each patient it is possible to add more than one analysis. 
At the end of each analysis we will have as output the logs, the report and an archive of the raw annotated output.

![immagine](https://github.com/user-attachments/assets/92500928-48a8-4eb8-b887-51e687bc8615)
![immagine](https://github.com/user-attachments/assets/3695861b-5957-4190-84a0-6e6115de2b0f)


The user needs to provide analysis sample code, analysis name, the type of analysis, the input type and the number of threads that are gonna be used by the machine. It is possible to upload fastq, bam, ubam or vcf files. The user has also the chance to choose between two human reference genomes: GRCh37 (hg19) and GRCh38 (hg38). The user has also to specify if the samples are paired end. 

It is possible to make two types of analysis:

1. **The Tumor vs Normal analysis**
It takes two inputs, a tumor sample and a normal sample. This analysis compare the two samples to remove all the germline mutation of the tumor sample. In this way the report will annotate only the somatic mutations. It is necessary to specify the "Depth filter" of the analysis.

![immagine](https://github.com/user-attachments/assets/351961d9-548f-4405-adf2-fe44d3995573)

2. **The Tumor only analysis** 
It takes only the tumor sample. This tumor sample can originate both from a solid biopsy or a liquid biopsy. Here is necessary to specify both the "Depth filter" for variant calling and the "Allele Fraction Filter". The latter it is needed to split the somatic mutations from the germline ones since we do not have the normal samples. We suggest to use Less and equal to 0.3 for liquid biopsy and Less and equal to 0.4 for solid biopsy.

![immagine](https://github.com/user-attachments/assets/395faf08-834a-413e-ae89-fd218f97d738)
