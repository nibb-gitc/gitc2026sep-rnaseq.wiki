## Windows WSLでの環境構築

* RNA-seq入門で使用する各ソフトウェアを、Windows10,11 で使用するための設定方法です。
* 使用したディストリビューションは Ubuntu 24.04.2 LTS です。
* ダウンロードするだけのソフトウェアなどについては、ここの例ではパスを通していません。
    * 必要に応じてパスが通っている場所にコピーするか、```~/bin``` ディレクトリを作ってコピーした上に ```~/.bash_profile``` を編集してバスを通す などの操作をしてください。
    * 常にカレントディレクトリを気にしながら作業しましょう

***

0. WSLとWindowsのディレクトリ位置

* WSLを起動するとカレントディレクトリが /mnt/c/Users/(Windowsのユーザー名） になります。<br>これはWindowsでいうところの 「C:\ユーザー\ユーザー名」 にあたります。<br>
* WSLでのホームフォルダは /home/ユーザー名 であり、起動時のカレントディレクトリとは異なります。

* lsコマンドで確認すると、デスクトップやダウンロードが見えます。<br>
Windowsのデスクトップに置いたファイルをWSLで扱いたい場合、以下のディレクトリを参照します。<br>
```
/mnt/c/Users/ユーザー名/Desktop/
```
1. Ubuntuの更新

* WSL上で以下のコマンドを順番に実行します。
```
sudo apt update
sudo apt dist-upgrade  #（更新されたファイルをDLしてアップデートします。時間がかかる場合があります）
```

2. 続けて各種ソフトウェアのインストール
```
sudo apt install ncbi-blast+
sudo apt install diamond-aligner
sudo apt install bowtie2
sudo apt install samtools
sudo apt install cutadapt
sudo apt install salmon
sudo apt install stringtie
sudo apt install hisat2
```

3. [stringtie](https://github.com/gpertea/stringtie) のページに行き、 ```prepDE.py``` をクリック、「Raw」ボタンを押してからブラウザの「ページを別名で保存」してダウンロードする。 ```prepDE.py3``` も同様にダウンロードしておく。


4. [gffread](https://github.com/gpertea/gffread) を ```git``` および ```make``` コマンドでインストール
* 同じ gffread ディレクトリ内にインストールされます
```
git clone https://github.com/gpertea/gffread
cd gffread
make release
```

5. [gffcompare](https://github.com/gpertea/gffcompare) を ```git``` および ```make``` コマンドでインストール
* 同じ gffcompare ディレクトリ内にインストールされます
```
git clone https://github.com/gpertea/gffcompare
cd gffcompare
make release
```
6. Perlのパッケージ管理ソフト：[CPAN](https://www.cpan.org/) のインストール
```
sudo perl -MCPAN -e shell
　（問いかけにはすべてyesをタイプしてEnterキーを押す）
```
7. 以下はCPANを起動した状態、 ```cpan[1]>``` というプロンプトが出ている状態で実行すること。出ていない場合は、```sudo perl -MCPAN -e shell``` と実行してCPANを起動する
* TransDecoder に必要な ```Escape.pm``` パッケージをインストール
```
cpan[1]> install URI::Escape
```
* CPAN を終了
```
cpan[2]> q
```

8. [TransDecoder](https://github.com/TransDecoder/TransDecoder/wiki) を ```git```コマンドでダウンロードしておく
* ダウンロードしたディレクトリ内の```TransDecoder.LongOrfs``` と ```TransDecoder.Predict``` がそのままソフトウェアとなる
```
git clone https://github.com/TransDecoder/TransDecoder
(cd TransDecoder)
```

9. [seqkit](https://github.com/shenwei356/seqkit/releases/tag/v0.15.0) から seqkit_linux_amd64.tar.gz をダウンロードして解凍する。
* 下記のコマンドで```seqkit```ソフトウェアができる
```
 tar zxvf seqkit_linux_amd64.tar.gz
```

10. [NCBI SRA toolkit](https://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=software) から Ubuntu Linux64 bit architecture をダウンロードして解凍する。
* 下記のコマンドでできる ```sratoolkit.3.4.1-ubuntu64/bin``` の下にソフトウェアができる

```
tar zxvf sratoolkit.3.4.1-ubuntu64.tar.gz
# 自分がダウンロードしたバージョンを確認し、適宜変更すること
```

11. [Trinityrnaseq](https://github.com/trinityrnaseq/trinityrnaseq/wiki)
* このアプリケーションはパソコンでの動作を推奨しませんのでインストールは不要です

### 以降のソフトのインストールはオプションとします。PCの容量等を確認して適宜インストールをお願いします。

12. [BUSCO](https://busco.ezlab.org/) をインストール　**4GBの空き容量が必要です**

* 先にAugustusのインストール

```
sudo apt install augustus augustus-data augustus-doc
```

* BUSCOに必要なpythonライブラリをインストール

```
sudo apt install python3-pip
sudo pip3 install pandas
sudo pip3 install biopython
sudo pip3 install sepp
```

* BUSCO インストール

```
cd
git clone https://gitlab.com/ezlab/busco.git
cd busco/
python3 setup.py install
```

* 上記まで完了した状態で、```~/busco/bin/busco``` が buscoのアプリケーションです


13. [eggnog-mapper](https://github.com/eggnogdb/eggnog-mapper ) のインストール　**50GBの空き容量が必要です。**
* pip3 をインストール
```
sudo apt install python3-pip
```

14. pip3 で eggnog-mapper をインストール（依存関係にある numpy, biopython, psutil も自動でインストールされます）
```
pip3 install eggnog-mapper
```

15. eggnog-mapper のデータを保存するディレクトリとして、```${HOME}/eggnog-mapper-data``` を作成し、環境変数 EGGNOG_DATA_DIR を設定
```
mkdir ${HOME}/eggnog-mapper-data
export EGGNOG_DATA_DIR="${HOME}/eggnog-mapper-data"
```

16. 以下のページから download_eggnog_data.py を保存して実行

* https://raw.githubusercontent.com/eggnogdb/eggnog-mapper/master/download_eggnog_data.py

```
python3 download_eggnog_data.py
```

17. InterProScan　**80GBの空き容量が必要です**
* インストール方法をここでは解説しません。
* [Installation requirements](https://interproscan-docs.readthedocs.io/en/v5/InstallationRequirements.html) を見て余裕があればインストールしてみてください。