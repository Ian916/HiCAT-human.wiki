`reads` module is used to annotate centromere HOR from PacBio HiFi reads data.

### Usage

```
python HiCAT_human.py reads -r INPUT_READS_DIR -rs READS_SAMPLE_FILE -o READS_OUTPUT_DIR [-th THREAD]
```

### Input

* `INPUT_READS_DIR` should contain the fasta format read file and corresponding fai file of each sample. 

```
sample1.fasta
sample1.fasta.fai
sample2.fasta
sample2.fasta.fai
```

* `READS_SAMPLE_FILE` should be a text file record sample name one sample per line.

```
sample1
sample2
```

### Output

For each sample, following output files (directories)  are generated:

```
chr_data
hicat_reads
merge.fa
merge.label.xls
SD
```

* `chr_data `contains the fasta format file of reads classified to each chromosome and the stringdecomposer result of them.

* `hicat_reads`contains the annotation results of reads on each chromosome.

```
+ out_all_layer.xls: the annotation in all layer. Label "top" represent this region is in top layer. Label "cover" represent this region is covered by a top layer region.
(read name, start in block sequence, end in block sequence, repeat number, pattern in monomer sequence format, HOR name, type)
SRR11292120.222 69      18435   9       3_1_2_5_6_4     R2L6    top
SRR11292120.222 239     1599    4       1_2     R1L2    cover
SRR11292120.222 2278    3637    4       1_2     R1L2    cover
+ out_top_layer.xls: the annotation in top layer. 
(read name, start in block sequence, end in block sequence, repeat number, pattern in monomer sequence format, HOR name)
SRR11292120.222 69      18435   9       3_1_2_5_6_4     R2L6
SRR11292120.222 18605   19624   3       1_2     R1L2
+ monseq.xls: monomer sequence of reads. 
+ out_final_hor.xls: HOR patterns.
+ out_hor.raw.fa: HOR DNA sequences. Each sequence named as HORname::readname-start-end::strand.
+ out_hor.normal.fa: Normalized HOR DNA sequence. We normalized the raw DNA sequence to one represent HOR. For example, 10_9_8_4_(7_6_5_4_7_6_5_4)_3_2_1 to 1_2_3_4_5_6_7_4_8_9_10 in CEN21.
```

* `merge.label.xls` contains all alpha satellite reads and the chromosomes they are classified to. 
* `merge.fa` contains the sequence of these reads.

* `SD` contains the stringdecomposer result.