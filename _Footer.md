## 1. はじめに
追記。あと文体そろえ

## 2. 簡易分析・可視化データ
#### データの概要
本ハンズオンでは、Kaggle で公開されている以下のデータセットを使用します。

Brazilian E-Commerce Public Dataset by Holist
https://www.kaggle.com/olistbr/brazilian-ecommerce

- ブラジル市場最大のデパートのeコマースストアの公開データセット
- 2016-2018年までの10万件の注文データ
- 小売店はeコマースストアを通じて製品を販売、提携物流会社を用いて、顧客に直接商品を出荷





#### 簡易分析・可視化の目的
今回は、クリスマス商戦用に配送料無料キャンペーンを企画しているという背景のもと、以下の要件を満たす3つのカテゴリを選定するものとします。

- 単価と配送料の合計に占める配送料の割合が低い
- 単価が高い
- 売上ボリュームが大きい

#### CSVファイルのダウンロード
[**こちら**](https://github.com/catetin/Databricks_Handson_Seminar/archive/master.zip) より今回使用するCSVファイルをダウンロード、解凍します。


#### データテーブル概要
公開されているデータセットには8つのテーブルが含まれています。
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/f7744622-ae87-50ba-922a-9fd3dcb78e74.png)

黄色が注文の製品データ、オレンジが注文の明細データです。この2テーブルと翻訳テーブル、合わせて3つのテーブルを結合後、中間テーブルを作成、集計用のクエリを下記、可視化します。

- olist_order_items_dataset.csv
- olist_products_dataset.csv
- product_category_name_translation.csv

各テーブルの概要は以下の通りです。

##### 売上明細
左から、注文番号、注文番号ごと/製品IDごとに割り当てられる通し番号、製品ID、販売者ID、出荷期日、単価、送料です。今回参照するのは、製品ID、単価、送料の三点です。
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/98e081bf-e4ef-bf02-546e-d9f67e991dde.png)

##### 製品マスタ
左から、製品ID、カテゴリ名(ポルトガル語)、製品名の長さ、製品明細の長さ、製品写真枚数、パッケージの重量、パッケージのサイズ(縦/横/深さ)です。今回は参照するのは、製品IDとカテゴリ名(ポルトガル語)の2点です。
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/0082c4a2-23d2-3eed-831d-5ebadb8d1024.png)

##### 翻訳マスタ
カテゴリ名(ポルトガル語)とカテゴリ名(英語)の対応表です
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/180df9b6-fea8-b2e2-1931-80427662b625.png)

各テーブルを、以下のキーで紐づけます。
![tables.jpg](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/1be74148-f843-ddb8-0a46-d5e9f135c672.jpeg)

## 3. 初期設定
#### 3.1 Azure Databricks ワークスペースの作成

以下の URL から Azure ポータルへログインします。
https://azure.microsoft.com/ja-jp/
![01.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/b757932e-9efd-207d-558f-a5f483e7f223.png)

左上の ＋ をクリックし、検索窓に Databricks と入力し、候補に出てきた Azure Databricks をクリックします。
![02.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/37e9d1d0-0616-1b67-9f92-bdbf47d7c20a.png)


作成をクリックします。
![03.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/1463d10b-ae4e-b9e2-8843-3b42c5d81607.png)

以下のようにワークスペースを設定し、作成をクリックします。
![04.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/88e2f316-4741-55b3-f080-498f269cab51.png)

しばらくするとワークスペース展開完了の通知が届きますので、リソースに移動をクリックします。
![05.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/062a881b-97d5-40af-59fe-05f04572f3d4.png)

Launch Workspace をクリックします。
![06.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/157cb35b-b109-0832-2e59-fb1681d80aaa.png)

以下の画面に遷移しましたら、Workspace の作成が完了です。
![07.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/c07750f5-10cb-8678-b8b6-1b80b3172b5a.png)

※こちらの作業が完了した後は、以下の URL で直接 Databricks へアクセスが可能です。
https://japaneast.azuredatabricks.net/login.html

#### 3.2 クラスタの作成
Clusters を選択し、Create Cluster をクリックします。
![08.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/59e88e38-b754-d9d8-f619-f48f505af2e1.png)

以下のようにクラスタを設定し、Create Cluster をクリックします。
![09.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/788494c9-38c8-c9c8-6201-652a5ae326f7.png)

作成したクラスタの State が Running になると、クラスタの起動が完了します。
![10.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/0541b405-f91e-df6d-d4e4-e087a311f0ea.png)



#### 3.3 Notebook の作成
Home を選択し New Notebook をクリックします。
![11.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/2c55e262-4ea4-c704-2096-983392734e4e.png)

Notebook の名称を任意で入力し、先ほど作成したクラスタを選択、Create をクリックします。
![12.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/05afdccb-dc10-9cba-c8f8-d7538a703dea.png)

以下の画面に遷移しましたら、Notebookの準備完了です。
![13.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/ddff5418-398d-b6ff-bd87-525460cd5b0e.png)


## 4. Azure Databricks 基本操作
#### 4.1 CSV ファイルのインポート
ホーム画面の下記の場所に、ダウンロードしたCSVファイルをドラッグ&ドロップします。
![14.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/6d2c32e9-c5ee-7c03-e0e2-0cd734704928.png)

Create Table with UIをクリックします。
![15.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/b0392f55-56f6-b9d8-a4f9-bc77dd7aca7f.png)

作成したクラスタを選択し、Preview Tableをクリックします。
![16.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/78ca316d-cedd-5d90-cd1d-b7bf2064cf43.png)

デフォルトだと、列名やスキーマはこのようになっています
![17.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/2704d62f-8dc1-faef-7ce0-e0169fdde6eb.png)

