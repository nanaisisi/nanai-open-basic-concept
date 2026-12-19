# Hermes Agent における さくらの AI Engine 統合・運用ノウハウ

ローカルのエージェント実行環境（Hermes Agent）から、さくらインターネットの国内推論基盤「さくらの AI Engine（`https://api.ai.sakura.ad.jp/v1`）」を安定して使うための、専用 Model Provider Plugin 実装・ハマりどころ・プロファイル運用ノウハウ。

確認日: 2026-12-19

## 1. 全体方針とプロファイル分離

- **国内処理・無償枠の分離**: さくらの AI Engine の基盤モデル無償プラン（月 3,000 リクエスト・超過時 HTTP 429・自動課金なし）は、専用プロファイル（例: `sakura-free`）へ分離して運用する。
- **課金境界の維持**: `sakura-free` の `fallback_providers` には有料 API を混ぜず、無償枠内の別モデルのみ（またはローカル LLM）へ退避させる。
- **API 課金枠とサブスク枠の混同防止**: 開発者向け API キー運用と消費者向けサブスク特典枠は別プロファイル・別手順で管理し、どのプロファイルでも認証トークンや `.env` の中身をプロンプトに渡さない。

## 2. カスタムプロバイダー運用で踏む罠

OpenAI 互換のカスタムプロバイダー定義（`config.yaml` の `providers:`）のまま使うと、次の問題が起きやすい。

1. **`reasoning_effort: minimal` で HTTP 400 になる**: モデルごとに受け付ける `reasoning_effort` が異なり、非対応値を送ると即エラーになる。
2. **`/v1/models` に非チャットモデルが混入する**: Embedding（`multilingual-e5-large`, `preview/Qwen3-Embedding-4B-FP16`）や音声認識（`whisper-large-v3-turbo`）までチャット候補に表示される。
3. **コンテキスト長が取得できず誤認識する**: `/v1/models` がコンテキスト長を返さないため、クライアント側で 256K や 1M に誤認識し、自動圧縮が遅れる。
4. **Vision / Tools / Reasoning 対応が未宣言**: モデルごとの能力が正しく認識されず、ルーティングやモデルピッカー表示が最適化されない。
5. **同名カスタム定義の優先順位の罠**: プラグイン導入後でも `config.yaml` の `providers:` に同名の `sakura:` が残っていると、そちらが優先されてプラグインが効かない。

## 3. 専用 Model Provider Plugin の設計ポイント

パッケージ版／Microsoft Store 版のアプリ本体は書き換えず、ユーザー領域の `plugins/model-providers/sakura/` にプラグインを配置する。これによりアップデートで上書きされない。

