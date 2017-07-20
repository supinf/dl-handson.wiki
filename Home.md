深層学習ハンズオン
---

# 1. EC2 インスタンスの起動

## 1.1 マネジメントコンソールにログイン

https://console.aws.amazon.com/ec2/v2/home?region=ap-northeast-1#Instances

* このハンズオンでは無料枠ではないインスタンスタイプを利用します
* クーポンを利用する際は該当のアカウントであることを確認しましょう


## 1.2 マーケットプレイスで AMI を検索

https://aws.amazon.com/marketplace/pp/B01M0AXXQB

* AWS 公式の深層学習用 AMI
* `continue` を押しましょう

<img alt="" src="https://raw.github.com/wiki/supinf/dl-handson/images/1-marketplace.png"
  style="width: 700px;-webkit-box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);
         -moz-box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);
         box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);">


## 1.3 EC2 コンソールの起動

* ポートなどを調整したいので `Manual Launch` を選択
* AMI のバージョンが 2.3 であることを確認して
* Asia Pacific (Tokyo) の `Launch with EC2 Console` を押します

<img alt="" src="https://raw.github.com/wiki/supinf/dl-handson/images/2-marketplace.png"
  style="width: 700px;-webkit-box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);
         -moz-box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);
         box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);">


## 1.4 GPU インスタンスの指定

*  `g2.2xlarge` を選択し
*  `次の手順: インスタンスの詳細を設定` に進みましょう

<img alt="" src="https://raw.github.com/wiki/supinf/dl-handson/images/3-instancetype.png"
  style="width: 700px;-webkit-box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);
         -moz-box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);
         box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);">


## 1.5 パブリック IP などの確認

* **自動割り当てパブリック IP** が `有効` であることを確認
* EC2 に慣れている方は `スポットインスタンスのリクエスト` もどうぞ
* `次の手順: ストレージの追加` に進みましょう

<img alt="" src="https://raw.github.com/wiki/supinf/dl-handson/images/4-ip.png"
  style="width: 700px;-webkit-box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);
         -moz-box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);
         box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);">


## 1.6 公開ポートの設定

* `ストレージ` と `タグ` の設定はそのまま次の手順へ
* `ルールの追加` から、**80 番**ポートを追加
* `確認と作成` を押します

<img alt="" src="https://raw.github.com/wiki/supinf/dl-handson/images/5-securitygroup.png"
  style="width: 700px;-webkit-box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);
         -moz-box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);
         box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);">


## 1.7 起動インスタンスの確認

* Deep Learning AMI
* g2.2xlarge（または p2.xlarge）
* 22 / 80 番ポートの解放
* `作成` を押します

<img alt="" src="https://raw.github.com/wiki/supinf/dl-handson/images/6-confirm.png"
  style="width: 700px;-webkit-box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);
         -moz-box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);
         box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);">


## 1.8 SSH 鍵のダウンロード

* `新しいキーペアの作成` を選択します
* 適当な名前をつけて `キーペアのダウンロード` を押しましょう
* キーペアが保存できたら `インスタンスの作成` を押します

<img alt="" src="https://raw.github.com/wiki/supinf/dl-handson/images/7-ssh.png"
  style="width: 700px;-webkit-box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);
         -moz-box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);
         box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);">


# 2. TensorFlow 動作確認


## 2.1 サーバのパブリック IP の確認

起動したインスタンスを選択し、パプリック IP アドレスを確認します。
https://console.aws.amazon.com/ec2/v2/home?region=ap-northeast-1#Instances

<img alt="" src="https://raw.github.com/wiki/supinf/dl-handson/images/8-publicip.png"
  style="width: 700px;-webkit-box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);
         -moz-box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);
         box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);">


## 2.2 サーバへ SSH 接続

* Mac ならターミナル、Windows なら TeraTerm などを起動
* ダウンロードした pem を使って SSH ログイン
* 不慣れな方は [こちら](http://dev.classmethod.jp/cloud/aws/aws-beginner-ec2-ssh/) をご覧ください..

```sh:例
$ chmod 400 keypair.pem
$ ssh -i keypair.pem ec2-user@<ec2.public.ip.address>
```


## 2.3 GPU の確認

* （GPU でない方は飛ばしてください）
* Deep Learning AMI はなんと NVIDIA ドライバもインストール済！
* 以下のコマンドで GPU の状況を確認してみましょう

```sh
$ nvidia-smi

Thu Dec 29 11:44:57 2016       
+------------------------------------------------------+                       
| NVIDIA-SMI 352.99     Driver Version: 352.99         |                       
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  GRID K520           On   | 0000:00:03.0     Off |                  N/A |
| N/A   32C    P8    17W / 125W |     11MiB /  4095MiB |      0%      Default |
+-------------------------------+----------------------+----------------------+
                                                                               
+-----------------------------------------------------------------------------+
| Processes:                                                       GPU Memory |
|  GPU       PID  Type  Process name                               Usage      |
|=============================================================================|
|  No running processes found                                                 |
+-----------------------------------------------------------------------------+
```


## 2.4 TensorFlow の動作確認

TensorFlow も既にインストールされています。

```sh
# 確認用 Python スクリプトの取得
git clone -b r0.11 --depth 1 https://github.com/tensorflow/tensorflow.git
cd tensorflow/tensorflow/examples/tutorials/mnist/

# TensorFlow バージョン確認 (応答まで 1 分程度かかります）
python -c 'import tensorflow as tf; print(tf.__version__)'

# MNIST (softmax 版) の動作確認
python mnist_softmax.py

# MNIST (DNN 版) の動作確認
python fully_connected_feed.py
```




* search its image

<img alt="" src="https://raw.github.com/wiki/pottava/docker-webui/images/containers.png"
  style="width: 500px;-webkit-box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);
         -moz-box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);
         box-shadow: 4px 6px 10px 0px rgba(0,0,0,0.5);">


1.  Docker をインストール

```
　[ec2-user ~]$ sudo yum update -y
　[ec2-user ~]$ sudo yum install -y docker
　[ec2-user ~]$ sudo service docker start
　[ec2-user ~]$ sudo usermod -a -G docker ec2-user
　[ec2-user ~]$ exit
　$ ssh -i your.pem ec2-user@xx.xx.xx.xx
　[ec2-user ~]$ docker version
```

2.  nvidia-docker をインストール

　@see https://github.com/NVIDIA/nvidia-docker#other-distributions

3.  課題を git clone

```
　[ec2-user ~]$ git clone https://github.com/supinf/dl-handson.git
　[ec2-user ~]$ cd dl-handson/kaggle/kakauandme/tensorflow-deep-nn
```

4.  コンテナに課題をマウントして Jupyter を起動！

```
　[ec2-user ~]$ nvidia-docker run -it -p 80:8888 -v $(pwd):/notebooks \
                             tensorflow/tensorflow:1.2.0-gpu-py3
```

5.  ブラウザから EC2 パブリック IP アドレスにアクセスして学習開始
6.  結果を Kaggle に submit
