## 演習問題解答

### 演習問題1

1)

  1. sceに対するBLASTインデックスの作成

        % makeblastdb –in sce –dbtype prot –parse_seqids

  2. ローカルの計算機で直接実行する場合は以下を実行（4スレッド使用）

        % blastp –db sce –query spo –outfmt 6 –evalue 0.001 –num_threads 4 > spo-sce.blast

  3. クラスタ計算機で実行する場合は以下の手順を実行

    1. split_seq.plを使ってspoファイルを分割する

            % ./split_seq.pl spo

    2. qsub_blast.sh をファイル名 qsub_blast.spo-sce.shに変更。編集して、検索対象DB名をsceにする。

    3. ジョブをサブミットする

            % qsub –q blast qsub_blast.spo-sce.sh

    4. 終了したら結果をまとめる

            % cat blastout_spo/spo.blast.* > spo-sce.blast

  4. 結果ファイルの行数をカウント

        % wc sce-spo.blast spo-sce.blast
          32049  384588 2480991 sce-spo.blast
          31897  382764 2468963 spo-sce.blast
          63946  767352 4949954 合計

2) 

  1. スコア順にソート

        % sort –k 12,12nr spo-sce.blast > spo-sce.blast.sorted

  2. 双方向ベストヒットをとる

        % ./bbh.pl spo-sce.blast.sorted > spo-sce.bbh

  3. 双方向ベストヒットをとる（条件を緩めたバージョン）

        % ./bbh2.pl spo-sce.blast.sorted >spo-sce.bbh2

  4. sce-spo.bbh2の結果をクラスタリングする

        % ./slink.pl spo-sce.bbh2 > spo-sce.oclust

  5. タイトルをつける

        % ./add_title.pl –fasta_files=sce.spo sce-spo.oclust > spo-sce.oclust_title

3)

  1. 1カラム目と2カラム目を入れ替える。出力のフィールドセパレータ(OFS)は、awkではデフォルトではスペースなので、はじめにそれをタブ（"\t"）に変更する。

        % awk 'BEGIN{OFS="\t"}{print $2,$1,$3,$4,$5,$6,$7,$8,$9,$10,$11,$12}' spo-sce.blast > spo-sce.blast.rev

  2. ２つのファイルを連結

        % cat sce-spo.blast spo-sce.blast.rev > sce-spo.blast.concat

  3. sortとawkを使った解。まず1カラム目と2カラム目（＝2つのエントリー名）、次いでスコアの降順でソートする。1カラム目と2カラム目が前の行と同じ行はスキップし、それ以外の行を出力する。

        % sort –k 1,2 -k 12,12nr sce-spo.blast.concat | \
             awk '$1 != prev1 || $2 != prev2 {print; prev1=$1; prev2=$2}' > sce-spo.blast2

     sortのみを使った別解。ファイルをまずスコア順にソートし、次に1カラム目と2カラム目でソートし直すが、比較対象のカラムが同じ行については元のファイルの順序を維持し（安定ソート;オプション-s)、それらついては最初の行（すなわちスコアが最大の行）のみを出力する(オプション-u)

        % sort –k 12,12nr sce-spo.blast.concat | sort –k 1,2 –s –u > sce-spo.blast2

### 演習問題2

1) 

  1. sce に対するインデックスはすでに作成済み

  2. ローカルの計算機で直接実行する場合は以下を実行
            
        % blastp –db sce –query sce –outfmt “6 std qlen slen” –evalue 0.001 –num_threads 4 > sce-sce.blast

  3. クラスタ計算機で実行する場合はqsub用のバッチファイルの変数設定の部分を以下のように編集してからサブミットする。結果はblastout_sce-sceディレクトリに格納されるので、それらをまとめてsce-sce.blastとして保存する。
~~~
DB=sce
SEQDIR=query_sce
OUTPUTDIR=blastout_sce-sce
OPTIONS=(-outfmt “6 std qlen slen” -evalue 0.001)
~~~

  出力ファイルは、通常のタブ区切り出力の後、13カラム目以降にクエリの長さとサブジェクトの長さのカラムが加わっている。

2) awkで実行する場合。E-value, クエリカバレッジ、サブジェクトカバレッジの条件を満たす行のみを出力する。

      % awk '$12 <= 1e-10 && ($8-$7+1)/$13 >= 0.6 && ($10-$9+1)/$14 >= 0.6 {print}' blastout.sce-sce \
           > blastout.sce-sce.filtered


3) クラスタリング

      % ./slink.pl blastout.sce-sce.filtered > blasotut.sce-sce.hclust
      % ./add_title.pl –fasta_files=sce sce-sce.hclust > sce-sce.hclust_title