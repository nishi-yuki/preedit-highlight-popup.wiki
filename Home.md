Welcome to the preedit-highlight-popup wiki!


## Dev

`src/metadata.json`から`"description"`の内容を取り出す。

```
python -c "import json; print(json.load(open('src/metadata.json'))['description'])"
```

標準入力の内容をJSONに変換して出力するコマンド

```
python -c "import json,sys; print(json.dumps(sys.stdin.read().strip()))"
```