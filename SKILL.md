---
name: hackjpn
description: >
  Webサイトのセキュリティ診断 → 課題発見 → 提案書スライド自動生成 → 営業メッセージ作成。
  クライアントのWebサイトURLを受け取り、外部から確認可能なセキュリティリスクを網羅的に診断し、
  hackjpnブランドの提案スライドと営業メッセージまで一気通貫で生成する。
  「/hackjpn」「セキュリティ診断」「サイト診断」「脆弱性チェック」で起動。
---

# hackjpn セキュリティ診断 → 提案 オールインワンスキル

## ⚠️ 利用上の注意（必読）

**本スキルの実行後は、必ず戸村（tomura@hackjpn.com）まで結果をご連絡ください。**

クライアントにセキュリティの知識がないまま、診断レポートや提案スライドをそのまま渡すことは避けてください。
技術用語の正しい解釈・リスクの温度感・優先度の判断には、セキュリティ知識を持つ担当者のレビューが必須です。
無確認でクライアントへ送付すると、過剰な不安を煽る／逆に重要リスクを軽視させる、といった誤解を招く恐れがあります。

**フロー:**
1. 本スキルで診断 → レポート・スライド・営業メッセージを生成
2. **戸村に結果を共有 → 内容レビューを受ける**
3. レビュー後、クライアントへ送付・提案

## 概要

クライアントのWebサイトURLを1つ受け取るだけで、以下を全自動で実行する:

1. **セキュリティ診断** — 外部から確認可能な脆弱性を網羅チェック
2. **認証後診断（オプション）** — ログイン情報提供時、認証後の全ページ・APIを探索
3. **診断レポート** — Markdown形式の詳細レポートを生成（重大度分類付き）
4. **提案スライド** — `/slide` スキルを使ってhackjpnブランドのReveal.js提案書を生成・デプロイ
5. **営業メッセージ** — `/msg` スキルを使ってクライアントに送れるコピペ用メッセージを生成

## 実行モード

### モード1: 外部診断のみ（デフォルト）
```
/hackjpn https://www.example.co.jp/
```
ログイン不要。外部から確認可能な範囲で診断。

### モード2: 認証後診断（ログイン情報あり）
```
/hackjpn https://www.example.co.jp/
ID: user@example.com
PASS: password123
```
ログインして認証後のページ・APIも全探索。IDOR・認可チェックも実施。

### モード3: 既存クライアント（メモリ参照）
```
/hackjpn https://www.example.co.jp/
```
メモリにログイン情報がある場合は自動参照して認証後診断も実施。

---

## ワークフロー

### Step 1: 情報収集（並列実行）

以下を**すべて並列**で実行:

```
1. WebFetch でトップページのHTML全体を取得（技術情報・リンク・JS・メタ情報抽出）
2. curl -sI でHTTPレスポンスヘッダー取得（トップページ）
3. curl -sI でログインページのHTTPレスポンスヘッダー取得
4. robots.txt 取得
5. sitemap.xml 取得
6. openssl で SSL/TLS 証明書情報取得
7. openssl で TLS プロトコルバージョン確認
8. HTTP（非SSL）→ HTTPS リダイレクト確認
```

### Step 2: フレームワーク・技術スタック検出

HTMLソース・レスポンスヘッダーから以下を自動検出:

| 検出対象 | 検出方法 |
|---|---|
| **Laravel** | XSRF-TOKEN Cookie、`_token` hiddenフィールド、セッションCookie名 |
| **WordPress** | `/wp-json/`, generator タグ, `/feed/`, `readme.html` |
| **Django** | `csrfmiddlewaretoken`, `csrftoken` Cookie |
| **Rails** | `X-Request-Id`, `_rails_session` Cookie |
| **Next.js** | `__NEXT_DATA__`, `/_next/` パス |
| **PHP** | `X-Powered-By: PHP/x.x.x` ヘッダー |
| **Apache** | `Server: Apache/x.x.x` ヘッダー |
| **nginx** | `Server: nginx/x.x.x` ヘッダー |
| **AWS** | ALBヘッダー、S3 URL、CloudFront |
| **管理テンプレート** | AdminLTE、Bootstrap Admin等のCSS/JS |
| **トラッキング** | GTM ID、Meta Pixel ID、Google Ads ID |

