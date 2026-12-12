# Chzzk Video Downloader
Chzzkのリプレイビデオ用のダウンローダー

<div style='text-align: center'>
<img src='../../img/screenshots/screenshot_chzzkvideodownloader.png' />
<p><i>(この画像は最新の情報と異なる場合があります。)</i></p>
</div>

## バージョン
Version 2.15.0, December 13, 2026 00:00:00

## 必須事項
- **[必須]** Streamlink（Streamlink 8.6.1またはそれ以上が必要）
- **[必須]** FFmpegの公式メジャーバージョン（FFmpeg 8.0またはそれ以上が必要）

## 使用法
```
ChzzkVideoDownloader [options] video
```

### オプション
`-h detailed`を使用すると、すべてのオプションの詳細なヘルプが表示されます。

#### 引数
```
video                   ダウンロードするビデオ番号またはURL
-i, --input INPUT       ダウンロードリストファイルを設定
```

#### 一般
```
-h, --help              ヘルプメッセージを表示 (basic|all|detailed)
-v, --version           バージョン情報を表示
-y, --yes               すべての確認値を自動的に「はい」に設定
-d, --display [MODE]    表示モードを設定 (quiet|simple|fluent|all)
```

#### 認証
```
-a, --auth [AUTH]       認証資格情報の処理方法を設定 (reuse|reissue|ignore)
--authaut AUTHAUT       認証資格情報の認証キーを設定
--authses AUTHSES       認証資格情報のセッションキーを設定
--authcookie COOKIE     認証資格情報を取得するためのNetscape形式のクッキーファイルを設定
--adult [ADULT]         認証情報が無効な場合のアダルトコンテンツ処理方法を設定 (ask|skip)
```

#### ダウンロード
```
-q, --quality [QUALITY] ダウンロードする目標画質を設定 (例: 1080p)
--codec [CODEC]         優先するビデオコーデックを設定 (auto または h264)
--offset OFFSET         冒頭からスキップする時間を設定 (単一ソースのHLSダウンロードのみ対応)
--duration DURATION     ダウンロードする最大持続時間を設定 (単一ソースのHLSダウンロードのみ対応)
--download [DOWNLOAD]   ダウンロード方法を設定 (default|alter)
--limit [LIMIT]         最大ダウンロード速度を設定 (ABR_HLS のみ, 例: 512K, 10M, 1G, デフォルト: 0)
--cdn [CDN]             ビデオのダウンロードに使用するCDNを設定 (default, naver, akamai)
```

#### 最終処理
```
--final [FINAL]         最終処理方法を設定 (bypass|convert|cleanup|cconvert|ccleanup, ABR_HLSには適用不可能)
--custom [CUSTOM]       最終処理のカスタムオプションを設定 (cconvert|ccleanupのみ)
--ext [EXT]             保存ファイルの拡張子を設定 (cconvert|ccleanupのみ)
```

#### ディレクトリ
```
--work [WORK]           作業ディレクトリを設定
--work-user [USER]      リモート作業ディレクトリのユーザー名を設定
--work-pass [PASS]      リモート作業ディレクトリのパスワードを設定
--out [OUT]             保存ディレクトリを設定
--out-user [USER]       リモート保存ディレクトリのユーザー名を設定
--out-pass [PASS]       リモート保存ディレクトリのパスワードを設定
--temp [TEMP]           一時ディレクトリを設定
--temp-user [USER]      リモート一時ディレクトリのユーザー名を設定
--temp-pass [PASS]      リモート一時ディレクトリのパスワードを設定
```

#### 保存
```
--name [NAME]           保存ファイル名の形式を設定
--category [CATEGORY]   保存時のカテゴリ分け方法を設定 (none|streamer)
--exist [EXIST]         対象ファイルが既に存在する場合の保存方法を設定 (rename|skip|overwrite)
--threshold [THRESHOLD] ディスク空き容量のしきい値を設定 (1-50%)
--thumb [THUMB]         サムネイル画像の処理方法を設定 (skip|match|save|best)
```

#### メタデータ
```
--metadata [METADATA]   メタデータを保存またはスキップ (save|skip)
```

#### RPC
```
--rpc                   JSON-RPCサーバーを有効化
--rpcexpose [EXPOSE]    JSON-RPCサーバーの公開方法を設定 (close|open)
--snapshot SNAPSHOT     ステータスが変更されるたびにJSONファイルにスナップショットを保存
--rpcport [PORT]        JSON-RPCサーバーのポートを設定 (デフォルト: 63000, 49152-65300)
--rpcid [ID]            JSON-RPCサーバーのIDを設定 (デフォルト: 30)
```

