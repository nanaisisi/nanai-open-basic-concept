# システム全体構成マップ（計画段階・Mermaid 図解）

状態: 計画・設計段階（一部ローカル推論・エージェント連携を検証中）

本ドキュメントは、3 階層デバイス構成、エージェント連邦、クラウド／ローカル推論基盤、およびモバイル端末との連携経路の全体像を Mermaid 図で示す計画構成マップである。

## 全体構成図（3 階層 × エージェント連邦 × クラウド／ローカル）

```mermaid
flowchart TB
    subgraph T1["Tier 1: Edge / Mobile - モバイル端末群 (バッテリー保護・外部化前提)"]
        MOB["スマホ端末 (ローカルLLM対象外)"]
        LAPTOP["ノート PC 端末 (ローカルLLM対象外)"]
    end

    subgraph CLOUD["クラウド領域 (独立領域 + 常用2層)"]
        subgraph G_AREA["Google 独立領域"]
            GEM_APP["Gemini アプリ (対話窓口)"]
            AGY_C["Antigravity 主力枠"]
            G_CLOUD["Google AI API (サブスク特典消費 / 契約詳細非公開)"]
        end
        subgraph GH_AREA["GitHub 領域"]
            GH_COPILOT["GitHub Copilot"]
            GH_RELAY["GitHub (リポジトリ・Issue・非同期 handoff 中継)"]
        end
        subgraph FREE_C["常用・無料枠 (外部サブエージェント)"]
            OC_FREE["OpenCode Free (無料モデル枠)"]
            SAKURA["さくらの AI Engine (国内・無償枠)"]
        end
        SAKANA_API["Sakana API (日本拠点)"]
        MUSE["Meta Muse (窓口・記憶・設計整理)"]
    end

    subgraph T3["Tier 3: Local Primary - メイン PC ホスト (GUI + ヘッドレス併用 / AC主力)"]
        subgraph T3_GUI["GUI 層 (画面操作)"]
            subgraph T3_EDITORS["エディタ"]
                AGY_L["Antigravity IDE (主力 / 設計・実装・完遂)"]
                VSCODE["VS Code (現状 GitHub Copilot 専用)"]
                ZED["Zed Preview (ローカル系エディタ / ACP連携)"]
            end
            DT_APPS["アプリ・ブラウザ窓口 (Gemini / Meta Muse / GitHub Web)"]
        end
        subgraph T3_HEADLESS["ヘッドレス層 (CLI / ローカル API / バックグラウンド)"]
            subgraph T3_AGENTS["エージェント"]
                HERMES["Hermes Agent (自律実行・自動化・複数プロファイル)"]
                OPENCODE["OpenCode (独立CLI・ACPコーディングエージェント)"]
            end
            subgraph T3_RUNTIME["ローカル推論サーバー"]
                LMS["LM Studio / llama.cpp (GGUF・OpenAI互換 API)"]
                LRT["LiteRT-LM (.litertlm・OpenAI互換 serve)"]
            end
            subgraph T3_LONEBOTH["独立システム (設計・実験段階 / 未運用)"]
                LB_C["loneboth PC 側 (独自設計 / Burn / 外部互換IFなし)"]
            end
        end
    end

    subgraph T2["Tier 2: Local Resident - Raspberry Pi 5 ホスト (ヘッドレス常駐 / AC)"]
        PI_HERMES["Hermes Agent on Pi (常駐ノード側フロントエンド)"]
        PI_SAKANA["Sakana Code (独立CLI・未使用)"]
        PI_LLM["軽量常駐枠: LiteRT-LM / llama.cpp"]
        PI_SVC["Tailscale / Samba / systemd"]
        subgraph T2_LONEBOTH["独立システム (設計・実験段階 / 未運用)"]
            LB_D["loneboth 常駐側 (独自設計 / SQLite WAL / Burn / 外部互換IFなし)"]
        end
    end

    HANDOFF["handoff/ (エージェント間の非同期ファイル受け渡し / Git 管理)"]

    %% Tier 1 -> クラウド / 常駐受け口
    MOB --> GEM_APP
    MOB --> MUSE
    MOB -.->|非同期タスク・確認| GH_RELAY
    MOB -.->|通知・軽量受け口 / Tailscale| T2
    LAPTOP --> GEM_APP
    LAPTOP --> MUSE
    LAPTOP -.->|非同期タスク・確認| GH_RELAY
    LAPTOP -.->|Tailscale 閉域| T2

    %% クラウド内連携
    GH_RELAY --> GH_COPILOT

    %% エディタ層・デスクトップ窓口 (左から Antigravity IDE -> VS Code -> Zed Preview)
    AGY_L --> AGY_C
    AGY_L -.->|外部サブエージェント / 国内処理| HERMES
    AGY_L -.->|外部サブエージェント| OPENCODE
    VSCODE --> GH_COPILOT
    ZED -.->|ACP クライアント| HERMES
    ZED -.->|ACP クライアント| OPENCODE
    DT_APPS --> GEM_APP
    DT_APPS --> MUSE
    DT_APPS --> GH_RELAY

    %% エージェント層 -> クラウド / ローカル推論層
    HERMES --> G_CLOUD
    HERMES -->|専用プラグイン| SAKURA
    HERMES --> LMS
    HERMES --> LRT
    OPENCODE --> OC_FREE
    OPENCODE --> LMS

    %% 受け渡し・常駐ノード・独立システム
    GH_RELAY <--> HANDOFF
    MUSE <--> HANDOFF
    AGY_L <--> HANDOFF
    HERMES <--> HANDOFF
    PI_SVC <-->|Tailscale 閉域| T3
    PI_HERMES --> PI_LLM
    PI_HERMES -.->|"高度推論・外注（未決定）"| G_AREA
    PI_SAKANA -.->|"未使用"| SAKANA_API
    LB_D <-.->|独自設計 / 未運用| LB_C
```

## 設計上のポイント（計画前提）

- **バッテリー駆動端末の外部化**: Tier 1（スマホ・ノート PC）は発熱・消費電力・耐久温存のためローカル LLM の対象外とし、日常対話や非同期連携はクラウド（Gemini アプリ / Muse / GitHub）経由、秘匿・常時監視・実機指示は Tailscale 閉域で常駐の Raspberry Pi 5 を受け口とする計画。
- **AC 電源側のローカル中核**: Tier 2（Raspberry Pi 5）と Tier 3（デスクトップ PC）をローカル中核とし、推論ランタイムは LM Studio（`llama.cpp` / GGUF）と LiteRT-LM（`.litertlm`）の二本立てとする。
- **クラウド外注と主導権の分離**: 高度な推論が必要な場合のみ Google 独立領域や無料枠クラウドへ外注し（Raspberry Pi 5 からの Google 利用は未決定）、記憶・規約・最終判断の主導権はローカル側に保持する。
- **非公開要素の扱い**: 固有端末名、ハードウェアスペック詳細、個人契約・利用枠、固有プロファイル名、通知連携詳細は本図に含めない（必要に応じて `[REDACTED]` 扱い）。

## 関連ドキュメント

- [README](../README.md)
- [エージェント連邦アーキテクチャ](agent-federation.md)
- [エージェント間受け渡し規約（handoff）](handoff-protocol.md)
- [多層 LLM・ローカル推論運用戦略](llm-and-runtime-strategy.md)
- [恒常性・自律プロセス統御ループ概念（loneboth）](homeostasis-loop-concept.md)
