### 復習問題３　統計学入門
### 1. 以下のシミュレートしたデータを使って、線形モデルのあてはめを行ってみる。

```R
generate.simulated.data <- function(sigma){
  wtValue         <- 3
  strain1Value    <- 5
  strain2Value    <- 7
  replicate1value <- 2
  replicate2value <- 5
  replicate3value <- 1
  replicateValues <- c(replicate1value, replicate2value, replicate3value)
  residualValues  <- rnorm(9, 0, sigma)
  
  dataMatrix <- cbind(
    "genotype"=rep(c(wtValue, strain1Value, strain2Value), each=3),
    "replicate"=rep(replicateValues, 3),
    "residual"=residualValues
  )
  
  dataMatrix <- cbind(dataMatrix, "observed.value"=rowSums(dataMatrix))
  
  dataFrame <- data.frame(
    cbind("strain"=rep(c("control", "strain1", "strain2"), each=3), 
          "rep"=rep(1:3, 3), 
          "value"=dataMatrix[,"observed.value"])
  )
  
  dataFrame$value <- as.numeric(as.vector(dataFrame$value))
  list("dataMatrix"=dataMatrix, "dataFrame"=dataFrame)
}

simulatedData <- generate.simulated.data(0.5)
dataMatrix    <- simulatedData$dataMatrix
dataFrame     <- simulatedData$dataFrame
```

* 問1-1. 生成されたデータ`dataMatrix`の内容を確認し、barplot関数でstrain、repおよび残差で観察値`observed.value`を構成しているかを確認しなさい（ヒント：行列の転置が必要です）。
* 問1-2.`dataFrame`、lm関数を使ってstrainを説明変数、valueを応答変数とする線形モデルのあてはめを行い、推定された係数を確認しなさい。
* 問1-3. 同様にstrainとrepを説明変数とする線形モデルのあてはめを行い、推定された係数を確認しなさい。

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

* 問2-1. nullPvaluesのヒストグラムを描き、この帰無仮説のもとのp値の分布を求めなさい。
* 問2-2. nullPvaluesのうち、0.05以下の検定はいくつあったか？　length, which等を使って確認しなさい。
* 問2-3. このシミュレーションを再度行った際には同様な結果が得られるか？確認しなさい。
