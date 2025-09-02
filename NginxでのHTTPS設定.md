# **NginxでのHTTPS設定**

このドキュメントでは、NginxウェブサーバーにCertbotを利用してHTTPSを導入し、リバースプロキシを設定する手順を解説します。

## **1. 事前準備**

設定を始める前に、まずウェブサイトで使用するドメインを取得する必要があります。このプロジェクトでは `codeclash.site` というドメインを使用しました。

ドメインの準備ができたら、サーバーにNginxをインストールします。

```bash
sudo apt install nginx
sudo service nginx start
```

上記コマンドでNginxをインストールし、サービスを開始します。

## **2. Certbotのインストールと設定**

次に、snapdを利用してSSL証明書の発行と更新を自動化するツール、**Certbot**をインストールします。

<img width="541" alt="1" src="https://github.com/boostcampwm2023/web06-CodeClash/assets/111179843/805746cf-fcb4-477c-82ac-fd6c9322d7f6">

Certbotのインストール後、ターミナルで `sudo certbot --nginx` を実行します。その後は、メールアドレスやドメイン名などを案内に従って入力してください。

<img width="726" alt="2" src="https://github.com/boostcampwm2023/web06-CodeClash/assets/111179843/7d1f0542-e5c9-4d90-8935-e400a4bd0d8d">

このコマンドにより、Nginxと連携してSSL証明書の取得から設定までが自動的に構成されます。最後に、生成されたNginxの設定ファイルを少しだけ目的に合わせて修正すれば完了です。

## **3. Nginx設定ファイルの修正**

設定ファイルは通常、`/etc/nginx/sites-available/default` または `/etc/nginx/conf.d/default.conf` にあります。Certbotによって自動生成された設定をベースに、重要な部分を解説します。

### **HTTPからHTTPSへのリダイレクト**

```nginx
server {
    listen 80;
    server_name codeclash.site;
    return 301 https://codeclash.site;
}
```

この`server`ブロックは、ポート80へのHTTPリクエストを全てHTTPS（ポート443）へ恒久的にリダイレクト（301 Moved Permanently）するための設定です。

### **メインのHTTPSサーバー設定**

```nginx
server {
    listen 443 ssl;
    server_name codeclash.site;

    # SSL証明書関連の設定 (Certbotが自動生成)
    ssl_certificate /etc/letsencrypt/live/codeclash.site/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/codeclash.site/privkey.pem;

    # フロントエンドアプリケーションへのルーティング
    location / {
        root    /home/codeclash/frontend/build;
        index   index.html;
        try_files $uri $uri/ /index.html;
    }

    # バックエンドAPIサーバーへのリバースプロキシ
    location /api {
        proxy_pass [http://127.0.0.1:3000](http://127.0.0.1:3000);
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

#### **フロントエンドのルーティング (`location /`)**

ルートパス(`/`)へのリクエストを処理する部分です。
* `root`: ReactやVueなどでビルドされた静的ファイルが格納されているディレクトリパスを指定します。
* `index`: ルートパスにアクセスした際にデフォルトで表示するファイル名を指定します。
* `try_files`: リクエストされたファイルやディレクトリが存在しない場合、フォールバックとして`/index.html`を返します。これは、**React Router**のようなクライアントサイドでのルーティングを実現するために不可欠な設定です。

#### **バックエンドへのリバースプロキシ (`location /api`)**

`/api/`から始まるパスへのリクエストを、バックエンドのWAS（Web Application Server）に転送（リバースプロキシ）するための設定です。

* `proxy_pass`: リクエストを転送するプロキシ先のURLを指定します。この構成では、同じインスタンスのポート3000で動作しているバックエンドサーバーにリクエストを渡します。
* `proxy_set_header`: クライアントのIPアドレスやプロトコルといった元のリクエスト情報を、プロキシ先のサーバーに正しく伝えるためのヘッダー設定です。これにより、バックエンドサーバー側でログ集計やアクセス制御が容易になります。

ーーー
*本稿は、筆者が作成した[韓国語の原文](https://github.com/boostcampwm2023/web06-CodeClash/wiki/nginx%EC%97%90-https-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)を、日本語で翻訳・再構成したものです。*