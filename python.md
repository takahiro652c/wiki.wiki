# pythonのpythonPath指定

* 名前を付けてワークスペースを保存
* 上のメニューの「ファイル」->「基本設定」->「設定」
* 上のタブから「フォルダーの設定」-><pythonを使うディレクトリ>
* jsonに以下を追加

```json
  "python.pythonPath": "/home/user/.pyenv/versions/menjo_backend/bin/python3"
```

# flake8
* ユーザー設定に以下を追加

```json
  // python flake8
  "python.linting.enabled": true,
  "python.linting.pylintEnabled": false,
  "python.linting.flake8Enabled": true,
  "python.linting.lintOnSave": true
```

# isort
* 拡張機能をインストール(isortで検索すると一件だけヒットする。それを使用)