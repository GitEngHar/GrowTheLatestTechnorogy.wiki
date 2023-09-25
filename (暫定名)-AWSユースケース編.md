# AWSであれこれしたいを実現する資料

※とても基本的な動作は割愛します

## プライベートに設置されたRDSとバックエンドアプリケーションを通信させたい

- 必要なもの
  - AWSのプライベートネットワークに配置されたRDS
  - MYSQL DBが設置されたRDS
### 開発環境を整え、接続テストを実施
1. Cloud9を作成
RDSと**同リージョン**にCloud9を立てます。SGはデフォルトのままで大丈夫です。
2. Cloud9環境でMysqlコマンドをセットアップ
以下を順に実行します
`sudo dnf update -y`
`sudo dnf install mariadb105`
参照元
<a href='https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.CreatingConnecting.MySQL.html'>MySQL DB インスタンスの作成と接続 - Amazon Relational Database Service</a>
3. Cloud9環境でPythonライブラリをセットアップ

### バックエンドアプリケーションをEcsのFargateで動作したい

### バックエンドアプリケーションのAPIを公開してALBでAPIに接続できるようにしたい

### ECS Fargateにフロントエンドのウェブサイトを設置して自分で公開したAPIに接続してバックエンドアプリケーションと通信したい