#### プラグイン
```
--pnpath [PATH]         通知プラグインのパスを設定
--pnlanguage [LANGUAGE] 通知プラグインで使用する言語を設定
--pnparams [PARAMS]     通知プラグインのパラメーターを設定
--pntexttype [TYPE]     通知プラグインで使用するテキスト形式を設定 (plain|markdown|html|slack)
```

#### 設定
```
--startup [STARTUP]     起動方法を設定 (normal|fast)
--settings [SETTINGS]   設定保存時の動作を設定 (default|update|display|skip|quit)
--reset                 すべての設定をリセット
```

### 使用例
```powershell
ChzzkVideoDownloader 1602969 --thumb best --work work --out out --temp temp
```

## ダウンロードするビデオの設定
ビデオ番号またはURLを直接指定してリプレイビデオをダウンロードできます。

例えば、ビデオURLがhttps://chzzk.naver.com/video/1602969の場合、ビデオ番号は**1602969**です。このビデオをダウンロードするには、以下のコマンドを使用します。

```powershell
ChzzkVideoDownloader 1602969
ChzzkVideoDownloader https://chzzk.naver.com/video/1602969
```

複数のビデオを順番にダウンロードしたい場合は、以下のようにリストファイルを作成し、UTF-8形式のテキストファイルとして保存してください。（例: `list.txt`）

```
# リストサンプル
https://chzzk.naver.com/video/2676946
2555164
https://chzzk.naver.com/video/2631744
https://chzzk.naver.com/video/2620211
https://chzzk.naver.com/video/2590216
2453109
```

その後、以下のコマンドを使用してダウンロードします。

```powershell
ChzzkVideoDownloader -i list.txt
ChzzkVideoDownloader --input list.txt
```

## 認証資格情報のリセット
成人限定ビデオなど、NAVER認証資格情報が必要なビデオをダウンロードするには、以下の情報を指定する必要があります。

- Chzzkのクッキーから取得したNAVER IDの認証キー（`NID_AUT`）
- Chzzkのクッキーから取得したNAVER IDのセッションキー（`NID_SES`）

認証資格情報が必要なビデオをダウンロードする際に、認証資格情報が見つからない場合は、認証情報の入力プロンプトが自動的に表示されます。

一度入力すると、デフォルトとして設定され、以後の実行では再入力の必要はありません。Chzzk認証資格情報の取得方法については、`how_to_get_chzzk_credential.ja-JP.pdf`を参照してください。

認証資格情報が変更された場合や、別のIDでログインしてリセットする必要がある場合は、以下のコマンドを使用してください。

```powershell
ChzzkVideoDownloader video_no または url -a reset
ChzzkVideoDownloader video_no または url --auth reset
```

一時的に認証情報を無視する必要がある場合は、以下のコマンドを使用してください。

```powershell
ChzzkVideoDownloader video_no または url -a ignore
ChzzkVideoDownloader video_no または url --auth ignore
```

`-y`または`--yes`パラメータを使用すると、確認なしで認証情報の入力プロンプトが自動的に表示されます。

```powershell
ChzzkVideoDownloader video_no または url -y
ChzzkVideoDownloader video_no または url --yes
```

## コンテンツ配信ネットワークの選択
デフォルトでは、動画のダウンロードにはChzzkから提供されるCDNが使用されます。動画のダウンロードに使用するCDNを指定するには、以下のコマンドを使用してください。

```powershell
ChzzkVideoDownloader video_no または url --cdn naver
ChzzkVideoDownloader video_no または url --cdn akamai
```

以下のオプションを使用できます。

- `default`: Chzzkから提供されるデフォルトのCDNを使用します。
- `naver`: ダウンロード速度は非常に高速ですが、一部のダウンロードでファイルが破損する可能性があります。
- `akamai`: ダウンロード時のファイル破損を防げる場合がありますが、ダウンロード速度が大幅に遅くなる可能性があります。

通常はデフォルト設定の使用を推奨します。ダウンロードした動画が破損している場合は、Akamai CDNを使用して再度ダウンロードしてみてください。

このオプションをデフォルトに戻すには、値を指定せずに`--cdn`のみを使用してください。

