# 課題

.pumlファイルは .mdと違い、GitHub上でプレビュー表示にならず、エディタ表示になる。
そのため、既存の動きのコード部を画像に単純に置き換える動きが使えない。

@startuml~@endumlまでのエレメント取得して差し替える？

# 開発メモ

Github Editorの '@startuml'のすべての行のエレメントを取得する

```javascript
Array.prototype.filter.call(document.querySelectorAll('span.pl-k'), (elm) => { return elm.textContent === '@startuml' });
```

