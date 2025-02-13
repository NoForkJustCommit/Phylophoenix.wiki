<h1 align="center">Welcome to the 🔥🌿🐦🔥 PhyloPHoeNIx wiki!</h1>

⁠PhyloPHoeNIx was built and is maintained by bioinformatians in the **CDC's [Division of Healthcare Quality Promotion (DHQP)](https://www.cdc.gov/ncezid/divisions-offices/about-dhqp.html?CDC_AAref_Val=https://www.cdc.gov/ncezid/dhqp/index.html)** to standardize surveillance of [antibiotic resistance threats](https://www.cdc.gov/antimicrobial-resistance/media/pdfs/antimicrobial-resistance-threats-update-2022-508.pdf), identification of novel resistance threats and support public health laboratories in their genomic analysis of these organisms.

PhyloPHoeNIx is a bioinformatics analysis pipeline built using [Nextflow](https://www.nextflow.io/), a workflow management language to run tasks across multiple compute infrastructures in a portable manner. It uses containers for each step making installation trivial and results highly reproducible. PhyloPHoeNIx is meant to be used in combination with DHQP's [🔥🐦🔥 PHoeNIx](https://github.com/CDCgov/phoenix/wiki/) as it takes as input a [PHoeNIx style output directory](https://github.com/CDCgov/phoenix/wiki/Running-PHoeNIx#output-file-structure) or samplesheet with the location of samples that have already be run through PHoeNIx. Both pipelines are designed for use with pathogens causing healthcare-associated bacterial infections. PhyloPHoeNIx is a comprehensive pipeline that performs:
- Automation of DHQP's iterative outbreak analysis (runs analysis on all samples and when --by_st is passed also separates isolates by ST and runs each group through the analysis).  
- SNV (single-nucleotide variant) matrix creation  
- Phylogenetic tree building  
- Reports the % core genome used the SNV determination  

The use of PhyloPHoeNIx and PHoeNIx together provide a standardized approach for identifying, characterizing and tracking potential relatedness of healthcare-associated bacterial pathogens, specifically for public health partners. DHQP supports CDC’s Antimicrobial Resistance Laboratory Network ([AR Lab Network](https://www.cdc.gov/antimicrobial-resistance-laboratory-networks/php/about/domestic.html)) mission to rapidly detect emerging and novel antimicrobial resistance threats. PhyloPHoeNIx was developed to advance these objectives. Specifically, it is meant to seamlessly integrate with its companion pipeline, PHoeNIx (Portable Healthcare Nextgen Informatics pipeline). PHoeNIx analysis includes quality control, assembly, taxonomic identification, sequence typing (MLST), plasmid replicons, antimicrobial resistance gene identification, and hypervirulence gene identification.

<div align="center">  
<img src="https://github.com/user-attachments/assets/eef5b998-abf7-44e7-93d9-2cb9529e9e9a" width="500">  
</div>  

CDC’s Antimicrobial Resistance Laboratory Network ([AR Lab Network](https://www.cdc.gov/antimicrobial-resistance-laboratory-networks/php/about/domestic.html)) mission is to rapidly detect emerging and novel antimicrobial resistance threats. PhyloPHoeNIx was developed to advance these objectives. Specifically, it is meant to seamlessly integrate with its companion pipeline, PHoeNIx (Portable Healthcare Nextgen Informatics pipeline). PHoeNIx analysis includes quality control, assembly, taxonomic identification, sequence typing (MLST), plasmid replicons, antimicrobial resistance gene identification, and hypervirulence gene identification.

PhyloPHoeNIx generates several files that are compatible with downstream visualization tools like [Microreact](https://microreact.org/). This pipeline is currently only available to run on CLI, but in the future support for Terra, Nextflow tower, and Illumina Connect Analysis will be added. Broad distribution of this tool will enhance both local public health capacity and national efficiency in utilizing whole genome sequencing (WGS) data for healthcare-associated infection (HAI) surveillance and investigation.

If you require assistance, please contact the DHQP Clinical and Environmental Microbiology Branch (CEMB) at HAISeq@cdc.gov. You can also contact us in the [Slack #phoenix-dev channel](https://staph-b-dev.slack.com/channels/phoenix-h-dev). Like PHoeNIx, PhyloPHoeNIx is a bioinformatics analysis pipeline built using [Nextflow](https://www.nextflow.io), a workflow tool to run tasks across multiple compute infrastructures in a portable manner. It uses containers making installation trivial and results highly reproducible. The [Nextflow DSL 2](https://www.nextflow.io/docs/latest/dsl2.html) implementation of this pipeline uses one container per process which makes it easier to maintain and update software dependencies. 

We highly encourage collaboration and welcome feedback on DHQP’s 🔥🌿🐦🔥 PhyloPHoeNIx pipeline. However, if you choose to fork the code, you are assuming responsibility for that new fork. The DHQP Clinical and Environmental Microbiology Branch does not guarantee the performance or results of any pipelines or scripts that have been forked or copied from this repo.  

Credits: 
* Jill Hagey [@jvhagey](jvhagey.github.io)
* Nick Vlachos [@nvlachos](https://github.com/nvlachos)
* Thao Masters [@masters-thao](https://github.com/masters-thao)
* Alyssa Kent [@Alyssa-Kent](https://github.com/Alyssa-Kent)

At the heart of this pipeline is a program called [SNVPhyl](https://snvphyl.readthedocs.io/en/latest/) written by Aaron Petkau (@apetkau). There are stand-alone versions of SNVPhyl written for [Nextflow](https://github.com/phac-nml/snvphylnfc), [Galaxy](https://github.com/phac-nml/snvphyl-galaxy/), and [WDL](https://github.com/Kincekara/SNVPhyl_Terra). For documentation on SNVPhyl see the following links.

- [SNVPhyl Paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5628696/)
- [SNVPhyl Documenation](https://phac-nml.github.io/irida-documentation/administrator/galaxy/pipelines/phylogenomics/)