**EOL（サポート終了）判定**: 検出されたソフトウェアのバージョンがEOLかどうかを判定。EOLの場合は**致命的**として報告。

主要EOL日付:
- PHP 7.4: 2022年11月28日
- PHP 8.0: 2023年11月26日
- PHP 8.1: 2025年12月31日
- Apache 2.4.6: CentOS 7と共に2024年6月30日EOL
- WordPress: メジャーバージョンごとに確認

### Step 3: セキュリティ診断（並列実行）

#### 3-1. SSL/TLS チェック
```bash
# 証明書情報
echo | openssl s_client -connect {domain}:443 -servername {domain} 2>/dev/null | openssl x509 -noout -dates -subject -issuer

# TLSバージョン・暗号スイート
echo | openssl s_client -connect {domain}:443 -servername {domain} 2>&1 | grep -E "Protocol|Cipher|TLS"
```

#### 3-2. セキュリティヘッダーチェック（6項目 + 追加）
以下のヘッダーの有無を確認:
- `Strict-Transport-Security (HSTS)` — HTTPS強制
- `Content-Security-Policy (CSP)` — XSS防止
- `X-Content-Type-Options` — MIMEスニッフィング防止
- `X-Frame-Options` — クリックジャッキング防止
- `Referrer-Policy` — リファラー情報漏洩防止
- `Permissions-Policy` — ブラウザ機能制限

追加チェック:
- `X-Powered-By` — **存在すべきでない**（技術情報漏洩）
- `Server` — バージョン情報の詳細度を評価
- `X-XSS-Protection` — レガシーだが存在確認

#### 3-3. Cookie セキュリティ（詳細分析）
```
各Cookieに対して以下を確認:
- HttpOnly フラグ — セッションCookieに必須
- Secure フラグ — HTTPS専用通信の保証
- SameSite 属性 — CSRF防止（Lax or Strict）
- Domain スコープ — 過度に広範でないか
- Max-Age/Expires — セッション有効期限の適切性
- Cookie名からフレームワーク推定
```

#### 3-4. CMS 検出・バージョンチェック
- WordPress: `/wp-json/`, generator タグ, `/feed/`, `readme.html`
- その他CMS: ソースコードのパターンマッチング

#### 3-5. WordPress 固有チェック（WPの場合）
```
- REST API ユーザー列挙: /wp-json/wp/v2/users
- Author enumeration: /?author=1,2,3,4,5
- XML-RPC: /xmlrpc.php（メソッド列挙）
- ログインページ: /wp-login.php（アクセス可否、レート制限）
- 管理画面: /wp-admin/
- readme.html, license.txt
- wp-cron.php
- debug.log
- uploads ディレクトリリスティング
- プラグイン検出（ソースコードから抽出）
```

#### 3-6. 機密ファイル・パス漏洩チェック（並列で全チェック）
```bash
# 各パスに対して HTTP ステータスコードを取得
for path in \
  ".env" ".git/config" ".git/HEAD" \
  "wp-config.php.bak" "config.php.bak" \
  "storage/" "vendor/" \
  "admin" "phpmyadmin" "adminer" \
  "telescope" "horizon" "nova" \
  "debug" "server-status" "server-info" \
  ".well-known/security.txt" \
  "api" "graphql" \
  "backup.sql" "dump.sql" "database.sql"; do
  curl -s -o /dev/null -w "%{http_code}" "https://{domain}/${path}"
done
```

#### 3-7. リダイレクトチェック
```
- HTTP → HTTPS リダイレクト（ALB or Webサーバーレベル）
- non-www → www（または逆）リダイレクト
- 内部リダイレクトがHTTPにフォールバックしないか確認
```

