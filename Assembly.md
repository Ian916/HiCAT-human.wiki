`assembly` module is used to annotate centromere HOR from assemblies.

### Usage

```
python HiCAT_human.py assembly -a INPUT_ASSEMBLY_DIR -as ASSEMBLY_SAMPLE_FILE [-ms MIN_SIMILARITY] [-mh MAX_HOR_LEN] [-sp SHOW_HOR_NUMBER] [-sn SHOW_HOR_MIN_REPEAT_NUMBER] [-th THREAD]
```

### Input

* `INPUT_ASSEMBLY_DIR` should contain the fasta format assembly file and corresponding fai file of each sample.

  ```
  assembly1.fasta
  assembly1.fasta.fai
  assembly2.fasta
  assembly2.fasta.fai
  ```

  The name of chromosomes in assembly file should start with 'chr'.

  ```
  >chr1
  ACGTACGTACGTCAGATCTACGCATAGTGTGCTA...
  >chr2
  CACAGTGGTGGTGTGGGTTACTACACA...
  ```

* `ASSEMBLY_SAMPLE_FILE`  should be a text file record one sample name per line.

```
assembly1
assembly2
```

### Output

For each chromosome of each sample, alpha satellite sequences and Lastz result are generated. The annotation results of each chromosome are in `censeq` directory.

```
+ chr.cen.fa (input_fasta.1.fa): chromosome-specific alpha satellite sequence
+ chr.region.xls:the continuous regions in chr.cen.fa
+ final_decomposition.tsv: the result of stringdecomposer.
+ hor.repeatnumber.xls: the repeat number of HORs.
+ out_block.sequences: block sequence.
+ out_all_layer.xls: the annotation in all layer. Label "top" represent this region is in top layer. Label "cover" represent this region is covered by a top layer region.
+ out_top_layer.xls: the annotation in top layer. 
+ out_monomer_seq.xls: monomer sequence of chromosome-specific alpha satellite sequence
+ out_monomer.fa: sequence and location of each monomer
+ out_final_hor.xls: HOR patterns.
+ out_hor.raw.fa: HOR DNA sequences. Each sequence named as HORname::start-end::strand.
+ out_hor.normal.fa: Normalized HOR DNA sequence.
+ pattern_static.pdf: Bar plot of HOR repeat number.
+ pattern_static.xls: HOR repeat number.
+ plot_pattern.pdf: the location distribution of HOR annotation.
```

