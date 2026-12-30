# サービスごとのモデルの目安と、追加課金の確認日

<!-- 配布物。編集は必ず原本(ai-workspace-rules/skills/ai-delegation)側で行い、
     各リポジトリ側では変更しないこと。distribute.sh で同期される。 -->

確認日: 2026-12-29。モデルは入れ替わるため、任せる前に `orchestrator_capabilities` の一覧と照らし、違えば一覧を優先する。ここに書く割り当ては、考えるときの目安であり固定の決まりではない。作業に合わせて変えてよい。品質と使用量は測っていない。

## 使ってよい接続と、追加課金の確認

T3 Code の接続名ごとに、サブスクでのログインか(AI が Mac で確認)と、追加課金が無効か(本人が確認)を記録する。ここに無い接続は使わない。

- `claudeAgent`: Claude のサブスク(Pro)でログイン、API キーの設定なし。usage credits は無効。2026-12-29
- `codex`: ChatGPT でログイン、API キーの設定なし。クレジットと自動購入は無効。2026-12-29
- `antigravity`: 個人の Google アカウントでログイン(`oauth-personal`)、API キーの指定なし。AI credit overages は無効。2026-12-29

設定やプランを変えたと本人から聞いたら、原本(`../ai-workspace-rules/skills/ai-delegation/references/services.md`。各リポジトリ直下から見たパス)を直す。配布先の写しは直接直さない。Windows の PC で使うときは、そこでのログイン方式を確かめて書き足す。

## Claude(Claude Code)

- 設計・難しい実装・検収: Claude Opus 5.6 / high
- 通常の実装: Claude Sonnet 5.6 / medium
- 調査・一覧作り・定型の整理: Claude Haiku 5.5 / low
- ほかのモデル(Fable 5.2 など)は、本人が指定したとき

## Antigravity(Gemini)

- 設計・レビュー・難しい実装: Gemini Neon / high。公式の説明では、1つのモデルで最も深く考えさせる作業向き
- 通常の実装: Gemini Helium / medium。公式の説明では、的を絞った実行・頻繁なコーディング・並行する作業役向き
- 調査・一覧作り: Gemini Helium / low
- Gemini Hydrogen は、Helium が使えないとき。Gemini Carbon は、Neon と別の上位モデルで比べたいとき
- `Orchestrator (Neon)`: チャットのモデルとして選ぶと、計画は Neon、実行は Helium が自動で受け持つ。Antigravity だけで設計と実装を分けるなら、これが最も手軽
- Gemini の各モデルは同じ使用量の枠を分け合う。Antigravity の中にも Claude(Opus 5.5 / Sonnet 5.5、エフォート low〜high)がある。Antigravity から Claude を呼ぶときは、Claude サブスク枠(`claudeAgent`: Opus 5.6 / Sonnet 5.6 / Haiku 5.5 等)と Antigravity 枠内の Claude(`antigravity`: Opus 5.5 / Sonnet 5.5)のどちらを使うか必ず事前に確認し、本人が選んだ枠を使う

## Codex(ChatGPT)

ChatGPT のプランで選べるモデルが変わる。2026-12-29 時点は無料プランで(Plus は 2026-12-19 に終了)、軽量の Luna だけが選べる。

今の割り当て(モデルが1種類のため、エフォートで使い分ける):

- 設計・レビュー: GPT-6 Luna / high
- 通常の実装: GPT-6 Luna / medium
- 調査・一覧作り: GPT-6 Luna / low
- 難しい設計や重要なレビューは、Claude Opus か Gemini Neon を優先する

Plus に戻り、一覧に出てきたとき:

- 設計・難しい調査: GPT-6.3 Astra / high
- 通常の実装: GPT-6.2 Sol / medium
- 調査・定型作業: GPT-6 Luna / high(公式は、Luna を作業役に選ぶなら high から始めることを勧めている)

## レビュー役の選び方

作った AI とは別の会社のモデルを優先する(機密のある3リポジトリでは、本人が相手を指定したときだけ。ほかは同じ会社の別モデルにする)。同じ会社のモデルは、同じ見落としをしやすい(推測)。

- Claude が作ったもの: Gemini Neon / high
- Gemini が作ったもの: Claude Opus 5.6 / high
- Codex が作ったもの: Gemini Neon / high、または Claude Opus 5.6 / high

## 使用量の枠

- 同じサービスの中で分けても、使う枠は同じ。軽いモデルに回すと、同じ枠が長くもつ見込み。
- 別の枠を使えるのは、他社の AI に渡したときだけ。
- Antigravity から Claude を呼ぶ場合、`claudeAgent` を選ぶと Claude サブスクの別枠を使い、`antigravity` を選ぶと Antigravity 側の枠を使う。
