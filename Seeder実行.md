以下のコマンドでSeederを実行する  
```./vendor/bin/sail php artisan db:seed --class=UserSeeder```  
```./vendor/bin/sail php artisan db:seed --class=CardSeeder```
```./vendor/bin/sail php artisan db:seed --class=DeckCardSeeder```
```./vendor/bin/sail php artisan db:seed --class=DeckSeeder```


=>上記のコマンドを実行しなくても下記のコマンド一行で一度にすべてのSeeder実行ができるようにした  
```./vendor/bin/sail php artisan migrate:refresh --seed```