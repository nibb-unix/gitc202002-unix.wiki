### 復習問題４ クオリティコントロールとNGS 基本ツール

```~/data/5_ngs``` に移動せよ 

```2D2L_rep1_R1.fastq``` と ```2D2L_rep1_R2.fastq``` ファイルはアラビドプシスの発芽・緑化後の芽⽣えをサンプリング、ライブラリー作製した paired-end read (76base x2) の RNA-Seq の⽣リードの fastq ファイルである。これを⽤いて、以下のパラメータを参考にし、paired-endでの ```cutadapt``` にかけよ。

```
-q 30
-O 7
-m 50
-a AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC
-A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATC
```

1.
    1. ```cutadapt``` のlog を⾒て、pass したpair 数、quality trim されたbase 数を調べよ。
    1. ```cutadapt``` 処理前後の fastq ファイルを ```less``` コマンド等で⾒⽐べよ
    1. ```wc``` コマンドで ```cutadapt``` 前後のread 数を調べよ。
    1. ```cutadapt``` 処理前後の fastq ファイルを ```fastqc``` にかけ、```cutadapt``` 処理による、低品質配列が除かれていることを確認せよ。

1. ```seqkit``` を使ってリードファイル ```ecoli.2.fastq```  ```ecoli.3.fastq``` の statistic 情報を確認せよ。