`HiCAT-human` is a tool to automatically annotate centromere HOR patterns from both reads and assemblies of multiple human samples.

### Workflow

#### Data Preprocess

* For reads data preprocess, alpha satellite reads are extracted and classified into each chromosome with a pre-trained classifier.

* For assembly data preprocess, alpha satellite regions in each chromosome are detected using Lastz and then merged to obtain an alpha satellite array.

#### Annotation

* In annotation step, both alpha satellite reads and satellite arrays were transformed into block sequences using StringDecomposer and then into monomer sequences using monomer templates derived by HiCAT. Monomer sequences were used to derive HORs following a hierarchical tandem repeat mining (HTRM) approach.

#### Aggregation

* For HiFi reads, HORs with shifted and reversed units were grouped together with the same HOR pattern. HOR patterns were sorted by the total repeat number across all samples and named following the convention "M + rank + L + unit monomer length".
* For assembly, HOR pattern names are matched with HiFi reads.

### Usage

`HiCAT-human` consists of 4 modules,:

- `reads` reads data preprocess and annotation.
- `reads_aggregate` reads annotation results aggregation.
- `assembly`  assembly data preprocess and annotation.
- `assembly_match` assembly annotation results aggregation.