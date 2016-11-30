# Exercises

特に記載の無い限り、queryやdbのデータファイルは ~/data/ 以下に。スクリプトは ~/scripts/ に置いてあります。（Mac, bias4 ともに）。

解析は、data, scripts ディレクトリの下でおこなうのではなく、それぞれのexerciseごとにディレクトリをつくって、その下で作業すると良い。

## ex 4-1: mapping cDNA/EST to a genome

blastn の練習。キイロショウジョウバエのnos遺伝子のORFの配列が手元にある。この遺伝子が、ゲノム上のどこにあるのか、また、エクソン／イントロン構造はどのようになっているのか、を知りたい。blastn を使って明らかにせよ。

* query: Dmel_nos-PA.nuc.fasta
* db: dmel-all-chromosome-r6.13.fasta

Q1: 何番染色体にありますか？

Q2: エクソンはいくつありますか？

## ex 4-2: mapping a PacBio read to a genome
blastn の練習。バクテリア Buchnera aphidicola のゲノムを解読するために、一分子DNAシーケンサー PacBio　のロングリードの配列データを得た。pacbio_example.fa はその1つのリードである。ゲノムにマッピングせよ。

ヒント：PacBioのリードは正確性が低いことで知られている。このことを念頭にオプションを設定するとよい。

* query: pacbio_example.fa
* db: buchnera.genome.fasta

Q1: BLASTの結果から、このPacBio read の塩基の正確性はおおよそどれくらいといえるか。

Q2: PacBio read の端から端までがgenomeにマップされているだろうか。リード長の何％がアラインされているだろうか。

Q3: (option) アライメントを見て、pacbio readの特性について議論せよ。

## ex 4-3: compare two closely related genome

（やや難）

近縁な2つのバクテリアゲノムの全長をアライメントする。buchnera.genome.fasta はエンドウヒゲナガアブラムシの共生バクテリアの全長ゲノムである。buchnera_Mp.genome.fasta　はモモアカアブラムシの共生バクテリアの全長ゲノムである。この２つをアライメントせよ。

Q1: 全体の何％がアライメントされたか？

Q2: アラインされた部分では、average identityは？

Q3: blastnの-taskオプションを変えて結果がどう変わるか。blastn以外のblastも使えないか考えてみよう。


## ex 4-4: BLASTP homolog candidate search

## ex 4-5: BLASTX: annotating RNA-seq de novo assembled contigs

## ex 4-6: tblastn: mapping proteins to a genome

## ex 4-7: blastn: CRISPR off-target check
