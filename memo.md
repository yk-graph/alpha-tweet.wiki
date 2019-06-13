**レビューもらった箇所の備忘録**

### Ruby記法
**%i [参考](https://qiita.com/mogulla3/items/46bb876391be07921743)**
***
要素がシンボルの配列を作る。
```
array = %i(Ruby Python PHP)
p array
# => [:Ruby, :Python, :PHP]
```

### omniauth（Facebook）
- Facebookのdeveloperページで callbackURL を登録する必要があり、そのURLが違うと認証できない　[参考記事](https://qiita.com/awakia/items/03dd68dea5f15dc46c15)
- callback URLは `omniauth-facebook` を使用した時にデフォルトで付与されるURLを登録する必要がある
```
(例) https://<yourdomain>/users/auth/facebook/callback
```
