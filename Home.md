Welcome to the LockText wiki!

# Wikiについて

Issue前の所感や目標などを記録します。
手探りなので運用は随時見直します。

## 現状所感(Issue候補)

* UIのJSフレームワーク化
  * Nuxt+TypeScript+Pug ベース
* 暗号化ファイルがlocktext.json固定
  * 日付＋ランダム（キー）ベースのファイル名で出力
* 暗号化データが何の暗号化かデータかわかりづらい
  * フォーマットの拡張(v1.1)
    * header.title: stirng -> タイトル
    * header.description: string -> 説明
    * header.tags: string[] -> タグ（長期目標用）
    * header.passwordHint: string -> パスワードヒント
  * フォーマットの拡張(v1.2)
    * ファイル暗号化の対応
      * header.type -> text or file
      * header.file -> ファイル暗号化の対応
        * header.file.name -> オリジナルファイル名
        * header.file.size -> ファイルサイズ
        * header.file.hash -> MD5
      * 複数ファイルの暗号化

* 複合枠にファイルを突っ込んだら情報を見られるようにする

## 長期目標

複雑になるので別プロジェクト化

* アプリ化(?)
  * オンラインストレージからインデックスを作成
    * リスト化
    * フィルタ絞り込み（Title,Description,Tags)
* キーチェーンの実装で複合処理を楽にする
