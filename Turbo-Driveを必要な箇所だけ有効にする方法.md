# Turbo Driveを必要な箇所だけ有効にする方法

## 目的

既存画面のリンクやフォームを一度にTurbo Driveへ切り替えず、対応が完了した機能から段階的にTurboを有効化する。

bootcampには`DOMContentLoaded`を前提としたJavaScriptや、ページをフルリロードすることを前提とした処理が残っている。Turbo Driveをサイト全体で一括して有効にすると、次のような不具合が起こる可能性がある。

- 画面遷移後にJavaScriptが初期化されない
- イベントリスナーが重複して登録される
- ブラウザバック時に古い表示や状態が復元される
- 外部JavaScript、ファイルアップロード、モーダルなどが正しく動作しない
- Rails UJSとTurboが同じリンクやフォームを処理する

そこで、移行期間中はTurbo Driveをデフォルトで無効にし、対応済みのリンクやフォームだけを`data-turbo="true"`で有効にする。

## 基本方針

1. `@hotwired/turbo-rails`を読み込む
2. `Turbo.session.drive = false`でTurbo Driveをデフォルト無効にする
3. 対応とテストが完了した機能だけ`data-turbo="true"`で有効にする
4. 対応範囲を機能単位で少しずつ広げる
5. 主要機能の移行完了後に、サイト全体をデフォルト有効にするか改めて判断する

この設定で無効になるのは、Turbo Driveによる通常のリンク遷移とフォーム送信の自動処理である。Turbo自体は読み込まれるため、明示的に有効化したTurbo Drive、Turbo Frames、Turbo Streamsを段階的に利用できる。

## Turboを読み込み、Turbo Driveをデフォルト無効にする

`config/importmap.rb`で`@hotwired/turbo-rails`をpinする。

```ruby
pin "@hotwired/turbo-rails", to: "turbo.min.js", preload: true
```

`app/javascript/importmap_application.js`でTurboを読み込み、直後にTurbo Driveを無効にする。

```javascript
import { Turbo } from '@hotwired/turbo-rails'

Turbo.session.drive = false
```

`Turbo.session.drive = false`は、Turboのimportより後、画面操作が始まる前に一度だけ実行する。

この状態では、既存のリンクやフォームはブラウザによる通常の画面遷移・送信を続ける。そのため、Turboを読み込んだだけでサイト全体の挙動がPJAXのような遷移に変わることはない。

## リンク単位で有効にする

対応済みのリンクに`data-turbo="true"`を付ける。

```slim
= link_to '次へ', next_path, data: { turbo: true }
```

生成されるHTMLは次のようになる。

```html
<a href="/next" data-turbo="true">次へ</a>
```

このリンクから始まる遷移だけをTurbo Driveが処理する。

遷移先のページでもTurbo Driveを継続して利用したい場合は、そのページ内で対象となるリンクにも`data-turbo="true"`を付ける。ある入口のリンクを有効にしただけで、遷移先のすべてのリンクが自動的に有効になるわけではない。

## フォーム単位で有効にする

対応済みのフォームに`data-turbo="true"`を付ける。

```slim
= form_with model: @user, data: { turbo: true } do |f|
  = f.text_field :name
  = f.submit
```

フォームを有効にするときは、成功時だけでなく、バリデーションエラー時のレスポンスも確認する。

- 成功時は原則としてリダイレクトを返す
- バリデーションエラーは適切なステータスでフォームを再描画する
- 二重送信防止が機能する
- エラーメッセージと入力値が保持される

## 機能単位で有効にする

同じ機能内の複数のリンクやフォームをまとめて有効にしたい場合は、共通の祖先要素に`data-turbo="true"`を付けられる。

```slim
.practice-quiz data-turbo="true"
  = link_to '問題を解く', practice_quiz_path(@practice_quiz)

  = form_with model: @answer do |f|
    = f.text_area :description
    = f.submit '回答する'
```

`data-turbo`は子孫のリンクとフォームに継承される。ただし、範囲が広すぎる要素には付けない。ページ全体や共通レイアウトに付けると、その範囲にある未対応のリンクやフォームまで有効になる。

最初は、対象機能のコンポーネントやフォームを囲む最小の要素に付ける。

## 一部だけ通常動作へ戻す

`data-turbo="true"`で囲んだ範囲に、まだTurboへ移行できないリンクやフォームがある場合は、その要素または祖先に`data-turbo="false"`を付ける。

```slim
.practice-quiz data-turbo="true"
  = link_to '問題を解く', practice_quiz_path(@practice_quiz)
  = link_to 'ファイルをダウンロード',
            download_path,
            data: { turbo: false }
```