- 構成ファイル: `plugin.yaml`（`kind: model-provider`）、`__init__.py`（`SakuraAIProfile` を `sakura` として登録）
- 配置先（プロファイル単位で探索されるため、利用する各 `$HERMES_HOME` 配下に配置）:
  - メインプロファイル: `%LOCALAPPDATA%\hermes\plugins\model-providers\sakura\`
  - 無償枠専用プロファイル: `%LOCALAPPDATA%\hermes\profiles\sakura-free\plugins\model-providers\sakura\`

### 3.1 実装した主なガード

- **`build_api_kwargs_extras()` / `supported_reasoning_efforts()`**: モデル別に `reasoning_effort` を許可値へ自動クランプする（非推論モデルではパラメータ自体を省略する）。
- **`fetch_models()`**: Embedding・音声認識モデルを除外し、主要チャットモデルの優先順でソートする。
- **`model_capabilities` / `get_model_context_length()`**: コンテキスト長、Vision、Tool Calling、Reasoning の対応可否を明示宣言する。
- **未知モデルへの安全側デフォルト**: 新しい `preview/` モデルが追加された場合は、コンテキスト長 `131,072`、推論レベル `low` / `medium` / `high` クランプを既定適用する。

## 4. モデル別の `reasoning_effort` と能力一覧

実 API 検証でハマりやすかったポイントと、プラグイン側での制御内容（`preview/` モデルは提供側の変更で入れ替わる可能性がある）。

| モデル ID | 想定コンテキスト長 | `reasoning_effort` 制御 | Vision | 主な用途・注意点 |
| --- | --- | --- | --- | --- |
| `preview/DeepSeek-V4.1-Flash-1017` | 131,072 | `low` / `high` / `xhigh` / `max` のみ（`minimal` / `medium` は 400 のため `low` へ補正） | 対応 | 主力モデル（コーディング・エージェント） |
| `preview/Kimi-K2.7-Code` | 131,072 | `low` / `medium` / `high` | 非対応 | コーディング特化 |
| `preview/Qwen3.6-35B-A3B` | 131,072 | `low` / `medium` / `high` | 対応 | フォールバック第 1 候補・軽量マルチモーダル |
| `preview/GLM-5.3-Flash` | 131,072 | `low` / `medium` / `high` | 対応 | フォールバック第 2 候補・既定 Auxiliary |
| `preview/gemma-4-31B-it` | 131,072 | `low` / `medium` / `high` | 対応 | 汎用・マルチモーダル |
| `gpt-oss-120b` | 131,072 | `low` / `medium` / `high`（`minimal` は 400） | 非対応 | 大規模オープンウェイト |
| `preview/Qwen3-VL-30B-A3B-Instruct` | 131,072 | 送信しない（非推論） | 対応 | 既定 Vision モデル |
| `llm-jp-3.1-8x13b-instruct4` | 32,768 | 送信しない（非推論。`minimal` は 400） | 非対応 | 国産モデル |
| `preview/Phi-4-mini-instruct-cpu` | 32,768 | 送信しない（非推論） | 非対応 | 軽量 CPU モデル |
| `preview/Qwen3-0.6B-cpu` | 32,768 | 送信しない（非推論） | 非対応 | 超軽量 CPU モデル（Tool Calling 無効扱い） |

## 5. 設定例と疎通確認

### 5.1 API キー（対象プロファイルの `.env`）

```env
SAKURA_API_KEY=<さくらの AI Engine アカウントトークン>
```

### 5.2 `config.yaml`（`sakura-free` 例）

旧カスタム定義 `providers.sakura` を削除したうえで、次のように設定する。

```yaml
model:
  default: preview/DeepSeek-V4.1-Flash-1017
  provider: sakura
  base_url: ''
  api_mode: chat_completions

fallback_providers:
  - provider: sakura
    model: preview/Qwen3.6-35B-A3B
  - provider: sakura
    model: preview/GLM-5.3-Flash

agent:
  reasoning_effort: low
```

### 5.3 動作確認コマンド（Windows / PowerShell 例）

```powershell
# 認識状態の確認（Provider: Sakura AI Engine が表示されること）
& "$env:LOCALAPPDATA\hermes\bin\hermes.exe" -p sakura-free status

# 実 API 疎通確認（1 ターン単発）
& "$env:LOCALAPPDATA\hermes\bin\hermes.exe" -p sakura-free chat -q "Reply with exactly: SAKURA_OK" --max-turns 2 -Q
```

### 5.4 別プロファイルへの展開

Model Provider Plugin はプロファイル（`$HERMES_HOME`）単位で探索されるため、別プロファイルでも使いたい場合は次の 2 ステップを実施する。

1. `plugins\model-providers\sakura\` を対象プロファイルの同パスへコピーする。
2. 対象プロファイルの `.env` に `SAKURA_API_KEY` を追加する。

## 6. 運用上の注意点

- **無償枠（月 3,000 リクエスト）と HTTP 429**: 上限到達時や混雑時は自動で有料課金されず HTTP 429 が返る。継続失敗時はローカル LLM へ逃がすか別枠へ明示切替する。
- **`auxiliary.*` による枠消費に注意**: タイトル生成や要約圧縮（`auxiliary.*`）が `auto` だと裏側でもリクエスト枠を消費する。節約したい場合はローカル LLM へ逃がす。
- **モデル追加・終了時の保守**: `preview/` モデルの入れ替わり時は、`plugins/model-providers/sakura/__init__.py` の `_PREFERRED_ORDER`・`_SAKURA_MODEL_CAPABILITIES`・推論レベル判定を更新する。
- **バックアップと復旧性**: 大規模な更新やプロバイダー移行の前には、設定ファイルと状態 DB のバックアップを退避する。

## 7. `[REDACTED]`（非公開枠）

固有プロファイル名（無償枠以外の個人運用分）、契約・利用枠の詳細、ローカル環境固有の識別子・絶対パス、および個人利用に紐づく外部連携プラグイン一覧は `open` 側には記載しない。

## 関連ドキュメント

- [README](../README.md)
- [多層 LLM・ローカル推論運用戦略](llm-and-runtime-strategy.md)
- [エージェント連邦アーキテクチャ](agent-federation.md)