```powershell
ChzzkVideoDownloader video_no または url --cdn
```

## ダウンロードする目標画質の指定
デフォルトでは、すべてのストリームは可能な限り最高の画質でダウンロードされます。ただし、ストレージ節約などの理由で別の画質で保存したい場合は、以下のコマンドを使用してください。また、ストリームが標準解像度を使用していない場合、指定した解像度に最も近い画質が自動的に選択されます。

```powershell
ChzzkVideoDownloader video_no または url -q 720p
ChzzkVideoDownloader video_no または url --quality 720p
```

このオプションをデフォルトに設定したい場合は、以下のように`-q`または`--quality`のみを使用してください。

```powershell
ChzzkVideoDownloader video_no または url -q
ChzzkVideoDownloader video_no または url --quality
```

## 優先するビデオコーデックの指定
デフォルトでは、ビデオコーデックは自動的に選択され、HEVCが優先されます。HEVCが利用可能な場合でもH.264を使用したい場合は、以下のコマンドを使用してください。

```powershell
ChzzkVideoDownloader video_no または url --codec h264
```

自動選択に戻す場合は、以下のように `auto` を指定してください。

```powershell
ChzzkVideoDownloader video_no または url --codec auto
```

## 保存ファイル名の形式設定
デフォルトでは、保存されるビデオとサムネイルのファイル名は`[{live_date}][{name}] {title}`の形式になります。この形式を変更したい場合は、以下のコマンドを使用してください。

```powershell
ChzzkVideoDownloader video_no または url --name "[{name}][{category}] {title}"
```

このオプションをデフォルトに設定したい場合は、以下のように`--name`のみを使用してください。

```powershell
ChzzkVideoDownloader video_no または url --name
```

### ファイル名形式タグ
ファイル名形式には以下の定義済みタグを使用できます。

- `{name}` - チャンネル名。
- `{verified}` - チャンネルが認証済みの場合、このタグは`[✓]`になります（認証されていない場合は空）。
- `{video_no}` - ビデオ番号。
- `{title}` - ビデオのタイトル。
- `{category_type}` - ビデオのカテゴリタイプ（設定されている場合）。
- `{category}` - ビデオのカテゴリ（設定されている場合）。
- `{category_value}` - ビデオのカテゴリの値（設定されている場合）。
- `{date...}` - 状況に応じた日付関連タグ。
- `{live_date...}` - ストリーム開始時の日付関連タグ。
- `{download_date...}` - ダウンロード開始時の日付関連タグ。
- `{publish_date...}` - ビデオ公開時の日付関連タグ。
- `{media...}` - メディア情報関連のタグ。

メディア関連タグでは以下の要素が利用できます。

- `{media_quality}` - メディア品質（例: `1080p`）。
- `{media_video_width}` - ビデオの幅（ピクセル, 例: `1920`）。
- `{media_video_height}` - ビデオの高さ（ピクセル, 例: `1080`）。
- `{media_video_framerate}` - ビデオのフレームレート（fps, 例: `60.0`）。
- `{media_bitrate}` - ビットレート（bps, 例: `81920000`）。
- `{media_video_codec}` - ビデオコーデック（例: `H264`）。

日付関連タグでは、以下の詳細要素を展開できます。

- `{..._date}` - 日付（`%Y%m%d%H%M%S` 形式, 例: `20240607014327`）。
- `{..._date_year}` または `{..._date_year_full}` - 世紀を含む年（例: `2024`）。
- `{..._date_year_short}` - 世紀を含まない年（ゼロ埋め形式, 例: `24`）。
- `{..._date_month}` - 月（ゼロ埋め形式, `01`, `02`, ..., `12`）。
- `{..._date_month_full}` - 月の完全な名称（`January`, `February`, ..., `December`）。
- `{..._date_month_short}` - 月の略称（`Jan`, `Feb`, ..., `Dec`）。
- `{..._date_day}` - 日（ゼロ埋め形式, `01`, `02`, ..., `31`）。
- `{..._date_hour}` - 時（24時間表記, ゼロ埋め形式, `00`, `01`, ..., `23`）。
- `{..._date_minute}` - 分（ゼロ埋め形式, `00`, `01`, ..., `59`）。
- `{..._date_second}` - 秒（ゼロ埋め形式, `00`, `01`, ..., `59`）。

## サムネイル画像の処理方法

```powershell
ChzzkVideoDownloader video_no または url --thumb best
```