#### 3-8. CORS 設定チェック
```bash
curl -sI -H "Origin: https://evil.example.com" https://{domain}/ | grep -iE 'access-control|origin|cors'
```

#### 3-9. Subresource Integrity (SRI) チェック
```bash
# 外部スクリプトに integrity 属性があるか確認
curl -s https://{domain}/ | grep -c 'integrity='
```

### Step 4: 認証後診断（ログイン情報がある場合のみ）

#### 4-1. ログイン
```bash
# CSRFトークン取得
curl -s -c /tmp/{domain}_cookies.txt https://{domain}/auth/login | grep '_token'

# ログイン実行
curl -s -b /tmp/{domain}_cookies.txt -c /tmp/{domain}_cookies.txt \
  -X POST https://{domain}/auth/login \
  -d "_token={token}&email={email}&password={password}" \
  -D /tmp/{domain}_login_headers.txt \
  -w "%{http_code} %{redirect_url}"
```

#### 4-2. 認証後ページの全探索
ログイン後のトップページから:
1. **全内部リンクを抽出**（href属性）
2. **全AJAXエンドポイントを抽出**（$.ajax, fetch, XMLHttpRequest のURL）
3. **全フォームアクションを抽出**（form action属性）
4. **外部リソースURLを抽出**（S3, CDN等のURL）

各ページを並列で取得し、さらにサブリンク・サブAPIを再帰的に発見。

#### 4-3. IDOR（安全でない直接オブジェクト参照）テスト
```
検出パターン:
1. URLに連番ID → /item/detail/1, /item/detail/2 ...
2. クエリパラメータにID → ?company_cd=12345, ?user_id=1
3. APIリクエストボディにID → {"destination_no": 1}

テスト方法:
- 自分のIDでのレスポンスと、別のIDでのレスポンスを比較
- 200が返る場合: レスポンスボディの内容が異なるか確認
- 他ユーザーのデータが見えたら IDOR 脆弱性として報告
```

#### 4-4. API 情報漏洩チェック
```
APIレスポンスに以下が含まれていないか確認:
- 内部スタッフのメールアドレス（created_user_id等）
- DB内部カラム名（updated_cnt, deleted_at等）
- タイムスタンプ（created_at, updated_at）
- 内部ID（社員番号、内部管理番号）
- スタックトレース、デバッグ情報
```

#### 4-5. ブルートフォース耐性テスト
```bash
# 10回連続で不正パスワードでログイン試行
for i in $(seq 1 10); do
  # 毎回新しいセッションとCSRFトークンを取得
  RESP=$(curl -s -c /tmp/bf${i}.txt https://{domain}/auth/login)
  TOKEN=$(echo "$RESP" | grep '_token' | head -1 | sed 's/.*value="//' | sed 's/".*//')
  CODE=$(curl -s -b /tmp/bf${i}.txt -c /tmp/bf${i}.txt \
    -X POST https://{domain}/auth/login \
    -d "_token=${TOKEN}&email={email}&password=wrongpass${i}" \
    -o /dev/null -w "%{http_code}")
  echo "Attempt ${i}: HTTP ${CODE}"
done

# 判定:
# - 全て同じステータス → レート制限なし（脆弱）
# - 429が返る → レート制限あり（良好）
# - ロックアウトメッセージ → アカウントロックあり（良好）
```

#### 4-6. 入力バリデーション・インジェクションテスト
```bash
# XSS反射テスト（URLパラメータ）
curl -s "https://{domain}/path?param=%3Cscript%3Ealert(1)%3C/script%3E" | grep '<script>alert(1)</script>'

# SQLインジェクション探索（シングルクォート）
curl -s "https://{domain}/path?id=1'" | grep -iE 'sql|syntax|query|mysql|error|exception'

# オープンリダイレクトテスト
curl -sI "https://{domain}/auth/login?redirect=https://evil.com" | grep -i location
```

