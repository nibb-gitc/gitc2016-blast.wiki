## 実習手順1: クエリ配列集合を分割して並列にBLAST実行する

1. 生物情報解析システムにログインする

   `% ssh bias4.nibb.ac.jp`

1. 実習用ディレクトリに移動

    `% cd data`

1. ファイルの確認

 * ファイル sce: 出芽酵母ゲノム中のタンパク質配列
 * ファイル spo: 分裂酵母ゲノム中のタンパク質配列

4. クエリをsce、データベースをspoとして検索する。まずBLASTインデックスを作成する

    `% makeblastdb –in spo –dbtype prot –parse_seqids`

5. スクリプトsplit_seq.plを使って配列を分割する

    `% ./split_seq.pl sce`

6. query_sce というディレクトリとqsub_blast.shというファイルができていることを確認する

7. スクリプトファイル qsub_blast.sh をqsub_blast.sce-spo.sh という名前に変更する （注意：テキストから変更）

    `% mv qsub_blast.sh qsub_blast.sce-spo.sh`

8. qsub_blast.sce-spo.sh を編集する。検索対象DB名をspoに変更する

    `DB=spo`

7. ジョブをサブミットする

    `% qsub –q blast qsub_blast.sce-spo.sh`

8. qstat でジョブの実行状況を確認

9. 終了したらblastout_sceというディレクトリの中に結果ファイルができていることを確認。それらのファイルを一つのファイルにまとめる

    `% cat blastout_sce/sce.blast.* > sce-spo.blast`


 
## 実習手順2: 双方向ベストヒットによるオーソログ解析

実習手順1の結果sce-spo.blast を用いる。

1. bit-score （12カラム目）の順にソートする

    `% sort –k 12,12nr sce-spo.blast > sce-spo.blast.sorted`

2. 双方向ベストヒットをとる

    `% ./bbh.pl sce-spo.blast.sorted > sce-spo.bbh`

2. 双方向ベストヒットをとる（条件を緩めたバージョン）

    `% ./bbh2.pl sce-spo.blast.sorted >sce-spo.bbh2`

3. sce-spo.bbh2の結果をクラスタリングする

    `% ./slink.pl sce-spo.bbh2 > sce-spo.oclust`

4. タイトルをつける

    `% ./add_title.pl –fasta_files=sce.spo sce-spo.oclust > sce-spo.oclust_title`
 
