---
applyTo: "**/*.yaml/*.yml/*.ini/*.md"
---
# Ansible Playbook 開発ガイドライン

## Playbook 構造
- 明確なディレクトリ構造で整理する (playbooks/, roles/, inventory/, group_vars/, host_vars/)
- 目的を示す説明的なPlaybook名を使用する（例: `deploy_webserver.yml`, `configure_database.yml`）
- Playbookは単一の責任または関連するタスクに焦点を当てる
- YAMLファイルの先頭に `---` を使用する
- コアモジュールには `ansible.builtin` コレクション接頭辞を含める

## YAML フォーマット
- インデントには2つのスペースを使用（タブは使用しない）
- 変数名、タスク名、ファイル名には snake_case を使用する
- 可能な限り行を120文字以内に収める
- リストと辞書には適切なYAML構文を使用する
- 特殊文字やJinja2変数を含む文字列は引用符で囲む
- boolean値は `true`/`false` を使用する（`yes`/`no` は使用しない）

## 命名規則
- **変数**: アンダースコア付き小文字を使用（例: `web_server_port`, `database_name`）
- **ロール**: アンダースコア付き小文字を使用（例: `common`, `web_server`, `database_setup`）
- **タグ**: ハイフン付き小文字を使用（例: `install`, `configure`, `deploy-app`）
- **ハンドラー**: 動詞で始まる説明的な名前を使用（例: `restart nginx`, `reload systemd`）
- **タスク**: タスクが何をするかを説明する名前を使用（方法ではなく）

## タスクのベストプラクティス
- 常に説明的な `name:` 属性でタスクに名前を付ける
- 組み込みモジュールには `ansible.builtin.` 接頭辞を使用（例: `ansible.builtin.copy`）
- 可能な場合はディストリビューション固有のモジュールより `ansible.builtin.package` を優先する
- `check_mode: true` 互換モジュールを使用し、`--check` でテストする
- 選択的実行のためにタスクに `tags:` を追加する
- 必要な場合のみ `become: true` を使用し、権限昇格について明示的にする
- 誤検知の変更を避けるため `changed_when:` を設定する
- カスタム失敗条件には `failed_when:` を使用する

## 変数とファクト
- 適切な場所に変数を定義する:
  - ロールのデフォルト: `roles/role_name/defaults/main.yml`
  - ロール変数: `roles/role_name/vars/main.yml`
  - グループ変数: `group_vars/group_name.yml`
  - ホスト変数: `host_vars/hostname.yml`
- Jinja2テンプレートには `{{ variable_name }}` を使用する
- 変数で始まる文字列は引用符で囲む: `"{{ variable_name }}/path"`
- 複数行文字列には `|` を、折り畳みスカラーには `>` を使用する
- `when:` 条件では `{{ }}` の使用を避ける
- オプション変数には `default()` フィルターを使用する

## エラーハンドリングと冪等性
- エラーハンドリングには `block/rescue/always` を使用する
- タスクを冪等にする - 複数回実行しても同じ結果を生成すべき
- command/shellタスクには `creates:` または `removes:` パラメータを使用する
- 条件ロジックのためにタスク出力をキャプチャする `register:` を活用する
- 絶対に必要な場合のみ `ignore_errors: true` を追加し、理由を文書化する
- 前提条件を検証するために `assert` モジュールを使用する

## セキュリティのベストプラクティス
- 機密データ（パスワード、キー、トークン）をバージョン管理にコミットしない
- 機密変数の暗号化にはAnsible Vaultを使用する
- 機密データを扱うタスクには `no_log: true` を使用する
- `mode:` パラメータで適切なファイル権限を設定（例: `mode: '0600'`）
- 設定ファイルをコピーする際は `validate:` パラメータを使用する
- `command` または特定のモジュールが利用可能な場合は `shell` モジュールの使用を避ける

## ドキュメントとコメント
- 複雑なロジックや明白でない決定を説明するコメント（`#`）を追加する
- ロールの目的、変数、依存関係を `README.md` に文書化する
- ロールのドキュメントに例を含める
- ロールのメタデータと依存関係には `meta/main.yml` を使用する
- 必須変数とそのデフォルト値を文書化する

## テストと品質
- 適用前に `ansible-playbook --check` でPlaybookをテストする
- 一般的な問題をチェックするために `ansible-lint` を使用する
- 本番環境の前に開発/ステージング環境でテストする
- 何が変更されるかを確認するために `--diff` フラグを使用する
- `ansible-playbook --syntax-check` で構文を検証する
- ロールテストにはMoleculeの使用を検討する

## パフォーマンスと効率
- 長時間実行タスクには `async` と `poll` を使用する
- 独立したホストには `strategy: free` を活用する
- ローリング更新のバッチサイズを制御するために `serial` を使用する
- 不要な場合は `gather_facts: false` でファクト収集を最小化する
- 不必要な接続を避けるために `delegate_to` を賢く使用する
- 可能な場合はファクトをキャッシュする

## タスクフォーマット例
```yaml
- name: nginxがインストールされ実行されていることを確認
  ansible.builtin.package:
    name: nginx
    state: present
  become: true
  tags:
    - install
    - nginx
  notify: restart nginx

- name: nginx設定ファイルをコピー
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    owner: root
    group: root
    mode: '0644'
    validate: nginx -t -c %s
  become: true
  notify: reload nginx
  tags:
    - configure
    - nginx
```