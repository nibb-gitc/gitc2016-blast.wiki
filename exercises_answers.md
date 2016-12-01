# Exercise answers

解答例

## ex 4-1: mapping cDNA/EST to a genome

```
makeblastdb -in dmel-all-chromosome-r6.13.fasta -dbtype nucl -parse_seqids
blastn -query Dmel_nos-PA.nuc.fasta  -db dmel-all-chromosome-r6.13.fasta -evalue 1.0e-20 -outfmt 6
```

（発展）さらに、結果テーブルを座標でソートするとよいだろう。

## ex 4-2: mapping a PacBio read to a genome

```
makeblastdb -in buchnera.genome.fasta -dbtype nucl -parse_seqids
blastn -query pacbio_example.fa -db buchnera.genome.fasta -outfmt 6  -evalue 1.0e-20 -soft_masking yes -task blastn
```

## ex 4-3: compare two closely related genome

```
blastn -query buchnera_Mp.genome.fasta -db buchnera.genome.fasta -outfmt 6 -task dc-megablast -evalue 1.0e-20 | sort -k7,7n
```

## ex 4-4: BLASTP homolog candidate search

```
makeblastdb -in Cele.T00019.pep  -dbtype prot -parse_seqids

blastp -query ScATGgenes.aa.fasta -db Cele.T00019.pep -evalue 10 

```

## ex 4-5: BLASTX: annotating RNA-seq de novo assembled contigs

```
blastx -db T00030.pep -query Trinity_Mcra_120.fa -outfmt 6 -evalue 1.0e-5 -max_target_seqs 1 
```

## ex 4-6: tblastn: mapping proteins to a genome

```
tblastn -query Ec_dnak.pep.fasta -db buchnera.genome.fasta
```

## ex 4-7: blastn: CRISPR off-target check

```
blastn -db dmel-all-chromosome-r6.13.fasta -query yCRISPR.fas  -task blastn -outfmt "6 std qseq sseq" -ungapped
```