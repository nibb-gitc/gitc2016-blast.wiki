## 実習手順1: クエリ配列集合を分割して並列にBLAST実行する

1. 生物情報解析システムにログインする

        % ssh NAME@bias4.nibb.ac.jp

NAME はそれぞれのユーザー名

1. 実習用ディレクトリ ex_ortholog を作成してそこに移動する。本実習で使用するPerl スクリプトをscriptsディレクトリから、データを dataディレクトリから、それぞれコピーまたはシンボリックリンクする。

        % mkdir ex_ortholog
        % cd ex_ortholog
        % cp ~/scripts/*.pl .
        % ln -s ~/data/{sce,spo} .

1. 配列ファイルの確認

 * ファイル sce: 出芽酵母ゲノム中のタンパク質配列
 * ファイル spo: 分裂酵母ゲノム中のタンパク質配列

4. クエリをsce、データベースをspoとして検索する。まずBLASTインデックスを作成する

        % makeblastdb –in spo –dbtype prot –parse_seqids

5. スクリプトsplit_seq.plを使って配列を分割する

        % ./split_seq.pl sce

6. query_sce というディレクトリとqsub_blast.shというファイルができていることを確認する

7. スクリプトファイル qsub_blast.sh をqsub_blast.sce-spo.sh という名前に変更する （注意：テキストから変更）

        % mv qsub_blast.sh qsub_blast.sce-spo.sh

8. qsub_blast.sce-spo.sh を編集する。

        emacs qsub_blast.sce-spo.sh

    検索対象DB名をspoに変更する
    ~~~
    DB=spo
    ~~~

7. ジョブをサブミットする　（本コース専用のblastキューを使う）

        % qsub –q blast qsub_blast.sce-spo.sh

8. qstat でジョブの実行状況を確認

9. 終了したらblastout_sceというディレクトリの中に結果ファイルができていることを確認。それらのファイルを一つのファイルにまとめる

        % cat blastout_sce/sce.blast.* > sce-spo.blast


 
## 実習手順2: 双方向ベストヒットによるオーソログ解析

実習手順1の結果sce-spo.blast を用いる。

1. bit-score （12カラム目）の順にソートする

        % sort –k 12,12nr sce-spo.blast > sce-spo.blast.sorted

2. 双方向ベストヒットをとる

        % ./bbh.pl sce-spo.blast.sorted > sce-spo.bbh

2. 双方向ベストヒットをとる（条件を緩めたバージョン）

        % ./bbh2.pl sce-spo.blast.sorted >sce-spo.bbh2

3. sce-spo.bbh2の結果をクラスタリングする

        % ./slink.pl sce-spo.bbh2 > sce-spo.oclust

4. タイトルをつける

        % ./add_title.pl –fasta_files=sce.spo sce-spo.oclust > sce-spo.oclust_title

## おまけ: DomClust のデモ

1. http://mbgd.genome.ad.jp/domclust から domclust.tgz をダウンロード

2. ダウンロードしたファイルを適当なディレクトリの下にコピーして展開、コンパイル

        % mkdir test_domclust
        % cd test_domclust
        % tar xvf domclust.tgz
        % cd domclust
        % make
        % make test   （テストデータを使った実行テスト）

3. build_inputの下に、サンプルデータとして、myco (Mycoplasma3種の遺伝子配列のFASTA形式ファイル) が置いてある。これを使ってオーソログクラスタリングを実行してみよう。
 
        % cd build_input
        % make              （総当たりblastの実行, 結果をdomclust入力ファイルへ変換）
        % make clustering   （クラスタリングの実行）

  クラスタリング結果が myco.clustout, そのツリー表示が myco.clustreeというファイルとして作成される。

4. FASTA形式の配列ファイル _file_ および、その総当たりBLAST検索結果 _file_.blast があるとき、これらのファイルをこのディレクトリにコピーして make NAME=_file_ clusteringとすると、クラスタリングを実行できる (BLAST結果がない場合はBLAST検索が行われる）。たとえば、演習問題2で作成する出芽酵母遺伝子sceの総当たりBLAST検索結果を使って、以下のようにパラログクラスタリングを行うことができる。

        % cp ~/ex_ortholog/sce .
        % cp ~/ex_ortholog/sce-sce.blast sce.blast
        % make NAME=sce clustering