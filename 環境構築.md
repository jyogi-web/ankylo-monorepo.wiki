## 環境構築
ubuntu上で作成

プロジェクトのクローン
```
git clone git@github.com:jyogi-web/ankylo-monorepo.git
```

必要なディレクトリ作成
```
mkdir -p storage/framework/cache/data/
mkdir -p storage/framework/app/cache
mkdir -p storage/framework/sessions
mkdir -p storage/framework/views
```

vendor作成
```
docker run --rm \
-u "$(id -u):$(id -g)" \
-v $(pwd):/var/www/html \
-w /var/www/html \
laravelsail/php82-composer:latest \
composer install --ignore-platform-reqs
```

envファイル作成
```
cp .env.example .env
```

envの中身編集
```
DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=プロジェクト作成者のDB名に合わせる
DB_USERNAME=プロジェクト作成者のユーザ名に合わせる
DB_PASSWORD=プロジェクト作成者のパスワードに合わせる
```

コンテナ立ち上げ

```
./vendor/bin/sail up -d
```

DB関係に必要なものを作成
```
./vendor/bin/sail php artisan key:generate
./vendor/bin/sail php artisan migrate
```

npm関係(React,Tailwind)作成
```
npm install
```

開発環境立ち上げ
```
npm run dev
```

http://localhost

http://localhost:8080

-> ユーザー・パスを入れては入れるかチェック


コンテナ落とす
```
./vendor/bin/sail down
```