`--thumb`パラメータで設定可能な処理方法は以下の通りです。

- `skip`: 保存しない
- `match`: 選択した動画画質に合わせて保存（サーバーのデフォルト）
- `save`: 互換性を保つために残されている`match`の別名
- `best`: 可能な場合、最高解像度で保存

このオプションをデフォルトに設定したい場合は、以下のように`--thumb`のみを使用してください。

```powershell
ChzzkVideoDownloader video_no または url --thumb
```

## メタデータの保存
リプレイ情報を基に動画にメタデータを保存するには、以下のコマンドを使用します。

```powershell
ChzzkVideoDownloader video_no または url --metadata save
```

この機能をオフにするには、以下のコマンドを使用します。

```powershell
ChzzkVideoDownloader video_no または url --metadata skip
```

## 表示モードの設定
デフォルトでは、詳細な情報が表示されます。ただし、情報が不要な場合は、以下のコマンドで非表示にすることができます。

```powershell
ChzzkVideoDownloader video_no または url -d quiet
ChzzkVideoDownloader video_no または url --display quiet
```

`--display`パラメータで設定可能な表示モードは以下の通りです。

- `quiet` - すべての情報を非表示にします。
- `simple` - 簡単な情報のみを表示します。
- `fluent` - 詳細な情報を表示します。
- `all` - すべての情報を表示します。

このオプションをデフォルトに設定したい場合は、以下のように`-d`または`--display`のみを使用してください。

```powershell
ChzzkVideoDownloader video_no または url -d
ChzzkVideoDownloader video_no または url --display
```

## 最終処理
Chzzk Video Downloaderは`vod_status`が`UPLOAD`または`NONE`の場合、ライブダウンロード中に`.ts`拡張子のMPEGTS形式でダウンロードし、ダウンロード完了時に最終処理段階で`.mp4`拡張子のMPEG4形式に変換します。ただし、最終処理方法は`--final`オプションで以下のように設定できます。

```powershell
ChzzkVideoDownloader video_no または url --final all
```

`--final`パラメータで設定可能な最終処理方法は以下の通りです。

- `none` - トランスポートストリームファイル（`.ts`）をダウンロードするだけで、変換ステージをスキップします。トランスポートストリームファイルは再生には外部コンバータでの変換が必要です。
- `convert` - トランスポートストリームファイル（`.ts`）をビデオファイル（`.mp4`）に変換しますが、トランスポートストリームファイルは削除しません。
- `cleanup` - トランスポートストリームファイル（`.ts`）をビデオファイル（`.mp4`）に変換し、トランスポートストリームファイルを削除します。
- `cconvert` - `--custom`によるカスタムオプションでトランスポートストリームファイル（`.ts`）をビデオファイル（`.mp4`）に変換しますが、トランスポートストリームファイルは削除しません。
- `ccleanup` - `--custom`によるカスタムオプションでトランスポートストリームファイル（`.ts`）をビデオファイル（`.mp4`）に変換し、トランスポートストリームファイルを削除します。

```powershell
ChzzkVideoDownloader video_no または url --final convert
```

このオプションをデフォルトに設定したい場合は、以下のように`--final`のみを使用してください。

```powershell
ChzzkVideoDownloader video_no または url --final
```

### 最終処理中のカスタムエンコード
`--final`パラメータに`cconvert`または`ccleanup`を指定した場合は、`--custom`パラメータを使用して最終処理に使用するエンコードオプションを指定できます。エンコードオプション自体がコマンドライン引数の形式を取るため、エラーを防ぐには`=`演算子と`"`の引用符で囲む必要があります。例えば、次の設定は`HEVC`コーデックでエンコードするように指定しています:

```powershell
ChzzkVideoDownloader video_no または url --final cconvert --custom="-c:v libx265 -crf 25 -c:a aac -b:a 128k"
```

設定内容をカスタムオプションセットファイルとして保存しておき、実行時にその内容を読み込んで処理することも可能です。

```text
-c:v libx265 -crf 25 -c:a aac -b:a 128k
```

たとえば、`hevc_sw_128k.set`というファイルに上記の内容が保存されている場合、以下のようにファイル名を指定できます。

```powershell
ChzzkVideoDownloader video_no または url --final cconvert --custom=hevc_sw_128k.set
```

このオプションをデフォルトに設定したい場合は、以下のように`--custom`のみを使用してください。