ただし、移行期間中の基本形は「全体をOFFにして必要な箇所だけON」である。`data-turbo="false"`を多数追加して、未対応箇所を除外する運用にはしない。

## Turbo Frameを局所的に使う

ページ全体の遷移をTurbo Driveへ移行する前に、編集フォームや一覧の一部分をTurbo Frameへ移行できる。

```slim
= turbo_frame_tag dom_id(@practice_quiz) do
  = render @practice_quiz
  = link_to '編集',
            edit_practice_quiz_path(@practice_quiz),
            data: { turbo: true }
```

遷移先にも同じIDのTurbo Frameを用意する。

```slim
= turbo_frame_tag dom_id(@practice_quiz) do
  = render 'form', practice_quiz: @practice_quiz
```

リンクまたはフォームを`data-turbo="true"`で明示的に有効化し、要求元と遷移先のフレームIDを一致させる。対象フレームの外側は置き換わらないため、一機能ずつ移行しやすい。

## Turbo Streamsを使う場合

Turbo Streamsを使うフォームやリンクにも、Turboが送信を処理できるよう`data-turbo="true"`を付ける。

コントローラーでは、通常のHTMLレスポンスも残しておく。これにより、Turboを利用しない経路やJavaScriptが動作しない場合にも既存の操作を維持できる。

```ruby
respond_to do |format|
  format.turbo_stream
  format.html { redirect_to destination_path }
end
```

段階移行中は、Turbo Streamだけを前提とする実装にせず、通常のHTMLリクエストでの動作も確認する。

## Rails UJSと併用するときの注意

移行期間中は`@rails/ujs`とTurboが共存する。ひとつの操作を両方に処理させないよう注意する。

- `data-method`、`data-confirm`、`data-remote`を使用している箇所を確認する
- Turboへ移行する操作では、可能なら非GET操作を`button_to`やフォームとして実装する
- Rails UJSの機能をTurboへ置き換える場合は、関連する属性とイベント処理を同じ変更内で整理する
- Rails UJSを削除するまでは、既存機能のために`Rails.start()`を維持する

## JavaScript初期化の確認

Turbo Driveで遷移すると、`window`や`document`は維持され、`DOMContentLoaded`は遷移のたびには発火しない。

Turboを有効にする機能では、次を確認する。

- `DOMContentLoaded`だけに依存していない
- 画面遷移のたびに必要な初期化が行われる
- 同じイベントリスナーが重複登録されない
- ページを離れる際に必要な後始末が行われる
- Turboのキャッシュから復元されたときも表示が正しい

可能なものはStimulus controllerへ移行し、`connect()`と`disconnect()`で初期化と後始末を管理する。

## 機能をTurbo対応済みにする条件

少なくとも次の操作をsystem testまたは手動確認で検証する。

- 対象リンクからの画面遷移
- フォーム送信の成功
- バリデーションエラー
- 連続した画面遷移
- ブラウザの戻る・進む
- ページの再読み込み
- 二重初期化やイベントの重複がないこと
- フラッシュメッセージ
- モーダルやドロップダウン
- ファイルアップロードやダウンロード
- 外部JavaScriptを利用する画面

対象機能に関係するテストに加え、`./bin/lint`を実行する。

## 実装レビュー時の確認項目

- `Turbo.session.drive = false`が維持されている
- `data-turbo="true"`の範囲が必要最小限になっている
- 有効化した範囲内に未対応のリンクやフォームが混ざっていない
- Turbo FrameのIDが要求元と遷移先で一致している
- HTMLでのフォールバックが維持されている
- `DOMContentLoaded`依存やグローバルなイベント登録を見落としていない
- 戻る・進むとTurboキャッシュを確認している
- 関連するsystem testが追加または更新されている

## サイト全体を有効にする場合

十分な機能がTurboへ移行し、共通JavaScriptと主要導線の対応が完了したら、`Turbo.session.drive = false`を削除してTurbo Driveをデフォルト有効にできる。

その段階では、Turboに対応できない例外的なリンクやフォームだけに`data-turbo="false"`を付ける運用へ切り替える。切り替えは別Issueとして扱い、主要導線のsystem testと手動確認を行う。

## 参考資料

- [Turbo Handbook: Drive](https://turbo.hotwired.dev/handbook/drive)
- [turbo-rails](https://github.com/hotwired/turbo-rails)
- [Turbo Reference: Attributes](https://turbo.hotwired.dev/reference/attributes)
