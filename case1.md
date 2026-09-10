# Case study 1: Transcript-based RNA-seq pipeline

last updated: September 10, 2026

Copyright: Shuji Shigenobu <shige@nibb.ac.jp> (NIBB)

## Pipeline overview

* 受講生: 本練習問題は、RCCSのLinux環境で解析する。
* 聴講生: [解析用ソフトウェアを自身のPCにインストールする方法](https://github.com/nibb-gitc/gitc2025sep-rnaseq/wiki/Mac_app) を参考に、自身の端末で作業を行う。

この練習問題では、トランスクリプトーム参照型RNA-seq解析の基本的なパイプラインを学ぶ。具体的なスクリプトやコマンドを実行しながら、RNA-seqリードからの発現量推定と発現変動解析までの一連の流れを学習する。

実験デザイン：シロイヌナズナ *Arabidopsis thaliana* を明条件（L）と暗条件（D）で育て、それぞれ3個体からRNAを抽出した（3 biological replicates）。Illumina TruSeq kitを用いてRNA-seqライブラリを作製し（ライブラリの平均長200 bp、SD = ±50 bp）、Illumina MiSeqで76 bp single-end sequencingを行った。本解析では、明条件と暗条件（L vs D）の間で発現量が異なる遺伝子を同定する。

解析の流れは以下の通りである。

1. リードを参照トランスクリプトームに対応づけ、発現量を推定する
   - 使用するソフトウェア：Salmon

2. 発現変動解析を行う
   - 使用するソフトウェア：edgeR

## Setup

RCCSのLinux環境で作業する。RCCSにsshでログインし、`case`ディレクトリを作成して、その中で解析を行う。

```
$ mkdir case1
$ cd case1
```

### Software

本解析に必要なソフトウェアは以下の通り。

* salmon, R, edgeR, 

### Data set

データは以下のディレクトリにある。

[~/gitc/data/EX/case1/]
```
data/
└── EX
    └── case1
        ├── Athaliana_167_TAIR10.transcript_primaryTranscriptOnly.fa.gz
        ├── IlluminaReads
        │   ├── D1_R1.fastq
        │   ├── D2_R1.fastq
        │   ├── D3_R1.fastq
        │   ├── L1_R1.fastq
        │   ├── L2_R1.fastq
        │   └── L3_R1.fastq
        └── merge_salmon_quant.rb
```

## Prepare reference transcripts

トランスクリプトーム参照型RNA-seq解析では、どの配列セットをリファレンスとして用いるかが重要である。ここでは、JGIのPhytozome ([https://phytozome.jgi.doe.gov/pz/portal.html](https://phytozome.jgi.doe.gov/pz/portal.html)) から取得した `Athaliana_167_TAIR10.transcript_primaryTranscriptOnly.fa.gz` をリファレンスとして使用する。このファイルには、1遺伝子につき代表的なtranscriptが1つ収録されている。複数のsplicing isoformを含むリファレンスと比べて、発現量をgene単位で扱いやすく、得られた結果の解釈やその後の解析も比較的単純になる。

```bash
$ cp ~/gitc/data/EX/case1/Athaliana_167_TAIR10.transcript_primaryTranscriptOnly.fa.gz ./
$ gunzip Athaliana_167_TAIR10.transcript_primaryTranscriptOnly.fa.gz
```
解凍したreference transcriptファイルに、いくつのtranscriptが含まれているか確認しておこう。

```bash
# 方法１
$ grep "^>" Athaliana_167_TAIR10.transcript_primaryTranscriptOnly.fa |wc

# 方法２
$ seqkit stats Athaliana_167_TAIR10.transcript_primaryTranscriptOnly.fa

# => 結果
file              format  type  num_seqs     sum_len  min_len  avg_len  max_len
Athaliana_....fa  FASTA   DNA     27,416  40,622,613       21  1,481.7   16,347
```
## Prepare Illumina read files

6つのIllumina readファイルが ~/gitc/data/EX/case1/IlluminaReads/ に保存されている。

まず、ls コマンドを使ってファイル名やファイルサイズを確認する。

```bash
$ ls -lh  ~/gitc/data/EX/case1/IlluminaReads/
total 486M
-rw-r--r-- 1 shige analyins 77M Mar  1  2018 D1_R1.fastq
-rw-r--r-- 1 shige analyins 68M Mar  1  2018 D2_R1.fastq
-rw-r--r-- 1 shige analyins 88M Mar  1  2018 D3_R1.fastq
-rw-r--r-- 1 shige analyins 97M Mar  1  2018 L1_R1.fastq
-rw-r--r-- 1 shige analyins 82M Mar  1  2018 L2_R1.fastq
-rw-r--r-- 1 shige analyins 77M Mar  1  2018 L3_R1.fastq
```

次に、それぞれのFASTQファイルに何本のreadが含まれているか確認する。

```bash
$ seqkit stats ~/gitc/data/EX/case1/IlluminaReads/*fastq
# => output
file                            format  type  num_seqs     sum_len  min_len  avg_len  max_len
data/EX/case1/IlluminaReads/D1_R1.fastq  FASTQ   DNA    382,799  29,047,372       51     75.9       76
data/EX/case1/IlluminaReads/D2_R1.fastq  FASTQ   DNA    336,384  25,474,502       51     75.7       76
data/EX/case1/IlluminaReads/D3_R1.fastq  FASTQ   DNA    436,695  33,107,457       51     75.8       76
data/EX/case1/IlluminaReads/L1_R1.fastq  FASTQ   DNA    485,913  36,864,248       51     75.9       76
data/EX/case1/IlluminaReads/L2_R1.fastq  FASTQ   DNA    407,812  30,943,819       51     75.9       76
data/EX/case1/IlluminaReads/L3_R1.fastq  FASTQ   DNA    382,669  28,988,314       51     75.8       76
```

## Mapping Illumina Reads to Reference and quantification 

Salmonを使って、RNA-seq readsをreference transcriptomeに対応づけ、各transcriptの発現量を推定する。

### Build salmon index

まず、reference transcriptomeからSalmonのindexを作成する。この作業は同じreferenceを使用する限り、一度行えばよい。

```
$ salmon index -t Athaliana_167_TAIR10.transcript_primaryTranscriptOnly.fa -i At.reference_transcripts.salmon.idx -k 31
```

(発展)　この演習では、解析の基本的な流れを理解することを目的として、transcript配列のみからindexを作成する。一方、実際のRNA-seq解析では、ゲノム配列をdecoyとして加えた decoy-aware index を用いることが推奨されている。これにより、transcriptと類似したゲノム領域への誤ったmappingを抑えることができる。decoy-aware indexingの具体的な方法はこちら => [case1-supp](https://github.com/nibb-gitc/gitc2025sep-rnaseq/wiki/case1-supp)


### Salmonによる発現量推定

まず例として、`D1_R1.fastq` の発現量推定を行う。

```
$ salmon quant -i At.reference_transcripts.salmon.idx \
    -l A \
    -o salmon_out_D1 \
    -p 2 \
    -r ~/gitc/data/EX/case1/IlluminaReads/D1_R1.fastq
```

ここでは、RNA-seq readsをreference transcriptomeに対応づけ、各transcriptの発現量を推定している。

解析結果は、-o で指定した出力ディレクトリ salmon_out_D1/ に保存される。主な結果は quant.sf に出力される。中身を確認しておこう。

```
$ less salmon_out_D1/quant.sf
```

同様に、6つすべてのRNA-seq readファイルについて発現量推定を行う。

```
$ salmon quant -i At.reference_transcripts.salmon.idx -l A -o salmon_out_D1 -p 2 -r D1_R1.fastq
$ salmon quant -i At.reference_transcripts.salmon.idx -l A -o salmon_out_D2 -p 2 -r D2_R1.fastq
$ salmon quant -i At.reference_transcripts.salmon.idx -l A -o salmon_out_D3 -p 2 -r D3_R1.fastq
$ salmon quant -i At.reference_transcripts.salmon.idx -l A -o salmon_out_L1 -p 2 -r L1_R1.fastq
$ salmon quant -i At.reference_transcripts.salmon.idx -l A -o salmon_out_L2 -p 2 -r L2_R1.fastq
$ salmon quant -i At.reference_transcripts.salmon.idx -l A -o salmon_out_L3 -p 2 -r L3_R1.fastq
```

# edgeRによる発現変動解析

## カウント行列の作成

Salmonによる発現量推定の結果は、サンプルごとに別々の `quant.sf` ファイルに保存されている。edgeRで複数サンプルを比較するために、各サンプルのカウントデータを1つの行列にまとめる。

edgeRによる発現変動解析では、TPMではなくカウントデータを入力として用いる。ここでは、各 `quant.sf` の `NumReads` カラムを取り出し、サンプル間で結合する。

`NumReads` は、各transcriptに由来するとSalmonが推定したread数である。multimapping readsなどは確率的に各transcriptへ割り当てられるため、小数値をとることがある。

複数のSalmon出力をまとめるには、`salmon quantmerge` サブコマンドを使う。ここでは、結果を `salmon_quant.txt` というファイルに出力する。

`salmon quantmerge` の基本的な使い方は以下の通りである。


```bash
$ salmon quantmerge --column numreads -o OUTPUT --quants DIR1 DIR2 ...
```

* --column：抽出するカラムを指定する。今回は NumReads を使用するため、numreads を指定する。
* -o：出力ファイル名を指定する。
* --quants：quant.sf を含むSalmonの出力ディレクトリを指定する。複数のディレクトリをスペースで区切って列挙する。

6サンプルの NumReads を1つのファイルにまとめる。

```bash
$ salmon quantmerge --column numreads -o salmon_quant.txt \
    --quants salmon_out_D1 salmon_out_D2 salmon_out_D3 \
    salmon_out_L1 salmon_out_L2 salmon_out_L3
```

出力された salmon_quant.txt の中身を確認しよう。

```bash
$ head salmon_quant.txt
Name	salmon_out_D1	salmon_out_D2	salmon_out_D3	salmon_out_L1	salmon_out_L2	salmon_out_L3
AT5G67620.1	0	0	0	0	0	1
AT5G67580.1	5.02	5	2.202	11	5.289	8
AT5G67550.1	0	0	0	0	0	0
AT5G67540.2	2	3	3	7	2	3
AT5G67520.1	2	2	0	0	3	0
AT5G67490.1	2	8	10	14	11	11
AT5G67460.1	0	0	1	0	0	0
AT5G67450.1	0	0	1	0	1	3
AT5G67440.1	3	2	9	15	10	5
...
```

各行がtranscript、各列がRNA-seqサンプルに対応するカウント行列が作成されたことを確認する。


## Data check and scatter plot

本格的な発現変動解析に進む前に、まずカウントデータを簡単に確認しておく。

以下の解析はR環境で行う。ここではRをローカル環境で実行するため、RCCS上で作成した `salmon_quant.txt` を `scp` でローカルPCにコピーする。

[from your computer]

UNIX環境

```
$ scp XXX@ccfep.ims.ac.jp:{PATH_TO_CASE1}/salmon_quant.txt ./
```

### Import data into R

Rを起動し、カウントデータを読み込む。

```R
> library(edgeR)
> dat <- read.delim("salmon_quant.txt",  row.name=1)
> head(dat)
            salmon_out_D1 salmon_out_D2 salmon_out_D3 salmon_out_L1
AT1G01010.1             6             5             5             0
AT1G01020.1             2             3            10             4
AT1G01030.1             2             2             0             0
AT1G01040.2            11            22             9             8
AT1G01050.1            22            17            12            35
AT1G01060.1             0             1             2             1
            salmon_out_L2 salmon_out_L3
AT1G01010.1             4             1
AT1G01020.1             2             8
AT1G01030.1             0             5
AT1G01040.2            10            10
AT1G01050.1            28            15
AT1G01060.1             0             1
```

カラム名の salmon_out_ は冗長なので削除し、D1, D2, L1 などのサンプル名に変更する。

```R
> new.colnames <- sub("salmon_out_", "", colnames(dat))
> colnames(dat) <- new.colnames
> head(dat)
              D1 D2     D3 L1     L2 L3
AT5G67620.1 0.00  0  0.000  0  0.000  1
AT5G67580.1 5.02  5  2.202 11  5.289  8
AT5G67550.1 0.00  0  0.000  0  0.000  0
AT5G67540.2 2.00  3  3.000  7  2.000  3
AT5G67520.1 2.00  2  0.000  0  3.000  0
AT5G67490.1 2.00  8 10.000 14 11.000 11
```

これで、各行がtranscript、各列がサンプルに対応するカウント行列が準備できた。

### Scatter plot

サンプル間の発現パターンをscatter plotで比較してみよう。

```R
(example of scatter plot)
> plot(dat$D1 + 1, dat$D2+1, log="xy")

(example of all-vs-all scatter plot)
> pairs(dat+1, log="xy")

(example of comparison between D1vsD2 and D1vsL1)
> par(mfrow=c(1,2))
> plot(dat$D1 + 1, dat$D2+1, log="xy")
> plot(dat$D1 + 1, dat$L1+1, log="xy")
```

同じ条件のbiological replicates同士と、異なる条件のサンプル間で、点の分布にどのような違いがあるか観察してみよう。

## Prepare data for edgeR analysis

```R
> library(edgeR)

> category <- c("D", "D", "D", "L", "L", "L")

# カウントデータとグループ情報から、edgeRの DGEList オブジェクトを作成する。
> D <- DGEList(dat, group=category) 
```

## TMM normalization

TMM法を用いてサンプル間のnormalizationを行う。

```R
> D <- normLibSizes(D, method="TMM")
```

注）古いedgeR ver.3系では、normLibSizes() の代わりに calcNormFactors() を使用する。

計算結果を確認する。

```
> D$samples                                
   group lib.size norm.factors
D1     D   232200    1.0893989
D2     D   211877    1.0862693
D3     D   237463    1.0644724
L1     L   362196    0.9139904
L2     L   316769    0.9179276
L3     L   328381    0.9462179
```

TMM normalization後のCPMを計算し、タブ区切りテキストファイルとして出力する。

```R
> D.cpm.tmm <- cpm(D, normalized.lib.size=T)
> write.table(D.cpm.tmm, file="cpm.tmm.txt", sep="\t", quote=F)
```

### MA plot and MDS plot

plotSmear (edgeRに含まれるMA描画ツール) でMA plotを描いてみよう。

```
plotSmear(D, pair=c("D", "L")
```

MDS plotを用いると、サンプル間の発現パターンの類似性を概観できる。

```R
plotMDS(D)
```
同じ条件のbiological replicatesが互いに近く配置されるか、また明条件（L）と暗条件（D）のサンプルがどのように分離するかを確認してみよう。

MDS plotでは点と点の距離がサンプル間の違いを表す。各軸そのものに、あらかじめ特定の生物学的意味が与えられているわけではないことに注意する。

## Differential expression analysis

edgeRでは、RNA-seqのカウントデータを負の二項分布でモデル化する。まず、biological replicates間のばらつきを表すdispersionを推定する。

```R
> D <- estimateDisp(D)                # estimate common dispersion and tagwise dispersion
```

推定されたdispersionを確認する。

```R
> D$common.dispersion
[1] 0.02764591
> summary(D$tagwise.dispersion)
   Min. 1st Qu.  Median    Mean 3rd Qu.    Max.
0.02070 0.03587 0.11010 0.10972 0.18205 0.29842
```

次に、暗条件（D）と明条件（L）の発現量を比較する。

```
> de <- exactTest(D, pair=c("D", "L"))
```

この指定では比較方向は L - D となる。したがって、
- 正の logFC：明条件（L）で発現が高い
- 負の logFC：暗条件（D）で発現が高い
ことを意味する。

発現変動が大きい遺伝子を確認する。

```
> topTags(de)                               
Comparison of groups:  L-D
                 logFC    logCPM        PValue           FDR
AT1G29920.1   8.145632 11.100253 1.362386e-151 3.719586e-147
AT3G21720.1  -6.078798 11.918235 9.810673e-147 1.339255e-142
AT2G34430.1  10.908939 10.819305 1.224629e-139 1.114494e-135
AT1G29910.1   6.309143 11.393867 2.486223e-134 1.696972e-130
AT2G38530.1  -5.603057 11.855005 4.809343e-131 2.626094e-127
AT5G54770.1   6.694113 10.885557 2.535386e-123 1.153685e-119
AT5G54190.1 -10.105614  9.702486 2.362122e-121 9.212949e-118
AT2G34420.1   5.315564 12.663228 4.755532e-120 1.622944e-116
AT3G54890.1   5.145765 11.691668 4.676092e-116 1.418518e-112
AT4G14130.1  -6.105307  9.702112 4.758250e-103  1.299098e-99
```

## Export DE analysis result

全遺伝子の発現変動解析結果を、FDRを含むタブ区切りテキストファイルとして出力する。

```R
> de.sorted <- topTags(de, n=nrow(de$table))
> write.table(de.sorted$table, "de.txt", sep="\t", quote=F)
```


## Result evaluation

有意に発現変動している遺伝子がいくつあるか確認してみよう。

例えば、明条件（L）で暗条件（D）より2倍以上高発現し（`logFC > log2(2)`）、かつFDR < 0.01の遺伝子数は、以下のように求められる。

```R
> sum(de.sorted$table$FDR<0.01 & de.sorted$table$logFC > log2(2))
```

edgeRに含まれる decideTests() 関数を使うと、発現上昇、発現低下、有意差なしの遺伝子数をまとめて確認できる。

```R
> summary(decideTests(de, p.value=0.01, lfc=1))
         L-D
Down     504
NotSig 25891
Up       907
```

ここでは L - D の比較を行っているため、

- Up：LでDより発現が高い遺伝子
- Down：LでDより発現が低い遺伝子
- NotSig：指定した条件では有意な発現変動が認められない遺伝子

を表す。

lfc=1 は、絶対値で1以上のlog2 fold-change、すなわち2倍以上の発現差を条件としている。

注）edgeRのバージョンによって結果は多少異なる。古いedgeR ver.3系では decideTestsDGE() が使用される。

### Biological interpretation of DEGs

発現変動解析で上位に検出された遺伝子について、その生物学的な意味を調べてみよう。

`topTags()` の結果では、最上位の遺伝子は `AT1G29920.1` であった。

**Q. `AT1G29920` はどのような遺伝子だろうか。NCBI Geneなどのpublic databaseを使って遺伝子機能を調べてみよう。**

NCBI Gene:
https://www.ncbi.nlm.nih.gov/gene/839870

`AT1G29920` は **CAB2 (chlorophyll A/B-binding protein 2)** をコードする遺伝子である。CAB2は、光化学系IIに付随するlight-harvesting complexの構成タンパク質であり、光合成に関与する。

今回の解析では `AT1G29920` のlogFCは正の大きな値を示しており、暗条件（D）よりも明条件（L）で強く発現している。光を受けた植物で光捕集に関わる遺伝子の発現が高くなるという結果は、生物学的にも妥当である。

このように、発現変動解析では統計的に有意な遺伝子を列挙するだけでなく、上位遺伝子の機能を調べ、実験条件と整合する変化が得られているかを確認することが重要である。


## Revision History

### 2026-9-10

* 文章をブラッシュアップ、補足説明を追加。edgeR ver.4 に沿った記述に更新。

### 2024-7-31

* 動作確認 on bias5 (salmon: v1.10.0; edgeR: v4.2.1)
* text minor updates

### 2024-2-26

* decoy-aware indexについての記述と、その解析方法について[[case1-supp]]を追加。

### 2023-2-25

* 動作確認 on bias5 (salmon: v1.8.0; edgeR: 3.32.1)

### 2022-8-28

* 動作確認＋minor update. salmon: v1.8.0; edgeR: 3.32.1

### 2022-2-26

* minor update. salmon v1.7.0

### 2021-9-11

* minor updates with the latest salmon (v1.4.0) / edgeR ()

### 2021-3-11

* minor changes. Salmon 1.4, R 4.0.4 今回のトレーニングコースの環境での実行結果を反映。

### 2021-3-10

* count table作成に、salmon quantmerge を使う方法へ変更。以前のrubyスクリプトの方法も記載は残してある。