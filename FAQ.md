### UNIX入門
#### ディレクトリのコピー

  * コピーしたいディレクトリ名の最後に「/」をつけると、そのディレクトリ内のファイルがコピーされ、ディレクトリそのものはコピーされない

#### ファイル名に任意の文字列を「含まない」ものを指定する

  * ```~/data/1_unix/fastq``` 内で、「MG」で始まり「mpos」を含まず、.fastqで終わるファイルのリスト

```
ls MG_[!mpos]*.fastq
MG_urine_1.fastq	MG_urine_2.fastq	MG_urine_3.fastq
```

#### cat の使いどころは？
 * cat コマンドで複数のファイルを指定し、出力先をリダイレクト「>」でファイル名にすれば、複数のファイルを結合することができる。```~/data/1_unix/exercise/``` にある「HUMAN」を含む fasta ファイルを結合して all_human.fasta というファイルを作成する。

```
cd ~/data/1_unix/exercise
cat *_HUMAN.fasta > all_human.fasta
```


#### Control-D と Control-C の違いは？

* Control-D はコマンドへの「入力の終わり」 (正確にはファイルの終わり、EOF = End Of File)　コマンドの途中で入力待ちの状態に「入力終了」を告げる
* Control-C は実行中のプロセスに割り込みシグナルを送ってプロセスを終了させる