```powershell
ChzzkVideoDownloader video_no または url --custom
```

また、カスタムオプションに応じて拡張子を変更する必要がある場合は、`--ext` パラメータで指定できます。

```powershell
ChzzkVideoDownloader video_no または url --final cconvert --custom=av1_nvenc_128k.set --ext=.av1
```

カスタムエンコードはパフォーマンスが最適でないため推奨されません。より良い結果を得るには、外部の専用プロフェッショナルエンコーダーの使用を検討してください。

## 開始オフセットの設定
冒頭からスキップする時間を設定するには、以下のコマンドを使用します。

```powershell
ChzzkVideoDownloader video_no または url --offset 30
```

デフォルトでは時間の単位は秒です。しかし、以下のように時間、分、秒、ミリ秒で設定することも可能です。

```powershell
ChzzkVideoDownloader video_no または url --offset 1:23:45.67
ChzzkVideoDownloader video_no または url --offset 1h30m45.67s
```

この機能は以下の場合には使用できません。

- `-i`オプションを使用して複数のVODをダウンロードする場合
- ダウンロード方式が`DIRECT`の場合

## ダウンロードする持続時間の設定
ダウンロード持続時間を設定するには、以下のコマンドを使用します。

```powershell
ChzzkVideoDownloader video_no または url --duration 3600
```

デフォルトでは時間の単位は秒です。しかし、以下のように時間、分、秒、ミリ秒で設定することも可能です。

```powershell
ChzzkVideoDownloader video_no または url --duration 1:23:45.67
ChzzkVideoDownloader video_no または url --duration 1h30m45.67s
```

この機能は以下の場合には使用できません。

- `-i`オプションを使用して複数のビデオをダウンロードする場合
- ダウンロード方式が`DIRECT`の場合

## 作業ディレクトリの設定
作業に必要なファイルが保存されるディレクトリを指定するには、以下のコマンドを使用します。

```powershell
ChzzkVideoDownloader video_no または url --work work
```

このオプションをデフォルトに設定したい場合は、以下のように`--work`のみを使用してください。

```powershell
ChzzkVideoDownloader video_no または url --work
```

## 保存ディレクトリの設定
ダウンロードしたファイルが保存されるディレクトリを指定するには、以下のコマンドを使用します。

```powershell
ChzzkVideoDownloader video_no または url --out out
```

デフォルトでは、すべてのファイルはストリーマーごとのサブディレクトリに分類して保存されます。ストリーマーごとに分類せずに保存する場合は、次のコマンドを使用してください。

```powershell
ChzzkVideoDownloader video_no または url --category none
```

このオプションをデフォルトに設定したい場合は、以下のように`--out`または`--category`のみを使用してください。

```powershell
ChzzkVideoDownloader video_no または url --out --category
```

## 一時ディレクトリの設定
ダウンロード中のファイルが保存される一時ディレクトリを指定するには、以下のコマンドを使用します。

```powershell
ChzzkVideoDownloader video_no または url --temp temp
```

このオプションをデフォルトに設定したい場合は、以下のように`--temp`のみを使用してください。

```powershell
ChzzkVideoDownloader video_no または url --temp
```

## ディレクトリ指定方法
ディレクトリは次のように指定できます。

```powershell
ChzzkVideoDownloader video_no or url --temp temp
```

実行ファイルが存在するディレクトリのサブディレクトリである`temp`ディレクトリを一時ディレクトリとして指定します。このディレクトリが存在しない場合は、新しく作成されます。

```powershell
ChzzkVideoDownloader video_no or url --work \Users\Username\Documents\chzzk_work
```

現在のドライブ上の`\Users\Username\Documents\chzzk_work`ディレクトリを作業ディレクトリとして指定します。このディレクトリが存在しない場合は、新しく作成されます。

```powershell
ChzzkVideoDownloader video_no or url --work C:\Users\Username\Documents\chzzk_work
```

もちろん、上記のようにドライブ(例:`C:`)を直接指定することもできます。

```powershell
ChzzkVideoDownloader video_no or url --out \\192.168.0.1\chzzk\out
```

`\\192.168.0.1\chzzk\out`のUNCパスを基盤としたネットワークストレージのディレクトリを保存ディレクトリとして指定します。このディレクトリが存在しない場合は、新しく作成されます。

ネットワークストレージにファイルを保存する際、接続するためにユーザー名とパスワードを入力する必要があります。この情報は次のように指定できます。

