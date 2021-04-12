# Objective

This wiki describes the work involved in generating a labelled document-classification dataset based on categories of types of disease research being performed and described in primary research articles. The labelled dataset will serve as a training dataset for classifying papers to describe the ‘state of research’ in the study of a particular disease. 

The goal of this work is to develop a categorization of different types of research used to study a given disease. It is important to note that at some level, the aggregated entities found in these papers (describing the biomedical phenomena being studied; the experimental methods being used; the findings of each paper) themselves comprise the features that form the basis of this classification. 
 
# Annotation rules

In order to create a high-quality corpus of labelled data, it is essential that entities are annotated consistently. Annotators must take into account the following rules: 

## Exclude Review Papers
We are only interested in primary research papers. Exclude all papers that provide general reviews. Note, that some papers may be considered systematic reviews that fall into the ‘Epidemiology’ category, but it is left to the discretion of the curator to identify that. 

## Prioritize the contribution of the original, scientific work performed in the paper. 
It is crucial that the label be based on the work that is being reported as performed by the authors, not any background information about the research field in general. Also, a single paper may mention several aspects of their work that overlaps with multiple categories. Please curate the main focus of the research work (i.e., if the authors emphasize a methodology, use one of the method-based tags; if the authors mention a potential application drug target in passing but their work is mainly concerned with mechanism, focus on that).  

# Curation Workflow

![Workflow](https://lucid.app/publicSegments/view/5d0ed198-b03e-4bf0-8a0e-cb313609c5d0/image.jpeg)