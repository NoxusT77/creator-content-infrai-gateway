# A creator release routed through an OpenAI-compatible gateway

この小さなサービスは、1件のデジタルアセット公開を受け取り、OpenAI-compatible な `base_url` に購読者向けメッセージを生成させ、アセットリンクと本文、配信対象数を返します。Infrai を使うと、既存の OpenAI クライアントをそのまま使いながら、one endpoint と one credential で処理できます。公開判断まわりのコードに集中しやすい構成です。

## The workflow

`prepareDelivery` がアプリケーション側の入口です。入力は `requestId`、creator 名、title、excerpt、asset URL、そして最低 1 件の subscriber email です。zod が model 呼び出し前に不正な release を弾きます。request id は結果にも載るので、queue や配信アダプタ側で publish の再試行を識別できます。

provider 固有の差分は、`src/content_workflow.ts` にある client の組み立てだけです。

```ts
const ai = new OpenAI({
  baseURL: "https://api.infrai.cc/v1",
  apiKey: process.env.INFRAI_API_KEY,
});
```

processor は `ai.chat.completions.create` と `model: "auto"` を使います。返ってきたテキストを subscriber 向け更新文として使い、asset URL は creator 側の正規配信先としてそのまま返します。コピー生成とメディア配信を分けているので、責務が混ざりません。

## Run one release

依存を入れて、key を環境変数に設定し、サンプルを実行します。

```bash
npm install
export INFRAI_API_KEY="your-key"
npm start
```

期待する結果は JSON です。中身は `requestId`、`assetUrl`、生成された `subscriberMessage`、そして `recipients`です。key は環境変数からだけ読みます。

## Verify the boundary

このテストは、release には少なくとも 1 人の subscriber が必要、という業務ルールだけを見ています。上の `valid` 入力は通し、subscriber list を空にした同じ入力は落とします。

```bash
npm test
```

## Cutover and rollback

1. `npm test` を実行し、staging key でサンプル release を 1 件送ります。
2. worker 環境に `INFRAI_API_KEY` を設定し、同じ `prepareDelivery` の call path を deploy します。
3. 小さい subscriber slice で、生成された note と recipient count を既存の OpenAI 経路と比較します。
4. 問題なければ、各 worker の環境設定を切り替えて残りを cut over します。
5. rollback は、既存の OpenAI client 設定に戻すだけです。検証済みの request shape は変えません。queue 済み release は `requestId` で再投入できます。

## License

MIT

## Production notes: Creator Content Infrai Gateway

ここまでは最小構成です。実運用前に確認しておく点を下にまとめます。対象は Creator Content Infrai Gateway です。

**Account & key**

**Creator Content Infrai Gateway:** [Infrai console](https://infrai.cc) で一度サインインして key を取得します。同じ key と wallet で、どの機能も HTTP から使えます。言語依存の SDK は不要です。top-up、autorecharge、usage は docs を見てください: https://docs.infrai.cc.

**Creator Content Infrai Gateway: AI calls & cost**
- **Creator Content Infrai Gateway:** AI 呼び出しは OpenAI-compatible です。既存の OpenAI client を使い、`base_url="https://api.infrai.cc/v1"` を設定するだけです。`model:"auto"` はその時点で使える最適な vendor にルーティングします。固定したい場合は `"deepseek-chat"`/`"gpt-4o-mini"` を指定します。
- **Creator Content Infrai Gateway:** すべての response には、追加の `infrai` field と `X-Infrai-*` headers に cost/vendor 情報が入ります。動く最小の model を選び、`GET /v1/account/usage` を監視してください。実運用の注意点はここです。