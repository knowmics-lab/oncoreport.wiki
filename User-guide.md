**OncoReport** allows users to easily generate rich reports to support clinical interpretation of variants and their association to prognosis and therapy. 

### Patients creation

After installing the app, it is possible to start immediately the analysis.
First of all, the user should create a new patient using the "+" in the patients screen.
You can see from the image the specific of the patients page.


![immagine](https://user-images.githubusercontent.com/57007795/151526164-a1d0842f-474f-47f1-a13d-0ac3ca3f3a0f.png)


The information necessary to add a new patient are:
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


The information indicated with the asterisk must be added!

![immagine](https://user-images.githubusercontent.com/57007795/151539525-c646d215-331a-4c0a-a682-f529a2b7a03c.png)


After the patient creation, it is also possible to add information about other diseases of the patient and about the drugs already taken. 
In this way we permit to OncoReport to discover possible drug-drug interactions.

![immagine](https://user-images.githubusercontent.com/57007795/151528305-9143aa13-792c-4ca7-8285-539f54bef7ff.png)

### Analysis creation

For each patient it is possible to add more than one analysis. 
At the end of each analysis we will have as output the logs, the report and an archive of the raw annotated output.

![immagine](https://user-images.githubusercontent.com/57007795/163541322-cf0b1d97-ec07-4e7a-b2e7-12e239ef91f8.png)


The user need to provide analysis sample code, analysis name, the type of analysis, the input type and the number of threads that are gonna be used by the machine. It is possible to upload fastq or bam or ubam or vcf files. The user have also the possibility to choose between two human reference genome: GRCh37 (hg19) and GRCh38 (hg38). It is needed to specify if the samples are paired end. 

It is possible to make two types of analysis:

1. **The Tumor vs Normal analysis**
It takes two inputs, a tumor sample and a normal sample. This analysis compare the tumor sample with the normal sample to remove all the germline mutation of the tumor sample. In this way the report will annotate only the somatic mutations. It is necessary to specify the "Depth filter" of the analysis.

![immagine](https://user-images.githubusercontent.com/57007795/163542443-6697a1a1-286b-4858-88bd-4857209059e8.png)

2. **The Tumor only analysis** 
It takes only the tumor sample. This tumor sample can originate both from a solid biopsy or a liquid biopsy. Here is necessary to specify both the "Depth filter" for variant calling and the "Allele Fraction Filter". The latter it is needed to split the somatic mutations from the germline ones since we do not have the normal sample. We suggest to use Less and equal to 0.3 for liquid biopsy and Less and equal to 0.4 for solid biopsy.

![immagine](https://user-images.githubusercontent.com/57007795/163542014-429af5aa-f23d-41ad-bfe5-3035976af255.png)