#### 4-7. クラウドストレージセキュリティ
```bash
# S3バケットの公開設定チェック
curl -sI "https://{bucket}.s3.amazonaws.com/" | head -5  # ルートリスティング
curl -sI "https://{bucket}.s3.amazonaws.com/{known_path}" | head -5  # 個別ファイルアクセス

# 画像URLパターンの予測可能性を分析
# /images/{auction_id}/{item_id}/{item_id}_{n}.jpg → 列挙可能

# GCS / Azure Blob Storage も同様にチェック
```

#### 4-8. エラーハンドリング分析
```
- 404ページ: スタックトレースやフレームワーク情報の漏洩
- 500ページ: デバッグ情報の漏洩
- 不正パラメータ: SQLエラーメッセージの漏洩
- ログイン失敗: 適切なHTTPステータスコード（302 or 422）が返るか（500は不適切）
```

#### 4-9. パスワードポリシー分析
```
- 最小長: 8文字以上か
- 最大長: 制限が不適切でないか（16文字以下は弱い。64文字以上を推奨）
- 複雑性要件: 英数字記号の要求
- パスワード変更: 旧パスワードの検証があるか
- パスワードリセット: CAPTCHA・レート制限の有無
```

#### 4-10. セッション管理
```
- ログアウト後のセッション無効化
- セッションタイムアウトの設定
- 同時ログインの制限
```

### Step 5: スコアリング

以下の基準で100点満点のスコアを算出し、A〜Fのグレードを付与:

| カテゴリ | 配点 | チェック内容 |
|---|---|---|
| インフラ・プラットフォーム | 20点 | OS/Webサーバー/言語のEOL状態、バージョン公開 |
| 認証・セッション管理 | 20点 | ブルートフォース対策、ロックアウト、Cookie属性 |
| アクセス制御 | 15点 | IDOR、認可チェック、権限分離 |
| 入力バリデーション | 15点 | XSS、SQLi、オープンリダイレクト |
| HTTPセキュリティ設定 | 15点 | 6種類のヘッダー + サーバー情報非公開 |
| データ保護 | 15点 | API情報漏洩、S3公開設定、機密ファイル保護 |

| スコア | グレード |
|---|---|
| 90-100 | A（優秀） |
| 75-89 | B（良好） |
| 60-74 | C（要改善） |
| 40-59 | D（危険） |
| 0-39 | F（緊急対応必要） |

### Step 6: レポート生成

診断結果をMarkdownファイルとして保存:
- 保存先: `/Users/hikarutomura/Desktop/cyber/{domain}_security_report_{YYYYMMDD}.md`

#### レポート構成

```markdown
# {サイト名} セキュリティ診断レポート

**対象サイト**: URL
**運営会社**: 会社名
**診断実施日**: YYYY年MM月DD日
**診断者**: hackjpn株式会社

---

## エグゼクティブサマリー
致命的 X件、高 X件、中 X件、低 X件、情報 X件の計N件検出。

## 総合リスクスコア: XX / 100（グレード）
カテゴリ別スコア表

---

## 検出された脆弱性一覧

### 致命的（Critical）
各脆弱性:
- 重大度
- 検出箇所（URL / ヘッダー / APIエンドポイント）
- 詳細（技術的な説明）
- 実際のレスポンス/証跡
- リスク（攻撃シナリオ）
- 対策（具体的なコード/設定例）

### 高（High）
### 中（Medium）
### 低（Low）
### 情報（Informational）

---

## 検出されなかった脆弱性（良好な点）
チェック項目と結果の表

---

## 推奨対応優先度
### 即時対応（1週間以内）
### 短期対応（1ヶ月以内）
### 中期対応（3ヶ月以内）

---

## 免責事項
```

### Step 7: 提案スライド生成

`/slide` スキルを呼び出して、以下の構成でスライドを生成:

#### スライドの読者 = 非エンジニアの経営者・役員

提案先の意思決定者はエンジニアではない。すべてのスライドは以下のルールに従う:

##### 表現ルール
1. **技術用語には必ず「何が起きるか」を併記する**。技術名だけ書いて終わりにしない。
   - NG: 「X-Frame-Options が未設定」
   - OK: 「画面の乗っ取り防止（X-Frame-Options）が未設定」
   - OK: テーブルのヘッダーを「防御機構」「状態」「未設定時に何が起きるか」にする
