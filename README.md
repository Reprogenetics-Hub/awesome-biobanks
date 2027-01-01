# Awesome Biobanks [![Awesome](https://awesome.re/badge-flat.svg)](https://awesome.re)

A curated[^curation_details] list of awesome resources on biobanks[^definition_biobanks].

![](./assets/biobanks.jpg) [^image_attribution]

[^definition_biobanks]: (from Wikipedia, see citation at the bottom) A **biobank** is a type of [biorepository](https://en.wikipedia.org/wiki/Biorepository 'Biorepository') that stores biological samples — typically human [DNA](https://en.wikipedia.org/wiki/DNA 'DNA'), tissue, blood, or derived data — for use in research, usually linked to phenotypic and health-record information under [informed consent](https://en.wikipedia.org/wiki/Informed_consent 'Informed consent'). Population [biobanks](https://en.wikipedia.org/wiki/Biobank 'Biobank') recruit large [cohort studies](https://en.wikipedia.org/wiki/Cohort_study 'Cohort study') from the general population, while disease-specific and health-system biobanks link samples to clinical records. By coupling [genomics](https://en.wikipedia.org/wiki/Genomics 'Genomics') with deep phenotyping at scale, biobanks underpin modern genome-wide association studies, polygenic scores, and precision-medicine research. Access to individual-level data is generally controlled and granted to approved researchers. CITATION: Wikipedia contributors. "Biobank." Wikipedia. Accessed June 17, 2026..

[^curation_details]: This list follows specific scoping guidelines. **Population & National Biobanks** lists large general-population cohorts with genotype and phenotype data. **Health-System & Disease Biobanks** lists clinical and EHR-linked biobanks. **Birth & Developmental Cohorts** lists longitudinal mother-child and adolescent studies. **Reference & Aggregate Datasets** lists variation references and aggregate frequency resources. **Networks, Repositories & Standards** lists sample-repository networks and the bodies that set biobanking standards. **Data Access & Analysis Platforms** lists the cloud environments where biobank data is analyzed. **Catalogs & Directories** lists resources that index biobanks and cohorts. The downstream methods that consume biobank data are covered by awesome-genome-wide-association-studies and awesome-polygenic-scores.

[^image_attribution]: Image via Wikimedia Commons (CC BY 4.0), credit: Koidres. Source: <https://commons.wikimedia.org/wiki/File:Empty_sample_storage_cases_in_Estonia_Biobank.jpg>.

## Contents

- [Population & National Biobanks](#population--national-biobanks)
- [Health-System & Disease Biobanks](#health-system--disease-biobanks)
- [Birth & Developmental Cohorts](#birth--developmental-cohorts)
- [Reference & Aggregate Datasets](#reference--aggregate-datasets)
- [Networks, Repositories & Standards](#networks-repositories--standards)
- [Data Access & Analysis Platforms](#data-access--analysis-platforms)
- [Catalogs & Directories](#catalogs--directories)
- [People](#people)
- [Related Awesome Lists](#related-awesome-lists)
- [Code of Conduct](#code-of-conduct)

## Population & National Biobanks

- [UK Biobank](https://www.ukbiobank.ac.uk/)[^biobanks-uk-biobank] - Prospective cohort of about 500,000 participants with genotyping, exome and whole-genome sequencing, imaging, and linked health records; the dominant resource for human genetics.
- [FinnGen](https://www.finngen.fi/en) - Finnish founder-population biobank study linking genotypes to nationwide health registries; releases public summary statistics.
- [All of Us Research Program](https://allofus.nih.gov/)[^biobanks-all-of-us-research-program] - NIH program building a diverse cohort of one million+ US participants with whole-genome sequencing and EHR data.
- [Million Veteran Program](https://www.mvp.va.gov/) - US Department of Veterans Affairs mega-biobank linking genomics to longitudinal clinical data.
- [BioBank Japan](https://biobankjp.org/en/) - Large Japanese disease-based cohort enabling East-Asian genetics.
- [Estonian Biobank](https://genomics.ut.ee/en) - University of Tartu population biobank covering a large fraction of Estonian adults, with national health-record linkage.
- [China Kadoorie Biobank](https://www.ckbiobank.org/) - Half-million-participant prospective cohort across ten regions of China.
- [deCODE genetics](https://www.decode.com/) - Icelandic company pioneering population-scale genotype-phenotype discovery via national genealogy and health data.
- [Lifelines](https://www.lifelines.nl/) - Three-generation prospective cohort of ~167,000 people in the northern Netherlands.
- [Genes & Health](https://www.genesandhealth.org/) - Large community study of British-Bangladeshi and British-Pakistani people, an underrepresented-ancestry resource.

## Health-System & Disease Biobanks

- [Genomics England (100,000 Genomes)](https://www.genomicsengland.co.uk/) - NHS-linked whole-genome sequencing of rare-disease and cancer patients, now scaling further.
- [Geisinger MyCode](https://www.geisinger.org/mycode) - US health-system biobank linking exome sequencing to EHRs, with genomic return-of-results.
- [Vanderbilt BioVU](https://victr.vumc.org/biovu-description/) - DNA biobank linked to de-identified EHRs, a model for EHR-based genomics and PheWAS.
- [Mass General Brigham Biobank](https://www.massgeneralbrigham.org/en/research-and-innovation/participate-in-research/biobank) - Academic health-system biobank with consented samples linked to clinical data.
- [eMERGE Network](https://emerge-network.org/) - NHGRI network combining health-system biobanks to implement and evaluate genomic medicine.

## Birth & Developmental Cohorts

- [ALSPAC (Children of the 90s)](https://www.bristol.ac.uk/alspac/) - Avon Longitudinal Study of Parents and Children; a deeply phenotyped multigenerational birth cohort.
- [MoBa (Norwegian Mother, Father and Child Cohort)](https://www.fhi.no/en/ch/studies/moba/) - Large trio birth cohort enabling parent-of-origin and direct-genetic-effect studies.
- [ABCD Study](https://abcdstudy.org/) - Adolescent Brain Cognitive Development study; genotypes plus longitudinal cognition and imaging.
- [Generation R](https://generationr.nl/) - Rotterdam prospective birth cohort following children from fetal life onward.

## Reference & Aggregate Datasets

- [gnomAD](https://gnomad.broadinstitute.org/)[^biobanks-gnomad] - Genome Aggregation Database of population variant frequencies and constraint metrics.
- [1000 Genomes / IGSR](https://www.internationalgenome.org/) - Open catalog of human genetic variation; the International Genome Sample Resource maintains the data.
- [TOPMed](https://topmed.nhlbi.nih.gov/) - NHLBI whole-genome sequencing program providing a deep, diverse imputation reference panel.
- [Human Genome Diversity Project (HGDP)](https://www.internationalgenome.org/data-portal/data-collection/hgdp) - Reference panel sampling worldwide population diversity.
- [dbGaP](https://www.ncbi.nlm.nih.gov/gap/) - NCBI archive of individual-level genotype-phenotype study data under controlled access.
- [European Genome-phenome Archive (EGA)](https://ega-archive.org/) - Permanent archive for individual-level genetic and phenotypic data under controlled access.

## Networks, Repositories & Standards

- [BBMRI-ERIC](https://www.bbmri-eric.eu/)[^biobanks-bbmri-eric] - The European research infrastructure federating biobanks across member states.
- [ISBER](https://www.isber.org/) - International Society for Biological and Environmental Repositories; sets biobanking best practices.
- [Coriell Institute](https://www.coriell.org/) - Long-running biorepository distributing cell lines, DNA, and reference samples (incl. 1000G, HGDP).
- [NCI Biorepositories & Biospecimen Research (BBRB)](https://biospecimens.cancer.gov/) - US National Cancer Institute program setting biospecimen evidence-based best practices.
- [GA4GH](https://www.ga4gh.org/)[^biobanks-ga4gh] - Global Alliance for Genomics and Health; standards (e.g. htsget, Beacon, Phenopackets, DUO) for sharing genomic data.
- [IHCC](https://ihccglobal.org/) - International HundredK+ Cohorts Consortium coordinating large cohorts worldwide.

## Data Access & Analysis Platforms

- [UK Biobank Research Analysis Platform](https://www.ukbiobank.ac.uk/enable-your-research/research-analysis-platform) - DNAnexus-based cloud environment where UK Biobank genomic and phenotypic data are analyzed in place.
- [All of Us Researcher Workbench](https://www.researchallofus.org/data-tools/workbench/) - Controlled-tier cloud workbench for analyzing All of Us genomes and EHR data.
- [AnVIL](https://anvilproject.org/) - NHGRI Genomic Data Science Analysis, Visualization, and Informatics Lab-space (data brought to compute).
- [Terra](https://terra.bio/) - Cloud platform (Broad/Verily/Microsoft) used by AnVIL, All of Us, and others for biobank-scale analysis.

## Catalogs & Directories

- [BBMRI Directory](https://directory.bbmri-eric.eu/) - Searchable directory of European biobanks and their sample collections.
- [Maelstrom Research Catalogue](https://www.maelstrom-research.org/) - Catalogue and harmonization resource for epidemiological cohorts and their variables.
- [NCI Specimen Resource Locator](https://specimens.cancer.gov/) - Tool for locating biospecimen resources for cancer research.

## People

- [Daniel MacArthur](https://github.com/dgmacarthur) - Centre for Population Genomics. Founder of gnomAD and a leader in aggregate population resources.

## Related Awesome Lists

- [Awesome Genome-Wide Association Studies](https://github.com/O957/awesome-genome-wide-association-studies) - The discovery methods that biobanks power.
- [Awesome Polygenic Scores](https://github.com/O957/awesome-polygenic-scores) - Polygenic prediction built on biobank-scale data.
- [Awesome Reprogenetics](https://github.com/O957/awesome-reprogenetics) - Reproductive genetics drawing on biobank-derived evidence.
- [Awesome Complex Trait Genetics](https://github.com/MichelNivard/awesome-complex-trait-genetics) - Tools for complex-trait genetics analyzed in biobanks.
- [Awesome Bioinformatics](https://github.com/danielecook/Awesome-Bioinformatics) - General bioinformatics libraries, software, and data resources.
- [Awesome Public Datasets](https://github.com/awesomedata/awesome-public-datasets) - Topic-centric list of open datasets, including genomic and biomedical data.
- [Awesome Healthcare](https://github.com/kakoni/awesome-healthcare) - Open-source healthcare software, including EHR, OMOP common-data-model, and genomics tools used with health-system biobanks.
- [Awesome Bioethics](https://github.com/O957/awesome-bioethics) - Ethics of consent, data sharing, and human-subjects research underlying biobanking.

## Contributing

Notice anything missing that would be a good fit? If interested in contributing, please see the [contributing file](./CONTRIBUTING.md) for further direction.

If you find this list useful, please consider starring the repository.

## Code of Conduct

Please see the [code of conduct](./CODE_OF_CONDUCT.md).

[^biobanks-uk-biobank]: Access is via an approved-research application and analysis on the cloud Research Analysis Platform; see the [data showcase](https://biobank.ndph.ox.ac.uk/showcase/) for available fields.

[^biobanks-all-of-us-research-program]: Explicitly designed for ancestral diversity; individual-level analysis runs in the controlled-tier Researcher Workbench.

[^biobanks-gnomad]: Aggregate allele frequencies are open; gnomAD does not provide individual-level genotypes. Essential for variant interpretation and filtering.

[^biobanks-bbmri-eric]: Runs the pan-European BBMRI Directory and the Locator/Negotiator tools for finding and requesting samples.

[^biobanks-ga4gh]: Its standards underpin federated biobank data access; e.g. the Data Use Ontology (DUO) encodes consent-based access conditions machine-readably.
