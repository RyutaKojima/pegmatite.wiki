# 開発メモ

Github Editorの '@startuml'のすべての行のエレメントを取得する

```javascript
Array.prototype.filter.call(document.querySelectorAll('span.pl-k'), (elm) => { return elm.textContent === '@startuml' });
```