2. **各脆弱性スライドに `analogy-box`（備考ボックス）を1つ付ける**。ラベルは「💡 備考」。
   - ビジネスや日常の状況に置き換えて、リスクの大きさを伝える
   - **幼稚・子供向けの言い回しは禁止**。経営者が読んで違和感のない表現にする
   - 具体的な事実やロジックで伝える。ふわっとした比喩より「〜と同じ法的構造」「〜と同等の状態」のほうが刺さる
   - 例: 「メーカーがリコール対応を終了した車で営業運転しているのと同じ構造です。事故時の責任は全て運行管理者に帰属します。」
   - 例: 「受付カウンターに社員名簿と内線番号が置かれている状態です。」
3. **「たとえるなら」は使わない**。「💡 備考」とする。
4. **見積り・金額スライドは入れない**（説明会で口頭提示する方が交渉力が高い）
5. **最終スライドのCTAは「まずは1時間、お話しさせてください」**にする。金額ではなく対話をゴールにする。

##### 正円スコアリングの必須CSS
スコア表示の円は**必ず正円**にする。楕円形は禁止:
```css
.score-ring {
  width: 170px;
  height: 170px;
  min-width: 170px;
  min-height: 170px;
  border-radius: 50%;
  border: 12px solid var(--danger);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  margin: 0 auto 14px;
  aspect-ratio: 1 / 1;
  box-sizing: border-box;
}
```

##### 備考ボックスの必須CSS
```css
/* darkスライド用 */
.analogy-box {
  background: rgba(255,255,255,0.04);
  border: 1px solid rgba(255,255,255,0.1);
  border-radius: 8px;
  padding: 18px 24px;
  max-width: 720px;
  margin: 14px auto;
  text-align: left;
}
/* 白/softスライド用 */
.analogy-box-light {
  background: var(--gray-50);
  border: 1px solid var(--gray-200);
  border-radius: 8px;
  padding: 18px 24px;
  max-width: 720px;
  margin: 14px auto;
  text-align: left;
}
```

#### 必須スライド構成（10〜14枚）

1. **タイトル** (dark accent-bar-top) — hackjpnロゴ + 「セキュリティ診断レポート」+ クライアント名 + 日付 + Confidential
2. **エグゼクティブサマリー** (white) — score-ring（正円）+ 重大度別件数（grid-5のcard-brand）+ 備考ボックスで意味を補足
3. **扱うデータの重さ** (dark) — サイトが預かっている機密データを列挙（銀行口座・身分証等）+ 備考で「これが保護不十分な状態」
4. **致命的な脆弱性①** (soft) — EOLソフトウェア等。VS比較レイアウト（現状 → あるべき姿）+ 備考
5. **致命的な脆弱性②** (dark) — API情報漏洩等。実際のレスポンスをcode-blockで表示 + 「これで何ができてしまうか」を併記 + 備考
6. **高リスク脆弱性** (soft) — テーブル。列名は技術名でなく「防御機構」「状態」「ないとどうなる？」+ 備考
7. **上場企業/法的リスク** (dark) — 該当する場合のみ。grid-2のcard-brand + 備考で「重過失」認定ロジックを説明
8. **最悪のシナリオ** (white) — chain-flowで連鎖を視覚化 + 類似事例（実際に起きた漏洩事故）を備考に
9. **良好な点** (dark) — grid-2 + lst-yesで正常項目。「建て直しではなく補強で済む」
10. **推奨対応ロードマップ** (white) — step-rowで即時/短期/中期/定期。各ステップに「→ これで何割のリスクが消える」を添える
11. **なぜhackjpnか** (dark) — grid-3のcard-brandで3つの強み。非エンジニアに刺さる表現（「発見して終わりではない」「経営目線で対話できる」「その日から動ける」）
12. **CTA** (dark accent-bar-top) — 「まずは1時間、お話しさせてください」+ step-row（説明→相談→即日対応）+ 連絡先

