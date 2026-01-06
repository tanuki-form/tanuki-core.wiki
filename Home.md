# Tanuki

Tanukiは、PHPで構築された柔軟で拡張可能なWebフォームコアライブラリです。
**ヘッドレス**フォームに適用できるよう設計されており、フロントエンドの実装に縛られません。
もちろん従来のサーバサイドレンダリングのメールフォームも開発可能です。

メールフォームだけではなく、あらゆるフォームの基盤フレームワークとして使うことができます。

## 🎯 Tanukiの特徴

- **スキーマベース**
- **ヘッドレス対応**
- **外部依存ゼロ**
- **パイプラインアーキテクチャ**
- **高い拡張性**
- **セキュリティ対応** - CSRF、reCAPTCHA、Turnstile対応

## ❓ FAQ

### データベースは必要ですか？

いいえ。データベース不要で動作します。
ただし、カスタムハンドラーでデータベースに保存する処理を書くことも可能です。

### 既存のプロジェクトに追加できますか？

はい。composerでコアファイルをインストールすれば、既存のプロジェクトやフレームワークに組み込むことができます。

### 商用利用できますか？

はい。商用利用可能です。


## 🚀 クイックスタート

メールフォームのテンプレートを用意しているので、簡単に始めることができます。

[インストールガイド](wiki/インストールガイド)

### 1. ヘッドレスフォーム

フロントエンドは自由に選択・統合できるので、バックエンドの開発にのみ専念できます。
最初期に必要なPHP製テストフォームも用意しています。

```bash
composer create-project tanuki-form/headless-form-skeleton my-form
cd my-form
php -S localhost:8000
```

ブラウザで`http://localhost:8000`を開くと、すぐに動作するテストフォームが表示されます。
JSON APIベースで、バリデーションと送信をそれぞれテストでき、ブラウザで確認・検証することができます。

### 2. シングルフォーム

従来型のサーバーサイドレンダリングのメールフォームです。
一般的な、入力→確認→完了のフローを用意しています。

```bash
composer create-project tanuki-form/single-form-skeleton my-form
cd my-form
php -S localhost:8000
```

## 🏗️ ヘッドレスフォームのアーキテクチャ

```mermaid
graph TB
    subgraph "フロントエンド（任意）"
        A[React / Vue / Vanilla JS]
    end

    subgraph "Tanuki API"
        B[GET /form/index.php?get=csrf-token]
        C[POST /form/index.php action=validate]
        D[POST /form/index.php action=send]
    end

    subgraph "バックエンド処理"
        E[Pre-Handler Pipeline]
        F{Validation}
        G[Post-Handler Pipeline]
    end

    A -->|1. トークン取得| B
    A -->|2. バリデーション| C
    A -->|3. 送信| D

    C --> F
    D --> E
    E --> F
    F -->|成功| G

    style A fill:#e1f5ff
    style F fill:#fff3cd
    style G fill:#e1ffe1
```

### ヘッドレスAPIのフロー

```mermaid
sequenceDiagram
    participant Frontend as フロントエンド
    participant API as Tanuki API
    participant Validator as バリデーター
    participant Handler as ハンドラー

    Frontend->>API: GET ?get=csrf-token
    API-->>Frontend: {"token": "..."}

    Frontend->>API: POST action=validate<br/>(フォームデータ)
    API->>Validator: validate()
    alt バリデーション成功
        Validator-->>API: OK
        API-->>Frontend: {"success": true}
    else バリデーション失敗
        Validator-->>API: エラー
        API-->>Frontend: {"success": false,<br/>"validationErrors": {...}}
    end

    Frontend->>API: POST action=send<br/>(フォームデータ + CSRF)
    API->>Handler: Pre-Handler (CSRF検証)
    Handler->>Validator: validate()
    Validator->>Handler: Post-Handler (メール送信等)
    Handler-->>API: 結果
    API-->>Frontend: {"success": true/false}
```


## 📄 ライセンス

MIT License
