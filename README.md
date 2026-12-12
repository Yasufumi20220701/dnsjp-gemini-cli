<img src="assets/icon.png" width="72" height="72" alt="DNSJP">

# DNSJP for Gemini CLI

パソコンの Gemini CLI から、自分が管理するドメインのメール認証、TLS 証明書の期限、メール移転後の受信先を確認します。架空の診断例と月間利用量の試算は、DNSJP に登録せずに試せます。

Check email authentication, TLS certificate expiry and mail routing for domains you manage. This local Gemini CLI extension includes a Node.js MCP server. Try the fictional example and usage estimate without a DNSJP account. Live checks require a DNSJP API key and a list of permitted domains.

## 最初の使い方

1. Gemini CLI と Node.js 20.19 以上が使えるパソコンを用意します。個人向け Gemini アプリはこの拡張を読み込めません。
2. このリポジトリをダウンロードして展開します。ターミナルで `gemini-extension.json` があるフォルダーに移り、`gemini extensions install .` を実行します。表示された変更内容を確認してから許可してください。別の DNSJP 接続がある場合は重複登録を避けます。
3. 新しいセッションを開き、`/extensions list` で DNSJP が有効なことを確認します。
4. 「DNSJP で架空のメール認証診断を見せて。実照会はしないで」と依頼します。例と試算では DNSJP の API に通信しません。

## 管理ドメインを確認する

[DNSJP に会員登録](https://dnsjp.jp/signup?intent=api&plan=free)し、メール認証を済ませます。[会員画面](https://dnsjp.jp/dashboard/)で本人の API キーを取得します。次の2つの環境変数を端末の秘密情報管理機能から Gemini CLI の起動時に渡します。

| 環境変数 | 内容 |
|---|---|
| `DNSJP_API_KEY` | 本人の DNSJP API キー |
| `DNSJP_DOMAINS` | 管理するホスト名を半角カンマ区切りで指定。サブドメインも個別に指定 |

API キーをチャット、ファイル、コマンドの引数や履歴に入力しないでください。ほかの拡張やプロジェクトの設定も確認し、認証情報を扱える信頼済みの環境で起動してください。

## 依頼の例

実照会には許可した対象のドメイン名を添えます。移転後のメール受信先を確認するときは、想定する受信ホスト名も指定します。

| 目的 | 依頼の例 |
|---|---|
| 月間利用量の試算 | 5サイトで毎日2項目を30日間調べると、月に何回必要？ |
| メール認証 | SPF、DKIM 候補、DMARC を調べて、未判定の項目を分けて |
| 証明書 | TLS 証明書の有効期限と残り日数を教えて |
| メール移転 | 指定した移転先が公開 MX に含まれるか確認して |
| 運用レポート | 直近7日間の DNS 変更と証明書の警告、診断点数の推移、DMARC の集計をドメイン別にまとめて |

運用レポートは Starter、Pro、Enterprise で利用できます。[読み取り許可](https://dnsjp.jp/dashboard/#member-report)で対象を1件ずつ許可し、接続設定にも同じ名前を指定します。会員画面で許可した情報は、その API キーを使うすべての接続から読めます。1回の依頼で最大5件まで指定できます。記録がない期間は正常と判断できません。

## 利用枠と情報の共有

実照会では対象名と認証情報を DNSJP の API に送り、照会や診断結果が記録されることがあります。想定した受信先は端末内で照合します。会話サービスには入力内容と結果の要約が渡ります。共有できる情報だけを入力してください。

実照会は1項目・1ドメインにつき1回の API 枠を使い、読み取りの許可不足で失敗した場合も計上されることがあります。試算は実際の残り枠や請求額を示すものではありません。メールの到達、実際の署名の有無、証明書の自動更新の成否は別に確認してください。

## 利用を止める

`gemini extensions disable dnsjp` を実行し、セッションを再起動します。必要に応じて起動時の環境変数の受け渡しを停止し、会員画面の読み取り許可を解除します。DNS の書き換え、監視設定の変更、購入や契約変更はこの拡張からはできません。

[API の説明](https://dnsjp.jp/api.html) ・ [利用規約](https://dnsjp.jp/terms.html) ・ [プライバシーポリシー](https://dnsjp.jp/privacy.html) ・ [お問い合わせ](https://dnsjp.jp/contact.html) ・ [同梱ライブラリの利用条件](THIRD-PARTY-NOTICES.txt)

提供者　井上康文