#### スライドの色・ラベル使い分け
- `label-tag danger`（赤）: Critical脆弱性スライド
- `label-tag coral`: High Risk、Compliance Risk、Data at Risk
- `label-tag yellow`: Roadmap（darkスライド上）
- `label-tag green`: Positive Findings
- `label-tag blue`: Why hackjpn
- `badge-danger`: 「未設定」「EOL」「なし」等の警告ラベル
- `c-coral` / `c-danger`: 危険な数値・テキスト
- `c-green`: 良好な項目

#### 見積り基準

##### 企業タイプ別

| タイプ | 初回診断 | 改修支援 | 定期契約（年間） |
|---|---|---|---|
| **上場企業** | ¥1,500,000〜2,000,000 | ¥2,000,000〜4,000,000 | ¥3,000,000〜5,000,000 |
| **中堅企業** | ¥800,000〜1,500,000 | ¥1,000,000〜2,000,000 | ¥1,500,000〜3,000,000 |
| **中小企業** | ¥300,000〜800,000 | ¥500,000〜1,000,000 | ¥500,000〜1,000,000 |
| **スタートアップ** | ¥150,000〜300,000 | ¥200,000〜500,000 | ¥300,000〜600,000 |

##### サイト種別加算

| サイト種別 | 加算理由 | 加算率 |
|---|---|---|
| ECサイト・決済あり | PCI DSS関連 | +30% |
| 金融・保険 | 金融庁ガイドライン | +50% |
| 医療・ヘルスケア | 要配慮個人情報 | +30% |
| 会員制サービス（認証後ページあり） | 認証後診断コスト | +20% |
| BtoBプラットフォーム | 企業間取引データ | +20% |

##### 個別項目

| 項目 | 価格帯 |
|---|---|
| セキュリティ診断レポート | ¥150,000〜2,000,000 |
| PHP/Apache/nginx アップグレード支援 | ¥1,000,000〜2,000,000 |
| セキュリティヘッダー + Cookie改修 | ¥500,000〜800,000 |
| API情報漏洩の改修 | ¥300,000〜500,000 |
| IDOR/認可の改修 | ¥500,000〜1,000,000 |
| S3/クラウドストレージのアクセス制御改修 | ¥300,000〜500,000 |
| ブルートフォース対策（ロックアウト+CAPTCHA） | ¥200,000〜400,000 |
| 改修後の再診断 | ¥500,000〜800,000 |
| WPメジャーバージョンアップグレード | ¥800,000〜1,200,000 |
| WPセキュリティ設定のみ | ¥150,000〜300,000 |

### Step 8: 営業メッセージ生成

`/msg` スキルの形式で、以下を含むコピペ用メッセージを生成:

- 診断した経緯（自然な導入）
- 危機感の伝え方（技術用語は使わない、経営リスクとして伝える）
- 上場企業の場合: 法的リスクへの言及（個人情報保護法、J-SOX）
- 具体的な発見事項（1〜2個、インパクトの大きいもの）
- スライドURL
- 次のアクション（説明会の提案、1時間程度）

---

## 診断後のクリーンアップ

```bash
# 一時Cookieファイルの削除
rm -f /tmp/{domain}_cookies.txt /tmp/bf*.txt /tmp/{domain}_*.txt /tmp/{domain}_*.html
```

## 上場企業判定

以下の手がかりから上場企業かどうかを推定（ユーザーからの情報も参照）:
- IR情報ページの存在（`/ir/`, `/investor/`）
- 株主総会関連ページ
- 適時開示情報
- 証券コードの記載
- ユーザーからの情報（「上場企業」「東証」等のキーワード）

上場企業と判定された場合:
1. レポートに**法的リスクセクション**を追加
2. スライドに**コンプライアンスリスク**スライドを追加
3. 見積もりを**上場企業基準**に調整
4. 最悪のシナリオに**株価暴落 → 株主代表訴訟**を含める

### 上場企業向け法的リスク項目

