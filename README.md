# for-pynthesis-skills

Pynthesisプロジェクト群 (specification/pynesis/pyntaxis/qurge) で共有する，GitHub issueの起票・対応を支援するClaude Codeスキル集と，共通の方針の決め方・コーディング規約を提供するプラグイン．  

## 導入手順

1. 利用したいプロジェクトの`.claude/settings.json`に，マーケットプレイスとプラグインの有効化と，Claude Codeの自動メモリ機能の無効化を記載する．  

   ```json
   {
     "extraKnownMarketplaces": {
       "for-pynthesis-skills": {
         "source": {
           "source": "github",
           "repo": "tt-and-tk/for-pynthesis-skills"
         }
       }
     },
     "enabledPlugins": {
       "for-pynthesis-skills@for-pynthesis-skills": true
     },
     "autoMemoryEnabled": false
   }
   ```

   このプラグインのスキル・方針の決め方・コーディング規約は，自動メモリ機能を使わないことを前提としている．プラグインからは自動メモリ機能の設定を入れられないため，プロジェクトごとに記載する．  

1. Claude Codeで`/plugin install for-pynthesis-skills@for-pynthesis-skills`を実行する．  

   インストール先は`--scope`で選べる(省略時は`user`)．  

   - `user`: ユーザーホーム配下の`~/.claude/settings.json`に登録される．どのプロジェクトのリポジトリにも属さない設定のため，一度実行すれば，以降は別プロジェクト・別セッションでも再インストール不要．**複数プロジェクトで共有利用する本プラグインでは，このスコープでの導入を推奨する**  
   - `project`: リポジトリ直下の`.claude/settings.json`に登録される．このファイルはリポジトリにコミットされる想定のため，クローンした他のメンバーにも共有される  
   - `local`: リポジトリ直下の`.claude/settings.local.json`に登録される．このファイルは通常`.gitignore`で除外されリポジトリにコミットされないため，自分のローカル環境限定になる  

## 更新手順

このリポジトリの内容(スキル等)を更新しても，インストール済みのプラグインは自動的には最新化されない．更新内容を反映するには以下を実行する．  

1. マーケットプレイスのメタデータをGitHub上の最新コミットへ更新する．  

   ```
   claude plugin marketplace update for-pynthesis-skills
   ```

1. インストール済みプラグイン本体を最新化する．  

   ```
   claude plugin update for-pynthesis-skills@for-pynthesis-skills --scope user
   ```

   `--scope`を省略すると，実行したディレクトリに`local`・`project`スコープの登録があればそちらだけが更新され，`user`スコープは古い版のまま残る．`user`スコープで導入した場合(推奨)，セッションに読み込まれるのは`user`スコープの版であるため，`--scope user`を指定する．`local`・`project`スコープで導入した場合は，そのスコープを`--scope`で指定する．反映にはClaude Codeの再起動が必要．  

   `user`スコープで導入していても，Claude Codeを起動したディレクトリ(worktreeを含む)ごとに`project`スコープの登録が作られ，`claude plugin list`に版の異なる登録として並ぶ．これらの版は読み込まれないため，更新も削除も不要である(`claude plugin uninstall --scope project`は，コミット対象の`.claude/settings.json`から`enabledPlugins`の記載まで消してしまうため使わない)．  

## 含まれる内容

### スキル

- `issue-create`: 課題や要望をGitHub issueとして起票する  
- `issue-resolve`: GitHub issueに対応する(調査・ブランチ作成・修正・PR作成)．1issue=1回の実行が単位．複数リポジトリに及ぶissueも1セッションでまとめて対応できる  

### 方針の決め方

`planning-guide.md`に，修正の構成と名前を決めるときに確かめる事柄を持つ．`issue-resolve`が，修正方針を決めるときと，修正の途中で構成や名前を決めるときに読む．  

### コーディング規約

`coding-conventions.md`に，言語によらない項目と，言語ごとの書き方から成るコーディング規約を持つ．プラグインのSessionStartフック(`hooks/hooks.json`)が，再開(resume)を除くセッションの開始時などにその内容を出力し，文脈に読み込ませる(再開したセッションは，以前に読み込んだ規約を会話の履歴として引き継ぐため)．`issue-resolve`の自動レビューでは，規約に従っているかを確かめるレビュアーへ，規約のファイルの場所を示す．  

## 変更するときの決まり

### 本文の置き場所

方針の決め方の本文は`planning-guide.md`だけが，コーディング規約の本文は`coding-conventions.md`だけが持つ．それぞれを変えるときは，そのファイルだけを直す．  

### issue-resolveで修正するときに従うファイル

`issue-resolve`でこのリポジトリを修正するときは，修正方針の承認の後，修正中の`planning-guide.md`と`coding-conventions.md`に従う．導入済みのプラグインにあるファイルは，プラグインを更新するまで修正前の内容のままであるためである．従うファイルの決め方は，`issue-resolve`の「手順4で従う規約と方針の決め方」が定める．  
