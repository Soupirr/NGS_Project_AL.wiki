## General introduction

Advances in next-generation sequencing (NGS) have profoundly transformed the study of bacterial genomes and the analysis of the molecular mechanisms involved in pathogenicity. By combining genomic, transcriptomic, and functional approaches, it is now possible to accurately identify the genetic determinants that enable a microorganism to adapt to harsh environments, such as human blood.

This project fits into this context and is based on the analysis of data from the article “RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum.” The main objective is to understand how Enterococcus faecium, an opportunistic antibiotic-resistant bacterium, adapts its metabolism to survive and multiply in human serum.

## Biological context

Enterococcus faecium is a commensal bacterium of the human gastrointestinal tract, but certain strains have become major nosocomial pathogens. These strains are frequently involved in bloodstream infections in hospitalized and immunocompromised patients, and often exhibit high resistance to antibiotics, particularly vancomycin.

Survival in the blood represents a significant biological challenge. Human serum is a nutrient-poor environment, particularly lacking in free nucleotides and readily assimilable carbon sources. To adapt to this environment, the bacterium must profoundly reprogram its metabolism and mobilize specific biosynthetic pathways.

## Objectives of the reference study

The reference study aims to identify:
- genes whose expression is altered when E. faecium grows in human serum,
- genes essential for survival and growth in this environment,
- key metabolic pathways involved in virulence.

To do this, the authors combine:
- a complete genome assembly (chromosome and plasmids),
- RNA-seq analysis to study gene expression,
- Tn-seq analysis to identify genes essential for growth in serum.

The sequencing data used in this study are publicly available under accession number PRJEB19025.

## Objectives of our project

In this project, we reuse public data associated with the study in order to reproduce and understand part of the bioinformatic analysis performed by the authors. More specifically, our work consists of:
- assembling and evaluating a reference genome of E. faecium,
- preprocessing RNA-seq data (quality control and trimming),
- aligning RNA-seq reads to the assembled genome,
- quantifying gene expression,
- performing an analysis of the bacterium's resistance genes.

## Wiki Organization

This Wiki documents the entire project using a reproducible scientific approach. It includes:
- a detailed summary of the article,
- the project plan,
- a description of the bioinformatics methods and tools used,
- an interpretation of the results obtained,
- a conclusion on the methodological and biological issues associated with the project.

The ultimate goal is to demonstrate an understanding of NGS data, bioinformatics tools, and the biological mechanisms underlying the adaptation of E. faecium to human serum.