### 復習問題３　統計学入門

#### 2. t検定における帰無仮説とp値をRを使って確認してみよう。
以下の実験を考えてみる。
> ショウジョウバエをバイアルに200匹準備し、その中から３匹を使って測定を行う。２つのバイアルの両方に野生型を準備し、平均値を比較した場合には有意な差は観察されないはずである。しかし、p値とは「帰無仮説（この場合は２本のバイアルのショウジョウバエからの測定値の平均に差がない）のもと、得られた統計量が観察される確率」であり、多くの場合、p値<0.05の場合に２群に有意な差があったと考えられている。同じ集団を比較することにより、帰無仮説の下、観察されるp値を実験してみる。

以下のRコードで帰無仮説のもと得られるp値を1000個を取得する。

```R
prep.and.select.samples <- function(N, n){
  replicatePopulation <- rnorm(N, 0, 1)
  sample(replicatePopulation, n)
}

generate.null.t.test <- function(N, n){
  t.test(x=prep.and.select.samples(N, n), y=prep.and.select.samples(N, n), 
  var.equal=TRUE, lower.tail=FALSE)$p.value
}

nullPvalues <- sapply(1:1000, function(x) generate.null.t.test(200,3))
```




