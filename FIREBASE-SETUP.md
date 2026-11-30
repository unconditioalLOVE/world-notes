# 端末間の同期（Firebase）セットアップ

1. https://console.firebase.google.com で「プロジェクトを追加」（Googleアナリティクスは不要）。
2. **Authentication** → 「始める」→ ログイン方法で **メール/パスワード** を有効化。
3. **Firestore Database** → 「データベースを作成」→ 本番環境モード → ロケーションは asia-northeast1（東京）など。
4. Firestore の「ルール」タブに下を貼って公開（自分のデータは自分だけが読み書きできます）:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

5. プロジェクトの設定 → 「マイアプリ」→ ウェブ(</>)を追加 → 表示される設定値を、`firebase-config.js` に貼る:

```js
window.WN_FIREBASE = {
  apiKey: "...",
  authDomain: "xxxx.firebaseapp.com",
  projectId: "xxxx",
  appId: "..."
};
```
（apiKey は公開されても問題ありません。守っているのは上のルールです）

6. 5つのファイルを GitHub Pages に上げる。
7. アプリの レイヤー → 「同期」 → 新規登録（初回）／ログイン。他の端末でも同じアカウントでログイン。

- クラウドに保存するのは「この端末の内容でクラウドを上書き」を押した時だけです。
- 「今すぐ同期」はクラウドを書き換えず、この端末を最後に上書き保存した内容に置き換えます（この端末の方が作業が進んでいても同じです）。
- この端末に保存していない内容がある場合は、置き換える前に確認が出ます。
- 自動では保存も同期もしません。
- 圏外では今まで通り使えます。保存や同期は、つながってから行ってください（圏外で開いた場合は、つながってから開き直してください）。

---

## Gemini AI（世界統計の自動入力）

**いちばん簡単な方法：アプリの「アカウント」→「Gemini AI設定」にAPIキーを入れて保存します（この端末にだけ保存。以下の設定ファイルは不要）。**


**注意：GitHub Pages で公開している場合、`firebase-config.js` も誰でも読めます。そこにAPIキーを書くと他人に使われる恐れがあります。**
`index.html` / `app.js` にもキーは書かないでください。

### 方法A（推奨）プロキシを使う
Cloud Functions などでキーをサーバー側に持つプロキシを用意し、`firebase-config.js` にURLだけを書きます。

```js
window.WN_GEMINI = {
  proxyUrl: "https://YOUR_REGION-world-notes-321ad.cloudfunctions.net/geminiStats",
  model: "gemini-3.6-flash"
};
```

### 方法B（自分のパソコン内で試す時だけ。公開サーバーには置かない）

```js
window.WN_GEMINI = {
  apiKey: "あなたのGemini APIキー",
  model: "gemini-3.6-flash"
};
```

APIキーは https://aistudio.google.com/apikey で取得できます。
AIの回答は誤ることがあるので、追加する前に出典で数値を確かめてください。

---

## v41：地理・世界史モードの同期

従来の地理データはそのまま引き継がれ、世界史データは独立して保存されます。
「上書き」「今すぐ同期」、バックアップ／復元は両モードのデータをまとめて扱います。
地理ピンの世界史への反映設定も保存・同期されます。Firebaseの設定やルールの変更は不要です。
旧版からのバックアップには世界史データが含まれないため、復元すると世界史は空になります。
世界史のデータを保存した後は、全端末でv41以降を利用してください。旧版でクラウドを上書きすると世界史データが失われる可能性があります。
