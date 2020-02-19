1. 
    1. ```h <- women[,1] * 2.54```
    1. ```w <- women[,2] * 0.454```
    1. ```women2 <- data.frame(height=h, weight=w)```
<br>

2.
    1. ```women2[,2] / (women2[,1]/100)^2```
        * 値は 24.05638 23.65213 23.45671 ... 22.19570 22.26216 となる。
<br>

3. 
    1. 男性で喫煙歴がある人のデータを抽出し、その行数を数える。A %in% B （A がB の要素のうちどれかと一致する）を使う。

    * ```cancer.subset <- subset(cancer, gender=="male" & smoking %in% c("former", "current"))```
    * ```nrow(cancer.subset)```  （→62 個）


    2. ```cancer.subset``` からgene1 の発現データを抜き出してその平均値をとる。
    * ```mean(cancer.subset$gene1)``` （→11.44719）
    3. タブ区切りテキストファイルとして保存。
    * ```write.table(cancer.subset, sep="¥t", file="cancer.subset.txt")```
<br>

4. 
    1. gene1 とgene2 の散布図を作成し、gender によって点を色分けする。
        * 解1)　x 軸、y 軸のデータを指定する一般的な書き方。xlab, ylab で、各軸のラベルを見やすく書き直している。
            * ```plot(cancer$gene1, cancer$gene2, col=cancer$gender, xlab="gene1", ylab="gene2")```
        * 解2)　モデル式を使った書き方。
            * ```plot(gene2 ~ gene1, cancer, col=gender)```
        * (参考1)　解1 は ```attach``` を使うと以下のように簡潔に書ける。```attach``` は変数名をデータフレームからとる（変数名のサーチパスに加える）ことを指示する。
            * ```attach(cancer)```
            * ```plot(gene1, gene2, col=gender)```
        * (参考2)　プロットの色を変更したい場合は以下のような書き方がある。
            * ```color <- c("red", "blue")```  # 色を１が赤、2 が青に設定する
            * ```plot(gene2 ~ gene1, cancer, col=color[gender])```
            * （この動作を理解するために、```color[cancer$gender]``` を実行して見よ）
    1. 散布図に回帰直線を引く。まず ```lm``` で線形モデルへのあてはめを行い、結果を変数(```ex.lm```)に格納する。それを用いて```abline``` で回帰直線を引く。
    * ```ex.lm <- lm(gene2 ~ gene1, cancer)```
    * ```abline(ex.lm)```
    * ```summary(ex.lm)```　回帰直線の有意性については、summary で確認する。
出力結果の最後の行からp-value は0.3965 と有意水準より大きいので、有意ではない。
3
