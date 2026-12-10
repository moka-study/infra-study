# インフラ学習ログ

IT未経験からインフラエンジニアを目指して学習中です。手を動かした記録を残しています。

全体像の地図：
利用者 → DNS → ネットワーク → Linuxサーバー → nginx → ログ・監視

## Day 1（2026-12-03）全体像とDNS・ステータスコード
今日やったこと：
- PowerShellを開いて、実際にコマンドを打った
- `nslookup heartbeats.jp` → DNSが名前をIPアドレスに変換することを確認（heartbeats.jp = 34.149.100.243）
  - 家のルーター（buffalo.setup / 192.168.11.1）がDNSサーバーの役目をしていた
  - 「権限のない回答」はエラーではなく、公式ではない近くのDNSに聞いた答えという意味だった
- `curl.exe -I https://heartbeats.jp/` → **HTTP/1.1 200 OK**（成功）
  - server: nginx（アクセス先のサイト自体もnginxで動いていた）
  - date は GMT 表示で、日本時間と9時間の時差があった。ログ調査では時刻の表記に注意が必要
- `curl.exe -I https://heartbeats.jp/nai-page-pi` → **HTTP/1.1 404 Not Found**
  - サーバー（nginx）は正常に応答しているのに、ページだけが存在しない状態を確認
  - 404＝サーバーの故障ではなく「ページがない」、500＝サーバー内部の異常、と区別できた

## Day 2（2026-12-08）Docker Desktop 導入完了
- 最初のインストールで「Virtual Machine Platform が有効でない」エラーが出た
  - 管理者PowerShellで `wsl --install` を実行 →「操作は正常に完了しました」→ 再起動 → インストーラーを再実行（Per-user / WSL 2）で解決
  - エラーは失敗ではなく、Windows側の前提機能を入れる案内だった
- `docker --version` → Docker のバージョンを確認
- `docker run hello-world` → 「Hello from Docker!」が表示され、動作確認完了
  - 流れ：イメージ（hello-world）をDocker Hubから取得（Pull）→ コンテナを作成して実行 → 結果がターミナルに表示された

## Day 2（続き・同日夕方）UbuntuコンテナでLinuxコマンド初練習
- `docker run -it ubuntu bash` でUbuntuコンテナに入った（プロンプトが root@コンテナID:/# に変化）
- 練習したコマンド：
  - `pwd` → / （現在地の確認）
  - `ls` → bin・etc・home・var などを確認。etc＝設定、var＝ログ（var/log）の置き場所
  - `mkdir study` → フォルダ作成
  - `cd study` → 移動（プロンプトが /study に変化、pwdで /study を確認）
  - `echo hello > memo.txt` → ファイル作成
  - `cat memo.txt` → 中身「hello」を表示
- メモ：途中で「失敗した！」と感じた場面があったが、実際は成功していた（プロンプトの変化とpwdの結果で確認）。空のEnterはエラーではないことも確認。
- GitHubアカウントとリポジトリ（infra-study）を作成し、この学習ログを公開した

## Day 3（2026-12-10）nginxコンテナとアクセスログ
- `docker run -d -p 8080:80 --name nginx-study nginx` でnginxコンテナを起動し、ブラウザで http://localhost:8080 を開いて「Welcome to nginx!」を確認
  - 途中のエラーも読み解いた：コマンドの末尾（イメージ名）が欠けて「requires at least 1 argument」／ `docker lods` の綴り間違いで「unknown command」
- `docker logs nginx-study` でログを確認：
  - 起動ログ（[notice]、start worker processes）
  - アクセスログ：`172.17.0.1 - - [10/Dec/2026:06:59:58 +0000] "GET / HTTP/1.1" 200 896`（時刻はGMT表記で、日本時間と一致することを確認）
  - favicon.ico が無くて404＋[error]「No such file or directory」になるのを確認。「404＋ファイルがない」はサーバーの故障ではないと切り分けられた
- わざと存在しないページ（/nai-page-pi）を開いて404を作り、アクセスログとエラーログの両方に記録が増えることを確認
- 片付けに `docker stop nginx-study` で停止

次回：面談に向けた自己紹介と逆質問の確認

## 用語メモ（Day 1の復習）
- **DNS**：インターネットの「住所録の仕組み」。名前（heartbeats.jp）→ 数字の住所（IPアドレス 34.149.100.243）に変換する。スマホの連絡先と同じ感覚。
- **nslookup**：その住所録に「この名前の住所は？」と聞くコマンド。
- **curl.exe**：ブラウザを使わずに「このページをください」とお願いする道具。`-I` は本文はいらず返事の頭（200 / nginx など）だけ見せて、という指定。
- **nginx**：サーバーの受付係のソフト。あるページなら返す（200）、ないページなら「ありません」と答える（404）、答えられないお願いは奥のアプリに取り次ぐ。
- **Docker**：自分のPCの中に小さなLinuxサーバー入りの箱（コンテナ）を作れる仕組み。箱が壊れても捨てて作り直せばよく、失敗がPC本体に広がらない。
- **GMT**：イギリス・ロンドンのグリニッジを基準にした世界の時刻のものさし。日本時間（JST）はGMTより9時間進んでいる。ログ調査ではGMTに＋9時間する。
