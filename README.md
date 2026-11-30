
# CoEvolve Atlas

### Connecting microbial genomes to Earth's geochemistry

[![forthebadge](https://forthebadge.com/images/badges/powered-by-coffee.svg)](https://forthebadge.com)
[![forthebadge](https://forthebadge.com/images/badges/built-with-science.svg)](https://forthebadge.com)

[![giovannellilab](https://img.shields.io/badge/BY-Giovannelli_Lab-blue)](https://www.donatogiovannelli.com)
[![funded-by-erc](https://img.shields.io/badge/Funded%20by-ERC-ff6400.svg)](https://erc.europa.eu/homepage)
[![project-coevolve](https://img.shields.io/badge/Project-ERC%20CoEvolve-000fa9.svg)](https://www.coevolve.eu/)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

<!-- Add collection logo here -->

<!-- Activate DOI badges after Zenodo deposition:
[![Atlas DOI](https://zenodo.org/badge/DOI/ATLAS_DOI.svg)](https://doi.org/ATLAS_DOI)
[![Sequence DOI](https://zenodo.org/badge/DOI/SEQUENCE_DOI.svg)](https://doi.org/SEQUENCE_DOI)
-->

The **CoEvolve Atlas** is an integrated collection of prokaryotic metagenome-assembled genomes (MAGs) and associated geochemical, geological and environmental data from subsurface and geothermal ecosystems worldwide.

Developed within the ERC-funded [CoEvolve project](https://www.coevolve.eu/), the Atlas brings together microbial genomic diversity and the physicochemical properties of the environments from which these genomes were recovered. The collection provides a resource for investigating microbial ecology, metabolic diversity, microbial evolution, biogeochemistry and the coevolution of the geosphere and biosphere.

The CoEvolve Atlas is maintained as an open, versioned scientific resource designed to support reproducible research, comparative genomics and the integration of microbial genomic and Earth science data.

## Collection overview

The CoEvolve Atlas integrates the following data:

- Metagenome-assembled genomes (MAGs).
- Predicted protein sequences for individual MAGs.
- Genome quality metrics and taxonomic assignments.
- Sampling site and sample metadata.
- Geographical and geological information.
- Geochemical and environmental measurements.
- Metagenomic sequence accession numbers and associated identifiers, where available.

All MAGs were reconstructed using [GeoMosaic](https://github.com/giovannellilab/Geomosaic), a modular and reproducible metagenomic analysis framework developed by the Giovannelli Lab.

## Data availability and releases

The CoEvolve Atlas is distributed through two complementary and independently versioned Zenodo records.

### 1. CoEvolve Atlas — MAG Sequence Collection

The MAG Sequence Collection contains the nucleotide sequences and predicted protein sequences of the genomes included in the Atlas.

| Data | Format |
| --- | --- |
| MAG nucleotide sequences | FASTA (`.fna`) |
| Predicted protein sequences | FASTA (`.faa`) |
| Sequence inventory and MAGs metadata | Tabular |

The sequence collection is archived independently of the associated metadata and environmental data, allowing genomic data to be updated or expanded without requiring the simultaneous revision of all other data layers.

**Zenodo record:** Pending initial release.

### 2. CoEvolve Atlas — Integrated Data Collection

The Integrated Data Collection contains the versioned contents of this GitHub repository, including:

- Sampling site and sample metadata.
- Geochemical and environmental datasets.
- Geological and geographical information.
- Sequence identifiers, accession numbers and references.

Each release of the Integrated Data Collection references a specific version of the MAG Sequence Collection through its version-specific Zenodo DOI.

Together, the two records constitute the complete CoEvolve Atlas.

**Zenodo record:** Pending initial release.

## Current release

| Component | Version | DOI |
| --- | --- | --- |
| CoEvolve Atlas — Integrated Data Collection | Pending | Pending |
| CoEvolve Atlas — MAG Sequence Collection | Pending | Pending |
| Associated data publication | In preparation | Pending |

## Repository structure

The repository provides the metadata and environmental data layers of the Atlas, together with the documentation and references required to retrieve and use the genomic sequences.

The large nucleotide and protein sequence archives are hosted on Zenodo rather than directly within GitHub.

All data layers are linked through consistent identifiers for genomes, samples and sampling sites, enabling the integration of genomic, geochemical and environmental information.

Detailed descriptions of the individual data tables, their variables, units and identifiers will be provided with the initial release.

## Genome reconstruction and quality control

Metagenomic sequence processing, assembly, binning, genome quality assessment and annotation were performed using the GeoMosaic workflow.

The main analytical steps include:

- Read quality control and trimming using fastp.
- Metagenomic assembly using MEGAHIT.
- Read mapping and coverage estimation using Bowtie2.
- Metagenomic binning using MetaBAT2, SemiBin2 and MaxBin2.
- Integration and refinement of genomic bins using DAS Tool.
- Genome quality assessment using CheckM.
- Taxonomic classification using GTDB-Tk.
- Protein-coding gene prediction using Prodigal.

The collection includes MAGs with estimated completeness of at least 50% and estimated contamination of no more than 10%.

Detailed methodological information, software versions and analytical parameters are described in the associated data publication.

The GeoMosaic workflow is openly available at:

https://github.com/giovannellilab/Geomosaic

## Versioning

The CoEvolve Atlas follows an independent versioning scheme for its genomic and associated data collections.

This allows the correction, expansion and revision of metadata, geochemical measurements and environmental information without requiring a new release of unchanged genomic sequences. Similarly, the MAG Sequence Collection can be expanded or revised independently.

Every integrated Atlas release identifies the exact version of the MAG Sequence Collection with which it is associated.

Release versions follow a `MAJOR.MINOR.PATCH` convention:

- **MAJOR:** substantial revisions to the collection, data structure or analytical framework.
- **MINOR:** addition of genomes, samples, measurements, annotations or other data.
- **PATCH:** corrections and minor improvements that do not substantially alter the structure of the collection.

For reproducible analyses, users should retrieve and cite the version-specific Zenodo records corresponding to the data used in their work.

The GitHub repository represents the actively maintained collection, while Zenodo provides immutable, citable snapshots of individual releases.

## Citation

If you use the CoEvolve Atlas in your research, please cite the associated data publication and the Zenodo release corresponding to the version of the collection used in your analysis.

> Giovannelli et al. The CoEvolve metagenome and MAG collection from subsurface and geothermal ecosystems. In preparation.

When using genomic sequences independently of the integrated environmental dataset, please also cite the corresponding release of the MAG Sequence Collection.

Full citation information and BibTeX entries will be provided with the initial public release.

## License

The CoEvolve Atlas is distributed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

The license permits sharing, adaptation and redistribution of the collection, including commercial reuse, subject to the applicable attribution requirements.

Project logos and institutional visual identities are excluded from this license.

Any software distributed alongside the collection is subject to its respective software license.

## Changelog

### Unreleased

- Established the CoEvolve Atlas repository.
- Defined the independent release architecture for genomic sequences and associated environmental data.
- Preparation of the initial MAG Sequence Collection.
- Preparation and quality control of sample metadata, geochemical and environmental datasets.

<!--
### v1.0.0 — YYYY-MM-DD

Associated MAG Sequence Collection: v1.0.0
Atlas DOI:
Sequence DOI:

- Initial public release of the CoEvolve Atlas.
- Number of MAGs:
- Number of metagenomes:
- Number of samples:
- Number of sampling sites:
- Geographical coverage:
-->

## Acknowledgements

The CoEvolve Atlas is the result of the collective work of the CoEvolve project consortium and its collaborators, including researchers involved in field expeditions, sample collection, laboratory analyses, sequencing, bioinformatics and data integration.

This work was supported by the European Research Council (ERC) under the European Union's Horizon 2020 research and innovation programme, Grant Agreement No. 948972 — ERC-2020-STG — CoEvolve.

## Contact

For questions, corrections, suggestions or issues related to the collection, please use the GitHub Issues section of this repository.

**Project PI:** Donato Giovannelli

**Email:** donato.giovannelli@unina.it

**Project website:** https://www.coevolve.eu/

**Giovannelli Lab:** https://www.donatogiovannelli.com/
