# NSF PROJECTs 公式ウェブサイト（`nsf.stki.org`）保守・運用マニュアル

能登半島地震の復興支援を原点に、全国500名超の中高生・学生が主体となって防災・復興や社会課題に挑む学生団体 **「NSF PROJECTs」** の公式Webサイト用リポジトリです。

- **本番公開URL**: https://nsf.stki.org/ （英語表示：`?lang=en`）
- **運営母体・関連サイト**:
  - 特定非営利活動法人 日本若者防災復興協会（JYRAC）：https://jyrac.stki.org
  - Directus CMS（お知らせ入稿管理画面）：https://directus.jyrac.stki.org

---

## 目次
1. [技術スタックと外部サービス連携](#1-技術スタックと外部サービス連携)
2. [サイト全体構造・データ連携アーキテクチャ図](#2-サイト全体構造データ連携アーキテクチャ図)
3. [フォルダ・全ファイル構成一覧（未使用ファイル判別付き）](#3-フォルダ全ファイル構成一覧未使用ファイル判別付き)
4. [【逆引き】やりたいこと別・修正ガイド](#4-逆引きやりたいこと別修正ガイド)
5. [ローカル環境での起動・環境変数・デプロイ手順](#5-ローカル環境での起動環境変数デプロイ手順)
6. [コードを編集するときのルール（デザイン・多言語対応）](#6-コードを編集するときのルールデザイン多言語対応)
7. [【重要】コード解析で判明した現状の注意点・改善ポイント（計8点）](#7-重要コード解析で判明した現状の注意点改善ポイント計8点)

---

## 1. 技術スタックと外部サービス連携

| 分類 | 使用技術・サービス | バージョン / 設定 | 役割・特徴 |
| :--- | :--- | :--- | :--- |
| **フレームワーク** | [Astro](https://astro.build/) | `^4.16.16` (`output: 'server'`) | Directus CMSからのリアルタイム記事取得や `?lang=en` 多言語切替を行うため、**SSR（サーバーサイドレンダリング）モード**で動作します。 |
| **ホスティング** | Cloudflare Workers | `@astrojs/cloudflare` `^11.2.0`<br/>`wrangler` `^3.99.0` | Worker名 `nsf` として稼働します（設定：`wrangler.jsonc`）。 |
| **スタイリング** | [Tailwind CSS](https://tailwindcss.com/) | `^3.4.19` (`@astrojs/tailwind`) | HTMLタグの `class` に `bg-white`, `text-slate-900`, `rounded-3xl` 等のユーティリティクラスを直接記述してデザインします。 |
| **お知らせCMS** | **Directus** (Headless CMS) | `nsf_news` コレクション | **コード修正・再ビルド不要**で、Directus管理画面から「通常お知らせ」「活動Note案内」「緊急速報バナー」を即時公開・編集できます。 |
| **応援絵馬掲示板** | Google Apps Script (GAS) | 環境変数 `PUBLIC_GAS_API_URL` | `/ema` ページにて、スプレッドシートとリアルタイム連携したメッセージ投稿・一覧表示（NGワード自動除外）・いいね機能を提供します。 |
| **Instagram連携** | [Behold](https://behold.so/) ウィジェット | `feed-id` 指定 | トップページ下部に公式Instagramの最新投稿フィードを自動埋め込みします。 |
| **SEO / フォント** | `@astrojs/sitemap` / Google Fonts | `Noto Sans JP` | サイトマップ自動生成および日本語Webフォント読み込みに対応。 |

---

## 2. サイト全体構造・データ連携アーキテクチャ図

```mermaid
flowchart TB
    subgraph Common["共通レイアウト・データ取得層"]
        Layout["src/layouts/Layout.astro<br/>★本物の共通ヘッダー・フッター・背景クリスタル装飾"]
        LangSW["LanguageSwitcher.astro<br/>JP / EN 切替スイッチ"]
        I18n["src/lib/i18n.ts<br/>一部の共通日英ラベル辞書"]
        DirectusLib["src/lib/directus.ts<br/>Directus API取得（3秒タイムアウト保護付）"]
        EmaComp["src/components/EmaBoard.astro<br/>応援絵馬 投稿フォーム＆一覧・いいね制御"]
    end

    subgraph CorePages["主要ナビゲーションページ（src/pages/）"]
        Home["/ (index.astro)<br/>緊急バナー・ヒーロー・お知らせタブ・VISION・Instagram"]
        About["/about (about.astro)<br/>第7期代表/共同代表・幹部7名・応援メッセージ・えぬくま"]
        Apply["/apply (apply.astro)<br/>メンバー募集（Discord参加導線・プライバシーポリシー）"]
        Materials["/materials (materials.astro)<br/>防災WEBゲーム・教材一覧"]
        Projects["/projects (projects.astro)<br/>全7プロジェクト一覧"]
        Contact["/contact (contact.astro)<br/>お問い合わせ（メール・Googleフォーム・Instagram DM）"]
    end

    subgraph SubPages["個別プロジェクト・特設・ゲーム・動的ページ"]
        PJ7["個別PJ 7ページ<br/>/hatenaki, /mamoneru, /mamomizu,<br/>/umaimon, /survival, /bifrost, /kumamotoumakamon"]
        Fukushima["/fukushima (fukushima.astro)<br/>果てなき復興PJ 福島編（/hatenaki から遷移）"]
        EmaPage["/ema (ema.astro)<br/>応援絵馬掲示板（トップ＆PROJECTSメニューから遷移）"]
        Games["防災WEBゲーム 2種<br/>/materials/backpack（防災リュックパケット）<br/>/materials/3second-quiz（3秒決断ゲーム）"]
        NewsDetail["/news/[id] (news/[id].astro)<br/>Directus記事の動的詳細ページ"]
        EqNotice["/earthquake-notice<br/>令和8年熊本地震 対応・緊急募集（/kumamotoumakamon から遷移）"]
    end

    subgraph External["外部システム・API"]
        DirectusCMS["Directus CMS<br/>(directus.jyrac.stki.org / nsf_news)"]
        GAS["Google Apps Script + スプレッドシート<br/>(PUBLIC_GAS_API_URL)"]
        Behold["Behold Instagram Widget"]
        FormsDiscord["Discord / Google Forms / cluster メタバース"]
    end

    Layout --> CorePages & SubPages
    LangSW & I18n --> Layout
    DirectusCMS -->|SSR リアルタイム取得| DirectusLib --> Home & NewsDetail
    EmaPage --> EmaComp <-->|GET 一覧 / POST 投稿・いいね| GAS
    Home -->|スクリプト読込| Behold
    Apply & Contact & PJ7 & Fukushima --> FormsDiscord
```

---

## 3. フォルダ・全ファイル構成一覧（未使用ファイル判別付き）

> [!WARNING]
> **最も間違えやすいポイント：`src/components/Header.astro` と `Footer.astro` は現在使われていません！**
> 実際に全ページで表示されているヘッダー（ナビメニュー）とフッターは、**`src/layouts/Layout.astro` の中に直接書かれています**。メニュー項目を変更する際は必ず `Layout.astro` を編集してください。

```text
nsf.stki.org-main/
├── astro.config.mjs              # Astro全体設定（site: https://nsf.stki.org/, SSR serverモード, Tailwind, Cloudflare）
├── wrangler.jsonc                # Cloudflare Workers 設定（Worker名: nsf）
├── tailwind.config.mjs           # Tailwind CSS 設定
├── package.json                  # コマンド定義・依存パッケージ一覧
├── .env                          # 環境変数設定（応援絵馬の PUBLIC_GAS_API_URL 等 ※取扱注意）
├── .github/workflows/deploy.yml  # GitHub Actions ワークフロー（※後述の注意点①を参照）
│
├── public/                       # 【静的ファイル置き場】ルートURL（/〜）でそのまま配信される画像群
│   ├── logo.jpg                  # NSF PROJECTs 公式ロゴ（ヘッダー等で使用）
│   ├── favicon.ico / apple-touch-icon.png # ブラウザタブ用アイコン・スマホホームアイコン
│   ├── NSF_.JPG                  # トップページ等のヒーロー背景写真（街頭募金活動）
│   ├── IMG_1413.jpg              # 公式マスコット「えぬくま」イラスト
│   ├── apply.jpg                 # メンバー募集ページ（/apply）の活動写真
│   ├── bifrost.jpg               # NSF Bifröst ロゴ画像
│   ├── kumamoto_image.jpg        # 令和8年熊本地震 支援活動ポスター画像
│   ├── unnamed.jpg / unnamed (1).jpg # トップページ WHAT WE DO / VISION セクションの活動写真
│   ├── README.md                 # 【削除推奨】旧HTML時代のREADME（公開領域に置かれているため注意）
│   └── p_logo/                   # 各プロジェクトロゴ・代表/幹部メンバー・応援メッセージ寄稿者の顔写真一式
│       ├── hatenaki.png, mamoneru.png, Mamomizu.jpg, umaimon.png, survival.jpg, KumamotoUmakamonPLogo.JPG, sousei.png
│       ├── Takada.jpg, Kitamura.jpg, Yoshida.jpg, Ooki.jpg, Nishiyama.jpg, Iwaki.jpg, Kanda.jpg, Takamori.jpg, Makino.jpg
│       └── sakai.jpg（坂井学氏）, komaba.jpg（馳浩氏）
│
└── src/
    ├── global.css                # Tailwind CSS 読み込み定義（@tailwind base/components/utilities）
    ├── layouts/
    │   └── Layout.astro          # ★全ページ共通レイアウト（本物のヘッダー・ドロップダウンメニュー・フッター・背景装飾）
    ├── lib/
    │   ├── directus.ts           # ★Directus CMS（nsf_news）からの記事一覧・記事詳細取得クライアント
    │   ├── i18n.ts               # 共通・トップ・絵馬用の一部日英翻訳辞書
    │   └── notes.ts              # 【現在未使用】旧仕様のNote RSSサーバーサイド取得モジュール
    ├── components/
    │   ├── LanguageSwitcher.astro # ★ヘッダーの「JP / EN」言語切替ボタン
    │   ├── EmaBoard.astro        # ★応援絵馬掲示板の投稿フォーム・一覧描画・NGワード除外・いいね機能
    │   ├── Header.astro          # 【現在未使用】旧ヘッダーコンポーネント（編集しても画面に反映されません）
    │   ├── Footer.astro          # 【現在未使用】旧フッターコンポーネント（編集しても画面に反映されません）
    │   └── NoteCard.astro        # 【現在未使用】旧Noteカードコンポーネント
    └── pages/                    # 【公開ページ本体】ファイルパスがそのままURLになる
        ├── index.astro           # トップページ（/）
        ├── about.astro           # 団体概要・代表挨拶・幹部メンバー・応援メッセージ・えぬくま（/about）
        ├── apply.astro           # メンバー募集・Discord参加導線（/apply）
        ├── projects.astro        # プロジェクト一覧ページ（/projects）
        ├── hatenaki.astro        # 果てなき復興プロジェクト（/hatenaki）
        ├── fukushima.astro       # FUKUSHIMA 2026｜果てなき復興PJ 福島編（/fukushima）
        ├── mamoneru.astro        # Mamoneruプロジェクト（/mamoneru）
        ├── mamomizu.astro        # Mamomizuプロジェクト（/mamomizu）
        ├── umaimon.astro         # 能登うまいもん再発見プロジェクト（/umaimon）
        ├── survival.astro        # NSFサバイバルアカデミー（/survival）
        ├── bifrost.astro         # NSF Bifröst メタバース企画（/bifrost）
        ├── kumamotoumakamon.astro # 熊本うまかもんプロジェクト（/kumamotoumakamon）
        ├── ema.astro             # 応援絵馬掲示板ページ（/ema）
        ├── materials.astro       # 防災WEBゲーム・教材一覧（/materials）
        ├── materials/
        │   ├── backpack.astro    # ゲーム①：防災リュックパケット（/materials/backpack）
        │   └── 3second-quiz.astro # ゲーム②：地震直後3秒決断ゲーム（/materials/3second-quiz）
        ├── contact.astro         # お問い合わせ窓口一覧（/contact）
        ├── earthquake-notice.astro # 令和8年熊本地震 支援メンバー募集＆声明（/earthquake-notice）
        └── news/
            └── [id].astro        # Directus記事の個別詳細ページ（/news/記事ID）
```

---

## 4. 【逆引き】やりたいこと別・修正ガイド

### ① お知らせ・活動Note・緊急速報バナーを追加・編集したい

**コードの修正は一切不要です。** Directus CMS（`https://directus.jyrac.stki.org`）の **`nsf_news` コレクション** で記事を作成・編集するだけでリアルタイムにサイトへ反映されます。

| Directus のフィールド名 | 設定値・使い方のルール |
| :--- | :--- |
| **`status`** | `published` にするとサイトに公開されます（`draft` / `archived` は一覧・詳細とも非表示）。 |
| **`title`** | 記事タイトル（一覧カードおよび詳細ページ見出しに表示）。 |
| **`category`** | `news`（お知らせ）、`activity`（活動Note）、`event`（イベント）、`press`（リリース）、`recruit`（募集）から選択。<br/>※ `activity` を選ぶとトップページの「活動Note」タブに分類され、それ以外は「お知らせ」タブに分類されます。 |
| **`badge_text`** | （任意）バッジの表示名を自由に上書きしたい場合に入力（未入力時はカテゴリに応じた標準ラベルを表示）。 |
| **`is_urgent`** | **`true`（ON）にすると、トップページ最上部に赤色の「緊急情報 / URGENT」速報バーとして固定表示**されます（通常一覧からは外れます）。平時は `false` にしてください。 |
| **`link`** | ・**Note等の外部サイトへ直接飛ばしたい場合**：`https://note.com/...` などのURLを入力します。<br/>・**サイト内で本文を読ませたい場合**：空欄にします（自動で `/news/記事ID` ページが生成されます）。 |
| **`content`** | `link` を空欄にした場合に `/news/[id]` で表示される本文（HTMLリッチテキスト対応）。 |
| **`published_at`** | 公開日（一覧の並び順 `sort: -published_at` と日付表示に使用されます）。 |

---

### ② 新しいプロジェクトを追加したい（または既存プロジェクトを編集したい）

- **既存プロジェクトの内容（リーダー名・参加人数・活動内容）を直す場合**
  - `src/pages/` 内の該当ファイル（例：`src/pages/umaimon.astro`、`src/pages/mamoneru.astro` 等）の左サイドバー部分（`Project Overview`）と本文を直接書き換えます（日英両方）。
- **新しいプロジェクトを追加する場合（3ステップ）**
  1. **ロゴ画像の配置**: `public/p_logo/` フォルダにロゴ画像（例：`newpj.png`）を入れます。
  2. **個別ページの作成**: 既存のプロジェクトページ（例：`src/pages/umaimon.astro`）をコピーして `src/pages/newpj.astro` を作り、中身を書き換えます。
  3. **一覧ページとヘッダーメニューへの登録（2ファイル）**:
     - `src/pages/projects.astro`（13〜84行目の `PROJECTS` 配列）にカード情報を追加します。
     - `src/layouts/Layout.astro`（21〜31行目の `projectItems` 配列）にメニューリンクを追加します（これでPCドロップダウンとスマホメニューの両方に反映されます）。

---

### ③ 代表・共同代表・幹部メンバー（期替わり時など）を更新したい

すべて **`src/pages/about.astro` 冒頭の配列データ** で一元管理されています。

1. **顔写真の配置**: 新メンバーの顔写真を `public/p_logo/` に配置します（正方形〜縦長推奨。万が一画像パスが間違っていても `onerror` で自動的にグラデーション背景へフォールバックする安全設計になっています）。
2. **代表・共同代表の変更**: `src/pages/about.astro` 13〜42行目の `const leaders = [ ... ]`（役職・氏名・挨拶段落・画像パス）を日英それぞれ書き換えます。
3. **副代表・各統括メンバーの変更**: 同ファイル 45〜109行目の `const executives = [ ... ]` を書き換えます。
   - 顔の位置が切れる場合は `style: "object-cover object-top"` や `"object-cover object-center"` で切り抜き基準位置を微調整できます。

---

### ④ メンバー募集（Discord招待リンク）や各種Googleフォーム・連絡先を変更したい

サイト内の外部リンク・窓口一覧です。変更時は該当ファイルの行番号付近を書き換えてください。

| 窓口・リンクの種類 | ファイル名（行番号目安） | 現在の設定値 |
| :--- | :--- | :--- |
| **メンバー加入 Discord招待URL** | `src/pages/apply.astro`（50行目） | `https://discord.gg/5kQJQ3fDwc` |
| **総合お問い合わせ Googleフォーム** | `src/pages/contact.astro`（96行目） | `https://forms.gle/34JkMTyqU2xskQzW7` |
| **総合お問い合わせ メール / Instagram** | `src/pages/contact.astro`（76行目 / 116行目） | `pr@jyrac.stki.org` / `@2024nsfproject` |
| **果てなき復興PJ 専用フォーム / メール / IG** | `src/pages/hatenaki.astro`（229 / 241 / 247行目） | `https://forms.gle/dBG9sow35PhfiR2aA`<br/>`nsf.pjrecovering0524@gmail.com` / `@nsf_pjrecovering` |
| **FUKUSHIMA 2026 応募フォーム** | `src/pages/fukushima.astro`（138行目・189行目の2箇所） | `https://forms.gle/7ZXhhNroAuR2FKWm8` |
| **NSF Bifröst メタバース入場URL** | `src/pages/bifrost.astro`（178行目） | `https://cluster.mu/w/7ada6fd6-acf7-4bc6-829b-859d612e0314` |
| **トップページ Instagram埋め込み** | `src/pages/index.astro`（421行目） | `<behold-widget feed-id="6GsUr7TV7peuDQ7JbdpG">` |

---

### ⑤ 応援絵馬掲示板（`/ema`）のNGワードや連携先GASを変更したい

- **連携先GAS API（スプレッドシート）の変更**:
  - `.env`（および本番 Cloudflare Workers の環境変数）の `PUBLIC_GAS_API_URL` を新しいGAS Webアプリの `/exec` URLに変更します。
- **不適切ワード（NGワード）・1ページの表示件数・文字数上限の変更**:
  - `src/components/EmaBoard.astro` を編集します。
    - 1ページの表示件数：176行目の `const ITEMS_PER_PAGE = 6;`
    - NGワードリスト：178〜180行目の `const NG_WORDS = [ ... ];`（URL文字列 `http://`, `https://` もスパム防止のためブロック対象に含まれています）
    - 投稿文字数上限：91行目の `maxlength="80"`（および84・393・430行目の `80文字` 表記）

---

### ⑥ 防災WEBゲーム（`/materials/backpack`, `/materials/3second-quiz`）の問題・アイテムを編集したい

- **防災リュックパケット（`src/pages/materials/backpack.astro`）**:
  - 54〜70行目の `const itemsList = [ ... ]` にアイテム（`id`, `name`, `icon`, `weight`, `score`）を追加・変更するだけでゲームに反映されます（マイナス点数のダミーアイテムも設定可能）。
- **3秒決断ゲーム（`src/pages/materials/3second-quiz.astro`）**:
  - 60〜85行目の `const questions = [ ... ]` に問題文と3択（正解の `correct: true`）を追加・編集できます。制限時間（3秒）を変える場合は 90行目の `const TIME_LIMIT = 3000;`（ミリ秒）を変更します。

---

## 5. ローカル環境での起動・環境変数・デプロイ手順

### 1. 環境変数（`.env`）の確認
応援絵馬掲示板（`/ema`）を動作させるには、プロジェクト直下の `.env` ファイル（および本番ホスティング環境の環境変数）に以下が設定されている必要があります。

```env
# 応援絵馬掲示板用 Google Apps Script WebアプリURL
PUBLIC_GAS_API_URL="https://script.google.com/macros/s/**********/exec"

# （任意）DirectusのURLをデフォルト（https://directus.jyrac.stki.org）から変更する場合のみ指定
# DIRECTUS_URL="https://directus.jyrac.stki.org"
```

### 2. ローカル開発コマンド

```bash
# 初回のみ：パッケージのインストール（Node.js v20〜v22以上推奨）
npm install

# 開発サーバーの起動（http://localhost:4321 でリアルタイムプレビュー）
npm run dev
# → 日本語確認: http://localhost:4321/
# → 英語確認  : http://localhost:4321/?lang=en

# 本番用ビルドチェック（dist/_worker.js 等が生成されるか確認）
npm run build

# Cloudflare Workers ローカルエミュレータでの動作確認
npm run preview
```

### 3. 本番環境へのデプロイ
- **Cloudflare Workers デプロイ**:
  - Cloudflare ダッシュボード側で GitHub リポジトリ自動連携（Workers Builds）が設定されている場合は、`main` ブランチへの push で自動デプロイされます。
  - ローカルから手動で Cloudflare Workers（Worker名：`nsf`）へデプロイする場合は、Cloudflare ログイン済みの端末で以下を実行します：
    ```bash
    npm run deploy
    ```

---

## 6. コードを編集するときのルール（デザイン・多言語対応）

1. **多言語対応（`?lang=en`）の書き方と自動リンク引き継ぎ**
   - 各ページでは `currentLang === 'en' ? '英語テキスト' : '日本語テキスト'` で日英を切り替えています。文章を更新する際は日英両方を更新してください。
   - `src/layouts/Layout.astro`（202〜214行目）のスクリプトにより、英語モード（`?lang=en`）閲覧時は `/about` などの通常の内部リンクにも自動で `?lang=en` が付与されます。そのためリンクはシンプルな `href="/about"` 形式で記述して問題ありません。
2. **スマホでの横スクロール防止**
   - 長いURLやメールアドレスを表示するタグには、スマホ画面からはみ出さないよう必ず Tailwind の `break-all` または `break-words` クラスを付与してください。
3. **Meta（Facebook / Instagram）ドメイン認証タグの保護**
   - `src/layouts/Layout.astro` 47行目の `<meta name="facebook-domain-verification" content="1jpz57xvjngqz881rsxz7b2wp34slx" />` は公式SNS認証用のため、削除しないでください。

---

## 7. 【重要】コード解析で判明した現状の注意点・改善ポイント
現在のソースコードを解析した結果、今後の保守・修正時に知っておくべき箇所や軽微な不具合が7点見つかりました。優先度の高い順に記載します。

### ① トップページの「公式Note」「公式Instagram」ボタンのリンク先がトップドメインになっている
- **箇所**: `src/pages/index.astro`
  - 229行目「公式Noteで記事一覧を見る」ボタン → `href="https://note.com"` になっています（正しくは `https://note.com/nsfprojct_2024` 等）。
  - 409行目「公式Instagramを見る」ボタン → `href="https://www.instagram.com/"` になっています（正しくは `https://www.instagram.com/2024nsfproject/` 等）。

### ② `about.astro` 最下部「CONTACT →」ボタンのリンク切れ
- **箇所**: `src/pages/about.astro` 323行目
- **現象**: `<a href="#contact">` となっていますが、ページ内に `id="contact"` が存在しないためクリックしても遷移しません。`href="/contact"` に修正するとお問い合わせページへ正しく遷移します。

### ③ `umaimon.astro`（能登うまいもん再発見PJ）の日英リーダー名の不一致と氏名漢字の表記揺れ
- **箇所1**: `src/pages/umaimon.astro` 79行目にて `{currentLang === 'en' ? 'Kakeru Uehara' : '未定'}` となっており、日本語では「未定」、英語モードでは「Kakeru Uehara」が表示される状態になっています。
- **箇所2**: `src/pages/about.astro`（16行目）では第7期代表が「高田 翔**大**」表記であるのに対し、`src/pages/hatenaki.astro`（75行目）および `src/pages/survival.astro`（81行目）のプロジェクトリーダー欄では「高田 翔**太**」表記になっています。正式な漢字への統一を推奨します。

### ④ GitHub Actions（`.github/workflows/deploy.yml`）と Cloudflare Workers 設定の不一致
- **現状**: コード本体（`astro.config.mjs` の `output: 'server'` + `@astrojs/cloudflare`、および `wrangler.jsonc`）は **Cloudflare Workers SSR用** ですが、`.github/workflows/deploy.yml` は **GitHub Pages（静的ホスティング）へアップロードする旧ワークフロー** のままになっています（GitHub Pages上ではSSRの `_worker.js` は動作しません）。
- **対応案**: 本番（`nsf.stki.org`）が Cloudflare 側の Git 連携で自動デプロイされている場合、不要なエラー通知を防ぐため `.github/workflows/deploy.yml` を無効化するか、`JYRAC-main` と同様に `cloudflare/wrangler-action` を使ったデプロイ設定へ更新することを推奨します。

### ⑤ `public/README.md` の公開領域への混入と `.env` のGit追跡確認
- `public/` 内のファイルはそのままWeb上に公開されるため、`public/README.md`（旧HTMLサイト時代のマニュアル）が `https://nsf.stki.org/README.md` として外部から閲覧可能な状態になっています。不要であれば `public/README.md` の削除を推奨します。
- `.gitignore` に `.env` が含まれていますが、リポジトリ内に `.env` ファイル自体が残っています（すべて `PUBLIC_` 変数のため秘密鍵漏洩ではありませんが、今後シークレットキーを追加する前に `git rm --cached .env` でGit追跡から外しておくと安全です）。

### ⑥ プライバシーポリシー等に残っている旧Gmailアドレス・旧代表名
- `src/pages/contact.astro` 上部カード（76行目）は `pr@jyrac.stki.org` ですが、同ページ下部アコーディオン内の個人情報開示窓口（258〜259行目）および `src/pages/earthquake-notice.astro`（136行目）には旧 `jyrac.pr@gmail.com` が残っています（また `earthquake-notice.astro` 220行目の声明署名は発表当時の第6期代表「髙野 怜生」表記です。当時の記録としての保持であればそのままで問題ありません）。

### ⑧ 一部画像ファイルの軽量化余地
- `public/p_logo/sousei.png`（約1.89MB）、`Kanda.jpg`（約940KB）、`hatenaki.png`（約831KB）、`Takamori.jpg`（約588KB）は、WebP変換や適切な解像度への圧縮を行うことで、モバイル回線でのページ表示速度をさらに高速化できます。
