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

blastp の練習。

大隅先生は酵母のオートファジー遺伝子を13同定した。以下の、ScATGgenes.aa.fasta　は、その13の酵母オートファジータンパク質のアミノ酸配列である。これらオートファジー遺伝子の線虫ホモログを探索したい。Cele.T00019.pep は線虫の全タンパク質の配列セットである。ホモログを正確に同定するにはオーソログ解析を行う必要が有るが、今回は簡単のため、ベストヒットを「ホモログ候補」と見なす。

* query: ScATGgenes.aa.fasta
* db: Cele.T00019.pep

Q1: BLASTPの結果から、13の酵母に対応する線虫ホモログをそれぞれ列記せよ。

Q2: (option) Q1の結果を文献で確認せよ。http://www.wormbook.org/chapters/www_autophagy/autophagy.html

## ex 4-5: BLASTX: annotating RNA-seq de novo assembled contigs

（省略。実戦演習１で詳しく勉強する。）

## ex 4-6: tblastn: mapping proteins to a genome

ゲノムのアセンブルが完了した後、どこにどのような遺伝子がコードされているか遺伝子予測・アノテーションする戦略のひとつとして、近縁種の遺伝子をゲノムにマッピングする方法がある。ここでは、Buchneraのゲノムのどこにdnakがコードされているかを大腸菌の配列をもとに予測する。（ブフネラと大腸菌はともにγプロテオバクテリアに属する近縁なバクテリアである）。

* query: Ec_dnak.pep.fasta
* db: buchnera.genome.fasta


## ex 4-7: blastn: CRISPR off-target check

blastn応用例

キイロショウジョウバエ yellow geneをCRISPR/Cas9 ゲノム編集によりノックアウトするために、TTTTGGACACTGGAACCGNGG　をターゲットサイトとするsgRNAを設計した。off-targetがサイトがゲノム上のほかにないか調べたい。

* query: query: yCRISPR.fas
* db: dmel-all-chromosome-r6.13.fasta

***
[[解答例|exercises_answers]]