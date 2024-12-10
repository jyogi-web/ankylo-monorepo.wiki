resources/jsの中が基本的にReactが入っている場所

Pagesの中に各ページを記述

```jsx
//ここでインポート
import { Head, Link } from '@inertiajs/react';

export default function Test() {
    // ここに関数など
    return (
        <>
            {/* ここに本文 */}
            <div>testest</div>
        </>
    );
}

```

ルーティングはweb.phpに書ける
```php
use Inertia\Inertia;

Route::get('/test',function() {
    return Inertia::render('Test');
})->name('test');
```

# 参考

https://qiita.com/Sho-taro/items/820e4117c5b5f4c6717f

## Reactのエントリポイントやルーティングの確認
少し細かい話になるので、早く先に進みたい方は次のステップまで読み飛ばしてしまってかまいません。
Breezeを使ってフロントにReactを導入したことで、resources/jsディレクトリ以下にたくさんのディレクトリ/ファイルが自動で追加されました。ここでは、新しく追加されたそれらのファイルをもう少し詳しく見ていきましょう。

## jsx のエントリポイント

jsx のエントリポイントは、resources/js/app.jsxというファイルです。この app.jsx ファイルに、指定したルーティングに対応した resources/js/Pagesディレクトリ以下の jsx ファイルがレンダーされます。
具体例として、http://localhost/ というURLにアクセスした場合を考えてみましょう。routes/web.phpをみると、'/'というURLにアクセスした場合、Welcomeというjsxファイルをレンダーするというルーティングになっています。

```web.php
Route::get('/', function () {
    return Inertia::render('Welcome', [
        'canLogin' => Route::has('login'),
        'canRegister' => Route::has('register'),
        'laravelVersion' => Application::VERSION,
        'phpVersion' => PHP_VERSION,
    ]);
});
```

ですので、http://localhost/ というURLにアクセスした場合、 resources/js/Pages/Welcome.jsxがresources/js/app.jsxにレンダーされることになります（正確には、このapp.jsxファイルがさらにresources/views/app.blade.phpに読み込まれて１つのページになります）。
また、 jsx のエントリポイントであるresources/js/app.jsxでは、cssのエントリポイントであるresources/css/app.cssファイルが import されているので、app.cssのスタイルが全ての jsx ファイルに適用されます。

resources/js/app.jsx
```php
import './bootstrap';
import '../css/app.css';     // ← app.cssのimport!!!!
// 以下略...
```