First Row is Header オプションで、一行目を列名として読みこみ、Infer Schema オプションの指定でスキーマを類推してくれます。Create Tableをクリックし、しばらくするとテーブルの作成が完了します。CSVファイル3つそれぞれでこれらの作業を行います。
![18.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/a864861b-6826-2363-1174-33286f468208.png)

Data タブをクリックすると、テーブルを確認できます。これらは内部的には Spark Data frame として格納されています。
![19.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/c31a24c8-e6e9-73af-7b61-09e149a89a64.png)



#### 操作の流れ
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/d8a78e67-713b-7a0c-29cd-e9caebe4c303.png)

#### Spark Dataframe と View
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/5588780c-3040-801d-13da-14bb8111f5e0.png)


#### 4.2 ライブラリのインポート

今回の用途であればこれだけでOKです。

```python
from pyspark.sql.functions import col, desc, to_timestamp, month, year, dayofweek, hour
```
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/ed94bafa-c038-9878-d501-933018f0fb9c.png)


#### 4.3 データフレームの読み込み
先ほど作成したデータフレームの名称を変数に格納。

```python
orders = 'olist_order_items_dataset_csv'
items = 'olist_products_dataset_csv'
translation = 'product_category_name_translation_csv'
```
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/09f04227-6265-a96c-25a9-437a73e84a48.png)


それぞれのデータフレームをSparkで読み込みます。

```python
t1 = spark.read.table(orders)
t2 = spark.read.table(items)
t3 = spark.read.table(translation)
```
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/d1df9d08-831a-6e18-b4c8-3130dca9cc89.png)


日付データの書式をタイムスタンプに、結合に使用するキーの名称を整理しておきます。

```python
t1 = t1.withColumn('time', to_timestamp(t1.shipping_limit_date, 'yyyy/MM/dd HH:mm'))
t2 = t2.withColumnRenamed('product_id', 'product_id2')
t3 = t3.withColumnRenamed('product_category_name', 'product_category_name2')
```
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/bb000a66-82d7-0d5b-35e7-15f003c3e339.png)


#### 4.4 データフレームの結合
フレーム結合のために、必要な列名を確認。

```python
t1.printSchema()
t2.printSchema()
t3.printSchema()
```
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/909cdad3-f3b2-d925-9fb0-60fab6e7437a.png)


とりあえず3つのデータフレームを結合します。カテゴリの英語名が長いので、名称を変えておきます。

```python
temp_t = t1\
.join(t2, t1.product_id == t2.product_id2, 'inner')\
.join(t3, t2.product_category_name == t3.product_category_name2, 'inner')\
.withColumnRenamed('product_category_name_english', 'category')\
```
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/dc3a9064-0c39-cf42-0e79-088806ec2d5d.png)



結合後のデータフレームのスキーマを確認しておきます。

```python
temp_t.printSchema()
```
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/13a8b3b4-6ad6-08cc-d663-7404e7519325.png)


#### 4.5 ビューの作成
集計用の一時ビューとして、```temp_view``` を作成します。

```python
temp_t.select('order_id'\
              , 'product_id'\
              , 'category'\
              , 'price'\
              , 'freight_value'\
              , 'time'\
              , hour('time').alias('hour')\
              , dayofweek('time').alias('dayofweek')\
              , month('time').alias('month')\
              , year('time').alias('year'))\
.createOrReplaceTempView('temp_view')
```
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/0acb7e93-b3c3-3539-5c1e-e94b0f4b9c4c.png)


#### 4.6 SQL で集計 → 可視化
以上の操作で、マジックコマンド ```%sql``` を使用してクエリを直接書けるようになりました。

```python
%sql
SELECT * FROM temp_view
```
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/371c5647-c346-da00-c3f0-8c9d4f008413.png)


テーブルの詳細は以下のコードで確認できます。

```python
%sql
DESCRIBE temp_view
```
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/52621a39-f690-f697-f08b-b75c36a3180b.png)



マジックコマンドを使用してのクエリでも、一時ビューを作成することができます。集計結果を格納するビュー ```agged_view``` をこの方法で作成してみましょう。(今回は使用しませんが、カテゴリ別売上のランキングのカラムを追加しています)

```python
%sql
CREATE OR REPLACE TEMPORARY VIEW agged_view AS
  SELECT
      category as cat
      , sum(price) / count(order_id) as cat_price_ave
      , sum(freight_value) / count(order_id) as cat_freight_ave
      , sum(freight_value) / (sum(freight_value) + sum(price)) as category_freight_ratio
      , RANK () OVER (ORDER BY sum(price) DESC) as ranking
  FROM
      temp_view
  GROUP BY
      category
```
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/094af430-b531-d6c9-e683-e14ce64a4a54.png)


agged_view の一部を抜き出し、可視化します。平均単価と送料の割合が同じくらいのスケールに収まるように、送料の割合を1000倍しておきます。

```python 
%sql
SELECT
  cat
  , category_freight_ratio * 1000 as freight_ratio_x_1000
  , cat_price_ave
FROM agged_view
WHERE ranking > 0 AND ranking <= 10
ORDER BY cat_price_ave DESC
```
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/7c9dd097-7c1c-0d34-0e3a-f45f6e5322a2.png)

結果はこちら。デフォルトだと表が出力されます。下のボタンでクエリの結果をそのまま可視化可能。
![2019-09-24_14h18_44.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/1f0317a5-6ccf-e336-f528-51e1d5f9ec7f.png)


こんな感じです。アドホックな分析にとても便利！
![zeppelin.gif](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/9aaadac4-c065-90b6-2c6e-a1d4e6bd0b79.gif)


## 5. Power BI ダッシュボードの操作
※ 追記
![20.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/363781/30f7b9f6-a780-2f66-6089-ee56214a1954.png)