| 法令・規制 | リスク内容 |
|---|---|
| 改正個人情報保護法（2022年施行） | 漏洩時は個人情報保護委員会への報告義務。最大1億円の罰金 |
| J-SOX（内部統制報告制度） | EOLソフトウェアの使用はIT統制の重大な欠陥 |
| 東証 適時開示義務 | 漏洩事故発生時はIR開示が必要。株価に直接影響 |
| 株主代表訴訟 | 既知の脆弱性放置は善管注意義務違反。「重過失」認定リスク |

---

## 補足ルール

- 認証後診断でも**破壊的な操作は行わない**（削除API等はステータスコードのみ確認）
- 診断は外部から確認できる範囲に限定（ポートスキャン等の侵入テストは行わない）
- ブルートフォーステストは**テスト用の間違ったパスワード**のみ使用（正規パスワードは最初のログインのみ）
- クライアント名が不明な場合はサイトから自動取得（title, OGP, 利用規約等）
- 送信先（Facebook, メール, チャット等）が指定されている場合はトーンを調整
- セキュリティ上の問題が少ない場合は、パフォーマンス改善やSEO改善の提案に切り替える
- **一時ファイルは診断完了後に必ず削除**する

---

## nginx セキュリティ設定テンプレート

WordPress サイトの場合、以下のnginx設定コードも生成する:

### 必須項目
- セキュリティヘッダー6種（HSTS, CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy）
- XML-RPC 無効化
- REST API ユーザーエンドポイント制限
- WordPress情報ファイルのアクセスブロック（readme.html, license.txt）
- wp-login.php レート制限
- wp-cron.php 外部アクセスブロック
- 機密ファイル保護（wp-config.php, .env, .git）
- uploads内PHP実行制限
- server_tokens off

### WP PHP セキュリティコード
functions.php または mu-plugins に追加するコード:
- REST API ユーザーエンドポイント無効化（未ログイン時）
- WPバージョン情報非表示（generator, ver パラメータ）
- Author アーカイブリダイレクト
- XML-RPC 無効化（PHP側二重ブロック）
- ログインエラーメッセージ曖昧化
- wp-json リンクヘッダー非表示
- WLW/EditURI リンク削除

---

## Laravel / カスタムアプリ向け改修テンプレート

Laravel等のカスタムアプリの場合、以下の改修コード例も生成する:

### Apache .htaccess / httpd.conf
```apache
ServerTokens Prod
ServerSignature Off

Header always set X-Frame-Options "DENY"
Header always set X-Content-Type-Options "nosniff"
Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
Header always set Referrer-Policy "strict-origin-when-cross-origin"
Header always set Permissions-Policy "camera=(), microphone=(), geolocation=()"
Header always unset X-Powered-By
```

### Laravel Cookie 設定 (config/session.php)
```php
'secure' => true,
'same_site' => 'lax',
'http_only' => true,
```

### API レスポンス整形（DTOパターン）
```
- 内部管理フィールド（created_user_id, updated_cnt等）を除外
- 必要なフィールドのみ返すResourceクラスの使用
```

### ブルートフォース対策（Laravel ThrottleRequests）
```php
Route::post('/login', [LoginController::class, 'login'])
    ->middleware('throttle:5,1');  // 1分間に5回まで
```

---

## 出力ファイル

| ファイル | 保存先 |
|---|---|
| 診断レポート | `/Users/hikarutomura/Desktop/cyber/{domain}_security_report_{YYYYMMDD}.md` |
| 提案書（Markdown） | `/Users/hikarutomura/Desktop/cyber/{domain}_security_proposal.md` |
| nginx設定 | `/Users/hikarutomura/Desktop/cyber/{domain}_nginx_security.conf` |
| WPセキュリティPHP | `/Users/hikarutomura/Desktop/cyber/{domain}_wp_security.php` |
| Laravel改修例 | `/Users/hikarutomura/Desktop/cyber/{domain}_laravel_security.md` |
| スライドHTML | `/tmp/slide-{name}/index.html`（Vercelデプロイ） |