```powershell
ChzzkVideoDownloader video_no or url --work-user username --work-pass password
ChzzkVideoDownloader video_no or url --out-user username --out-pass password
ChzzkVideoDownloader video_no or url --temp-user username --temp-pass password
```

## 対象ファイルが既に存在する場合の保存方法の設定
デフォルトでは、同じ名前のファイルが既に存在する場合、ファイル名の後ろに`(n)`を付けて保存します。ただし、次のコマンドを使用してファイルを上書きするか、ダウンロード自体をスキップするよう設定できます。

```powershell
ChzzkVideoDownloader video_no または url --exist overwrite
ChzzkVideoDownloader video_no または url --exist skip
```

このオプションをデフォルトに設定したい場合は、以下のように`--exist`のみを使用してください。

```powershell
ChzzkVideoDownloader video_no または url --exist
```

## 最大ダウンロード速度の設定 (ネットワーク帯域幅の制御)
ネットワーク帯域幅を制御するためにダウンロード速度を制限する必要がある場合は、以下のコマンドを使用してください。`0`を指定すると制限なしになります。`K`、`M`、`G`を付加できます。(`1K`=`1024`, `1M`=`1024K`, `1G`=`1024M`)

この機能は、動画形式が`ABR_HLS`の場合にのみ適用されます。それ以外の動画形式では、ダウンロード速度制限の設定は適用されません。

```powershell
ChzzkVideoDownloader video_no または url --limit 10M
```

このオプションをデフォルトに設定したい場合は、以下のように`--limit`のみを使用してください。

```powershell
ChzzkVideoDownloader video_no または url --limit
```

## 空き容量が閾値を下回った場合にダウンロードを停止する設定
デフォルトでは、保存ディレクトリおよび一時ディレクトリの空き容量が5%以下になると、ダウンロードを停止します。空き容量のしきい値を変更するには、次のコマンドを使用してください。しきい値はサイズまたはパーセント(%)で指定でき、有効範囲はディスク総容量の 1～50%です。

```powershell
ChzzkVideoDownloader video_no または url --threshold 20%
ChzzkVideoDownloader video_no または url --threshold 1GB
ChzzkVideoDownloader video_no または url --threshold 100M
ChzzkVideoDownloader video_no または url --threshold 800MiB
```

サイズでしきい値を指定する場合は、SI 単位（KB、MB、GB...）または IEC 単位（KiB、MiB、GiB...）を使用できます。また、接頭辞のみ（K、Ki、M、Mi、G、Gi...）を指定することも可能です。もちろん、単位を付けずにバイト単位で指定することもできます。

空き容量に応じたダウンロード停止機能を無効化するには、以下のコマンドを使用してください。

```powershell
ChzzkVideoDownloader video_no または url --threshold -
```

このオプションをデフォルト値にリセットするには、引数なしで --threshold を使用してください。

```powershell
ChzzkVideoDownloader video_no または url --threshold
```

## ダウンロード方法の設定
軽量なダウンロードモジュールが代替として含まれています。代替モジュールを試すには、以下のコマンドを使用してください。

```powershell
ChzzkVideoDownloader video_no または url --download alter
```

## 設定保存時の動作設定
すべてのオプションは、デフォルトで設定ファイルに自動保存されます。

ただし、`--settings`パラメーターの後にオプションを指定することで、設定を保存するかどうか、または設定内容を確認するかを選択できます。

```powershell
ChzzkVideoDownloader video_no または url --settings skip
```

- `default` – 選択したオプションを設定ファイルに保存してから、ダウンロードを進めます。
- `skip` – 選択したオプションを保存せず、現在のセッションにのみ適用してから、ダウンロードを進めます。
- `update` – 選択したオプションを設定ファイルに保存し、変更された設定内容を表示して終了します。
- `show` – 選択したオプションをすべて無視し、既存の設定内容を表示して終了します。
- `quit` – 選択したオプションを設定ファイルに保存して終了します。

なお、次の情報は別途管理されており、`--settings`パラメーターのオプションに関係なく常に保存されます。

- Chzzkのクッキーから取得したNAVER IDの認証キー（`NID_AUT`）
- Chzzkのクッキーから取得したNAVER IDのセッションキー（`NID_SES`）

## プラグイン
Chzzk Video Downloaderは、プラグインを通じてユーザーの個人の嗜好や環境に合わせた追加機能を提供します。

