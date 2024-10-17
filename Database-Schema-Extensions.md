**Flu-GLUE** extends GLUE's [**core schema**](https://github.com/giffordlabcvr/Flu-GLUE/wiki/Project-Data-Model) through the incorporation of additional fields in the sequence table, as well as several custom tables.

Schema extensions for **Flu-GLUE** are defined in **[this project build file](https://github.com/giffordlabcvr/Flu-GLUE/blob/main/glue/build/core/fluSchemaExtensions.glue)**.

## Fields added to 'sequence' table

| Parameter               | Type      | Definition                                                            |
|-------------------------|-----------|-----------------------------------------------------------------------|
| _full_name_              | VARCHAR   | Full name of the virus this sequence is derived from                   |
| _gb_primary_accession_   | VARCHAR   | Primary GenBank accession number                                       |
| _gb_accession_version_   | VARCHAR   | GenBank accession number with version                                  |
| _gb_create_date_         | DATE      | GenBank creation date of the sequence                                  |
| _gb_update_date_         | DATE      | Date of the most recent GenBank update                                 |
| _length_                 | INTEGER   | Length of the sequence                                                 |
| _pubmed_id_              | VARCHAR   | PubMed ID of the manuscript associated with this sequence              |
| _species_                | VARCHAR   | Virus species                                                         |
| _gb_segment_             | INTEGER   | GenBank segment number                                                 |
| _rec_segment_            | VARCHAR   | Recognized segment, as assigned in Flu-GLUE                            |
| _rec_subtype_            | VARCHAR   | Recognized subtype specific to the segment                             |
| _variation_present_      | BOOLEAN   | Indicates if variations are present in the sequence                    |

## Fields included in 'isolate' table

The *isolate* table is linked to the main 'sequence' table via the sequence ID field. It contains information related to viral isolates, such as the species sampled, date, and location of sample.

| Parameter               | Type      | Definition                                                            |
|-------------------------|-----------|-----------------------------------------------------------------------|
| _isolate_id_            | VARCHAR   | Identifier for the virus isolate                                       |
| _iso_host_              | VARCHAR   | Scientific name of the host from which the virus was isolated          |
| _iso_source_            | VARCHAR   | Source material from which the isolate was obtained                    |
| _iso_country_           | VARCHAR   | Country where the virus was isolated                                   |
| _iso_region_            | VARCHAR   | Region within the country where the virus was isolated                 |
| _iso_year_              | INTEGER   | Year when the virus was isolated                                       |
| _iso_month_             | VARCHAR   | Month when the virus was isolated                                      |
| _iso_day_               | INTEGER   | Day when the virus was isolated                                        |
| _lab_host_              | VARCHAR   | Laboratory host used for propagation                                   |
| _cg_subtype_            | VARCHAR   | Subtype determined by computational genotyping                         |
| _gb_subtype_            | VARCHAR   | Subtype assigned in GenBank                                            |
| _complete_genome_       | BOOLEAN   | Indicates if the isolate contains a complete genome                    |

## Fields included in 'flu_replacement' table

The *flu_replacement* table contains data on amino acid replacements. Each row represents a specific replacement, along with its biochemical properties.

| Parameter                     | Type      | Definition                                                            |
|-------------------------------|-----------|-----------------------------------------------------------------------|
| _display_name_                 | VARCHAR   | Display name of the amino acid replacement                             |
| _codon_label_                  | VARCHAR   | Codon label (position) where the replacement occurs                    |
| _codon_label_int_              | INTEGER   | Codon position as an integer                                           |
| _reference_aa_                 | VARCHAR   | Reference amino acid                                                   |
| _reference_nt_                 | INTEGER   | Nucleotide position corresponding to the codon                         |
| _replacement_aa_               | VARCHAR   | Amino acid after the replacement                                       |
| _num_seqs_                     | INTEGER   | Number of sequences containing the replacement                         |
| _radical_hanada_category_i_    | BOOLEAN   | Hanada classification category I (true if radical)                     |
| _radical_hanada_category_ii_   | BOOLEAN   | Hanada classification category II (true if radical)                    |
| _radical_hanada_category_iii_  | BOOLEAN   | Hanada classification category III (true if radical)                   |
| _grantham_distance_double_     | DOUBLE    | Grantham distance between the reference and replacement amino acids     |
| _grantham_distance_int_        | INTEGER   | Grantham distance as an integer                                        |
| _miyata_distance_              | DOUBLE    | Miyata biochemical distance between the amino acids                    |
| _parent_feature_               | VARCHAR   | Parent feature where the replacement is located                        |
| _parent_codon_label_           | VARCHAR   | Codon label of the parent feature                                      |

## Fields included in 'host' table

The *host* table stores information about the host organisms from which the influenza viruses were isolated.

| Parameter               | Type      | Definition                                                            |
|-------------------------|-----------|-----------------------------------------------------------------------|
| _taxon_name_            | VARCHAR   | Scientific taxon name of the host                                      |
| _taxonomic_level_       | VARCHAR   | Taxonomic level (e.g., species, genus)                                 |
| _common_name_           | VARCHAR   | Common name of the host                                                |

## Links between tables

Flu-GLUE extends the core schema by linking several tables to represent relationships between sequences, isolates, hosts, and amino acid replacements:

| Link                      | From Table            | To Table                    | Type         |
|---------------------------|-----------------------|-----------------------------|--------------|
| _variation_               | `sequence`            | `flu_replacement_sequence`   | ONE_TO_MANY  |
| _flu_replacement_sequence_ | `flu_replacement`     | `flu_replacement_sequence`   | ONE_TO_MANY  |
| _isolate_                 | `isolate`             | `sequence`                   | ONE_TO_MANY  |
| _host_                    | `isolate`             | `host`                       | ONE_TO_ONE   |

* * * * *