### 通知プラグイン
通知プラグインを登録すると、Chzzk Video Downloaderの動作状態を外部ソリューションを通じて簡単に確認できます。デフォルトで提供する通知プラグインは次の通りです。

- `pn_slack` - Slack通知プラグイン
- `pn_telegram` - Telegram通知プラグイン

次のように`--pnpath`パラメータを使用することで通知プラグインを登録できます。通知プラグインは一度に一つのみ有効となるため、複数回登録した場合は最後に登録されたプラグインのみが有効になります。プラグインが登録されると、以降に起動されるすべてのChzzk Video Downloaderに適用されます。

```powershell
ChzzkVideoDownloader video_no または url --pnpath=pn_...
```

`--pnlanguage`パラメータを使用して通知メッセージの言語を指定できます。

```powershell
ChzzkVideoDownloader video_no または url --pnpath=pn_... --pnlanguage=ko-KR
```

通知プラグインがMarkdown形式またはHTML形式をサポートしている場合は、`--pntexttype`パラメータを使用して通知メッセージのテキスト形式を指定できます。

```powershell
ChzzkVideoDownloader video_no または url --pnpath=pn_... --pntexttype=html
```

通知プラグインにはユーザーが独自に開発したプラグインも指定することができ、その際にプラグインに渡す必要があるパラメータがある場合は、`--pnparams`パラメータを使用して指定できます。このときメッセージが入る位置には`%M`を指定する必要があります。

```powershell
ChzzkVideoDownloader video_no または url --pnpath=userpn_... --pnparams="--user --message %M"
```

通知プラグインの登録を解除するには、プラグインを指定せずに`--pnpath`のみを使用してください。

```powershell
ChzzkVideoDownloader video_no または url --pnpath
```

## すべての設定をリセット
長期使用の間に設定が複雑になった場合、すべての設定をリセットするには以下のコマンドを使用してください。

```powershell
ChzzkVideoDownloader --reset
```

これにより、以下の情報がリセットされます。

- Chzzkのクッキーから取得したNAVER IDの認証キー（`NID_AUT`）
- Chzzkのクッキーから取得したNAVER IDのセッションキー（`NID_SES`）
- ダウンロードする目標画質の設定
- サムネイル画像の保存設定
- ダウンロード詳細の表示設定
- 保存ディレクトリと一時ディレクトリの設定

## バージョン情報の表示
バージョン情報を確認するには、以下のコマンドを使用します。

```powershell
ChzzkVideoDownloader --version
```

## ヘルプの表示
簡単なパラメータヘルプを表示するには、以下のコマンドを使用します。

```powershell
ChzzkVideoDownloader -h
ChzzkVideoDownloader --help
```

## パラメータの優先順位
`--reset`、`-h`、`--version`以外のパラメータは、以下のように任意の順序で使用できますが、同じパラメータを複数使用することはできません。

```powershell
ChzzkVideoDownloader 1602969 --out out
```

`-h`および`--version`パラメータは、最初に使用されたもののみが処理され、その後すぐに終了します。したがって、以下のコマンドはバージョン情報のみを出力します。

```powershell
ChzzkVideoDownloader --version -h
```

`--reset`パラメータは設定をリセットし、以前に設定された値を無視して終了します。したがって、以下のコマンドではビデオ番号が無視されます。

```powershell
ChzzkVideoDownloader 1602969 --reset
```

## 推奨初期設定
初回使用時には、以下の設定をお勧めします。このコマンドは、作業ディレクトリ（`--work`）、出力ディレクトリ（`--out`）、一時ディレクトリ（`--temp`）を一度に設定し、ダウンロードしたビデオファイルを整理しやすくします。

```powershell
ChzzkVideoDownloader video_no または url --work work --out out --temp temp
```

## JSON-RPCを使用した外部からの制御
詳細な情報については、`how_to_control_chzzk_video_downloader.ja-JP.pdf`をご参照ください。

## お問い合わせ
Chzzk Downloader Suiteに関するご質問、バグ報告、または改善要望がございましたら、[GitHub]（https://github.com/Choonholic/ChzzkDownloader/）の[Issues]（https://github.com/Choonholic/ChzzkDownloader/issues/new）機能を通じてお知らせください。全ての言語に対応可能ですが、直接対応可能な言語は韓国語、英語、日本語、中国語です。他の言語については、機械翻訳を通じて対応するため、100%正確に対応できない場合があります。
