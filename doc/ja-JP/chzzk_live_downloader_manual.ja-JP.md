# Chzzk Live Downloader
Chzzkのストリーム用のダウンローダー

<div style='text-align: center'>
<img src='../../img/screenshots/screenshot_chzzklivedownloader.png' />
<p><i>(この画像は最新の情報と異なる場合があります。)</i></p>
</div>

## バージョン
Version 2.16.0, December 31, 2026 00:00:00

## 必須事項
- **[必須]** Streamlink（Streamlink 8.6.1またはそれ以上が必要）
- **[必須]** FFmpegの公式メジャーバージョン（FFmpeg 8.0またはそれ以上が必要）

## 使用法
```
ChzzkLiveDownloader [options]
```

### オプション

### Options
`-h detailed`を使用すると、すべてのオプションの詳細なヘルプが表示されます。

#### 引数
```
-i, --id ID             ストリーマーのIDを設定
-u, --uid [UID]         ストリーマーのUIDを設定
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

#### ストリーム
```
-f, --filter [FILTER]   ダウンロードフィルターを設定 (all|party|nonparty)
-q, --quality [QUALITY] ダウンロードする目標画質を設定 (例: 1080p)
--codec [CODEC]         優先するビデオコーデックを設定 (auto または h264)
--once URL              ストリームを一度だけダウンロード
--stream [STREAM]       ストリーム取得方法を設定 (standard|request-timemachine|force-timemachine)
--offset OFFSET         ストリームの冒頭からスキップする時間を設定
--duration DURATION     ダウンロードするストリームの最大持続時間を設定
--detect [DETECT]       検出間隔を設定 (デフォルト: 60、10-300)
--partytag [TAG]        'みんなで視聴'フィルター用のタグを設定
```

#### 最終処理
```
--final [FINAL]         最終処理方法を設定 (bypass|convert|cleanup|cconvert|ccleanup)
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
--rpcbaseport [PORT]    JSON-RPCサーバーのベースポートを設定 (デフォルト: 62000、49152-65300)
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
ChzzkLiveDownloader -i 2 --thumb best --detect 30 --work work --out out --temp temp
```

## 初期設定
初期設定には、以下の項目を準備してください。

- ストリーマーのチャンネルUID

初回使用時にはパラメータなしで実行します。

```powershell
ChzzkLiveDownloader
```

推奨初期設定については、後の[推奨初期設定]（#recommended-initial-settings）を参照してください。

## 複数のチャンネルを同時にダウンロード
複数のチャンネルを同時にダウンロードするには、新しいコマンドプロンプトまたはPowerShellコンソールを開き、Chzzk Live Downloaderを実行します。ただし、パラメータを指定せずに実行すると、Chzzk Live Downloaderは常に最初に登録したUIDのダウンロードを行います。新しいUIDを指定する場合、以下のコマンドで新しい構成を指定できます。

```powershell
ChzzkLiveDownloader -i n
ChzzkLiveDownloader --id n
```

指定したUIDは以下回以降も同じパラメータで設定すると再利用され、そのUIDのストリームを自動で検索してダウンロードします。

## 特定IDのUID設定またはリセット

### UID設定
特定のIDに割り当てるUIDを設定するには、以下のコマンドを使用します。

```powershell
ChzzkLiveDownloader -i n -u uid または url
ChzzkLiveDownloader --id n --uid uid または url
```

デフォルトIDに割り当てられたUIDを変更するには、`-i`（または`--id`）パラメータに`0`を指定するか、`-u`（または`--uid`）パラメータのみを指定して、以下のように実行します。

```powershell
ChzzkLiveDownloader -u uid または url
ChzzkLiveDownloader --uid uid または url
```

### UIDリセット
特定のIDに割り当てられたUIDをリセットするには、以下のコマンドを使用します。このコマンドは、該当するIDにUIDが以前に割り当てられていなくても動作します。

デフォルトIDの場合:

```powershell
ChzzkLiveDownloader -u
ChzzkLiveDownloader --uid
```

特定IDの場合:

```powershell
ChzzkLiveDownloader -i n -u
ChzzkLiveDownloader --id n --uid
```

## 一度だけ情報を保存せずにストリームをダウンロード
URLを指定してストリーマー情報を保存せずに一度だけストリームをダウンロードする場合、以下のコマンドを使用します。

```powershell
ChzzkLiveDownloader --once uid または url
```

## 認証資格情報のリセット
成人限定ストリームなど、NAVER認証資格情報が必要なストリームをダウンロードするには、以下の情報を指定する必要があります。

- Chzzkのクッキーから取得したNAVER IDの認証キー（`NID_AUT`）
- Chzzkのクッキーから取得したNAVER IDのセッションキー（`NID_SES`）

認証資格情報が必要なクリップをダウンロードする際に、認証資格情報が見つからない場合は、認証情報の入力プロンプトが自動的に表示されます。

一度入力すると、デフォルトとして設定され、以後の実行では再入力の必要はありません。Chzzk認証資格情報の取得方法については、`how_to_get_chzzk_credential.ja-JP.pdf`を参照してください。

認証資格情報が変更された場合や、別のIDでログインしてリセットする必要がある場合は、以下のコマンドを使用してください。

```powershell
ChzzkLiveDownloader -a reset
ChzzkLiveDownloader --auth reset
```

一時的に認証情報を無視する必要がある場合は、以下のコマンドを使用してください。

```powershell
ChzzkLiveDownloader -a ignore
ChzzkLiveDownloader --auth ignore
```

`-y`または`--yes`パラメータを使用すると、確認なしで認証情報の入力プロンプトが自動的に表示されます。

```powershell
ChzzkLiveDownloader -y
ChzzkLiveDownloader --yes
```

## ダウンロードする目標画質の指定
デフォルトでは、可能な限り最高の画質でダウンロードが行われます。ただし、ストレージ節約やその他の理由で異なる画質で保存したい場合、以下のコマンドを使用します。また、ストリームが標準解像度を使用していない場合は、指定した解像度に最も近い画質が自動的に選択されます。

```powershell
ChzzkLiveDownloader -q 720p
ChzzkLiveDownloader --quality 720p
```

このオプションをデフォルトに設定したい場合は、以下のように`-q`または`--quality`のみを使用してください。

```powershell
ChzzkLiveDownloader -q
ChzzkLiveDownloader --quality
```

## 優先するビデオコーデックの指定
デフォルトでは、ビデオコーデックは自動的に選択され、HEVCが優先されます。HEVCが利用可能な場合でもH.264を使用したい場合は、以下のコマンドを使用してください。

```powershell
ChzzkLiveDownloader --codec h264
```

自動選択に戻す場合は、以下のように `auto` を指定してください。

```powershell
ChzzkLiveDownloader --codec auto
```

## 保存ファイル名の形式設定
デフォルトでは、保存されるビデオとサムネイルのファイル名は`[{download_date}][{name}] {title}`の形式になります。この形式を変更したい場合は、以下のコマンドを使用してください。

```powershell
ChzzkLiveDownloader --name "[{name}][{category}] {title}"
```

このオプションをデフォルトに設定したい場合は、以下のように`--name`のみを使用してください。

```powershell
ChzzkLiveDownloader --name
```

### ファイル名形式タグ
ファイル名形式には以下の定義済みタグを使用できます。

- `{name}` - チャンネル名。
- `{verified}` - チャンネルが認証済みの場合、このタグは`[✓]`になります（認証されていない場合は空）。
- `{channel_uid}` - チャンネルUID。
- `{title}` - ストリームのタイトル。
- `{category_type}` - ストリームのカテゴリタイプ（設定されている場合）。
- `{category}` - ストリームのカテゴリ（設定されている場合）。
- `{category_value}` - ストリームのカテゴリの値（設定されている場合）。
- `{date...}` - 状況に応じた日付関連タグ。
- `{live_date...}` - ストリーム開始時の日付関連タグ。
- `{download_date...}` - ダウンロード開始時の日付関連タグ。
- `{publish_date...}` - ビデオ公開時の日付関連タグ。
- `{media...}` - メディア情報関連のタグ。

メディア関連タグでは以下の要素が利用できます。

- `{media_quality}` - メディア品質（例: `1080p`）。
- `{media_encoding_track_id}` - エンコーディングトラックID（例: `1080p`）。
- `{media_video_profile}` - ビデオプロファイル（例: `high`）。
- `{media_audio_profile}` - オーディオプロファイル（例: `LC`）。
- `{media_video_codec}` - ビデオコーデック（例: `H264`）。
- `{media_video_bitrate}` - ビデオビットレート（ビット/秒, 例: `8000000`）。
- `{media_audio_bitrate}` - オーディオビットレート（ビット/秒, 例: `192000`）。
- `{media_video_framerate}` - ビデオフレームレート（フレーム/秒, 例: `60.0`）。
- `{media_video_width}` - ビデオの幅（ピクセル, 例: `1920`）。
- `{media_video_height}` - ビデオの高さ（ピクセル, 例: `1080`）。
- `{media_audio_sampling_rate}` - オーディオサンプリングレート（ヘルツ, 例: `48000`）。
- `{media_audio_channel}` - オーディオチャンネル（例: `2`）。
- `{media_video_dynamic_range}` - ビデオダイナミックレンジ（例: `SDR`）。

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

## ストリーム検出間隔の設定
デフォルトでは、ストリームの検出間隔は60秒に設定されています。これを変更するには、以下のコマンドを使用します。`n`は`10`から`300`の範囲で指定できます。したがって、検出間隔は10秒から最大5分まで設定できます。

```powershell
ChzzkLiveDownloader --detect n
```

このオプションをデフォルトに設定したい場合は、以下のように`--detect`のみを使用してください。

```powershell
ChzzkLiveDownloader --detect
```

### ダウンロードフィルター
みんなで視聴のストリームと通常ストリームを区別し、ダウンロードするかどうかを指定できます。さらに、みんなで視聴のストリームの場合は、指定したみんなで視聴タグのいずれかに該当する場合のみダウンロードするよう設定することもできます。

ダウンロードするストリームの種類を指定するには、以下のコマンドを使用します。

```powershell
ChzzkLiveDownloader --filter party
```

以下のコマンドでみんなで視聴タグを指定すると、指定したタグが設定されたみんなで視聴ストリームのみダウンロードします。

```powershell
ChzzkLiveDownloader --filter party --partytag TAG1,TAG2
```

## サムネイル画像の処理方法

```powershell
ChzzkLiveDownloader --thumb best
```

`--thumb`パラメータで設定可能な処理方法は以下の通りです。

- `skip`: 保存しない
- `match`: 選択した動画画質に合わせて保存（サーバーのデフォルト）
- `save`: 互換性を保つために残されている`match`の別名
- `best`: 可能な場合、最高解像度で保存

このオプションをデフォルトに設定したい場合は、以下のように`--thumb`のみを使用してください。

```powershell
ChzzkLiveDownloader --thumb
```

## メタデータの保存
ライブストリーム情報を基に動画にメタデータを保存するには、以下のコマンドを使用します。

```powershell
ChzzkLiveDownloader --metadata save
```

この機能をオフにするには、以下のコマンドを使用します。

```powershell
ChzzkLiveDownloader --metadata skip
```

## 表示モードの設定
デフォルトでは、詳細な情報が表示されます。ただし、情報が不要な場合は、以下のコマンドで非表示にすることができます。

```powershell
ChzzkLiveDownloader -d quiet
ChzzkLiveDownloader --display quiet
```

`--display`パラメータで設定可能な表示モードは以下の通りです。

- `quiet` - すべての情報を非表示にします。
- `simple` - 簡単な情報のみを表示します。
- `fluent` - 詳細な情報を表示します。
- `all` - すべての情報を表示します。

このオプションをデフォルトに設定したい場合は、以下のように`-d`または`--display`のみを使用してください。

```powershell
ChzzkLiveDownloader -d
ChzzkLiveDownloader --display
```

## 最終処理
デフォルトでは、Chzzk Live Downloaderはライブダウンロード中に`.ts`拡張子のMPEGTS形式でダウンロードし、ダウンロード完了時に最終処理段階で`.mp4`拡張子のMPEG4形式に変換します。ただし、最終処理方法は`--final`オプションで以下のように設定できます。

```powershell
ChzzkLiveDownloader --final all
```

`--final`パラメータで設定可能な最終処理方法は以下の通りです。

- `none` - トランスポートストリームファイル（`.ts`）をダウンロードするだけで、変換ステージをスキップします。トランスポートストリームファイルは再生には外部コンバータでの変換が必要です。
- `convert` - トランスポートストリームファイル（`.ts`）をビデオファイル（`.mp4`）に変換しますが、トランスポートストリームファイルは削除しません。
- `cleanup` - トランスポートストリームファイル（`.ts`）をビデオファイル（`.mp4`）に変換し、トランスポートストリームファイルを削除します。
- `cconvert` - `--custom`によるカスタムオプションでトランスポートストリームファイル（`.ts`）をビデオファイル（`.mp4`）に変換しますが、トランスポートストリームファイルは削除しません。
- `ccleanup` - `--custom`によるカスタムオプションでトランスポートストリームファイル（`.ts`）をビデオファイル（`.mp4`）に変換し、トランスポートストリームファイルを削除します。

```powershell
ChzzkLiveDownloader --final convert
```

このオプションをデフォルトに設定したい場合は、以下のように`--final`のみを使用してください。

```powershell
ChzzkLiveDownloader --final
```

### 最終処理中のカスタムエンコード
`--final`パラメータに`cconvert`または`ccleanup`を指定した場合は、`--custom`パラメータを使用して最終処理に使用するエンコードオプションを指定できます。エンコードオプション自体がコマンドライン引数の形式を取るため、エラーを防ぐには`=`演算子と`"`の引用符で囲む必要があります。例えば、次の設定は`HEVC`コーデックでエンコードするように指定しています:

```powershell
ChzzkLiveDownloader --final cconvert --custom="-c:v libx265 -crf 25 -c:a aac -b:a 128k"
```

設定内容をカスタムオプションセットファイルとして保存しておき、実行時にその内容を読み込んで処理することも可能です。

```text
-c:v libx265 -crf 25 -c:a aac -b:a 128k
```

たとえば、`hevc_sw_128k.set`というファイルに上記の内容が保存されている場合、以下のようにファイル名を指定できます。

```powershell
ChzzkLiveDownloader --final cconvert --custom=hevc_sw_128k.set
```

このオプションをデフォルトに設定したい場合は、以下のように`--custom`のみを使用してください。

```powershell
ChzzkLiveDownloader --custom
```

また、カスタムオプションに応じて拡張子を変更する必要がある場合は、`--ext` パラメータで指定できます。

```powershell
ChzzkLiveDownloader --final cconvert --custom=av1_nvenc_128k.set --ext=.av1
```

カスタムエンコードはパフォーマンスが最適でないため推奨されません。より良い結果を得るには、外部の専用プロフェッショナルエンコーダーの使用を検討してください。

## 開始オフセットの設定
ストリームの冒頭からスキップする時間を設定するには、以下のコマンドを使用します。

```powershell
ChzzkLiveDownloader --offset 30
```

デフォルトでは時間の単位は秒です。しかし、以下のように時間、分、秒、ミリ秒で設定することも可能です。

```powershell
ChzzkLiveDownloader --offset 1:23:45.67
ChzzkLiveDownloader --offset 1h30m45.67s
```

## ダウンロードする持続時間の設定および分割ダウンロード
ストリームのダウンロード持続時間を設定するには、以下のコマンドを使用します。`--once`パラメータが指定されていない場合、ダウンロードされたストリームは指定された持続時間で分割されます。

```powershell
ChzzkLiveDownloader --duration 3600
```

デフォルトでは時間の単位は秒です。しかし、以下のように時間、分、秒、ミリ秒で設定することも可能です。

```powershell
ChzzkLiveDownloader --duration 1:23:45.67
ChzzkLiveDownloader --duration 1h30m45.67s
```

## ストリーム取得方法の設定

デフォルトでは、Chzzk Live Downloaderは、配信でタイムマシン機能が有効になっている場合、取得可能な最も早い時点からストリームをダウンロードできるよう、タイムマシン録画を試みます。ただし、以下のコマンドでストリーム取得方法を任意に設定することができます。

```powershell
ChzzkLiveDownloader --stream standard
```

`--stream`パラメータで設定可能なストリーム取得方法は以下の通りです。

- `standard` - 通常のライブ録画を行います。
- `request-timemachine` - 配信でタイムマシン機能が有効になっている場合、タイムマシン録画を試みます（デフォルト）。
- `force-timemachine` - 配信でタイムマシン機能が有効になっているかどうかにかかわらず、タイムマシン録画を試みます。

タイムマシン録画が利用できない場合は、自動的に通常のライブ録画に切り替わります。

このオプションをデフォルト値に戻すには、以下のように値を指定せずに`--stream`のみを使用してください。

```powershell
ChzzkLiveDownloader --stream
```

## 作業ディレクトリの設定
作業に必要なファイルが保存されるディレクトリを指定するには、以下のコマンドを使用します。

```powershell
ChzzkLiveDownloader --work work
```

このオプションをデフォルトに設定したい場合は、以下のように`--work`のみを使用してください。

```powershell
ChzzkLiveDownloader --work
```

## 保存ディレクトリの設定
ダウンロードしたファイルが最終的に保存されるディレクトリを指定するには、以下のコマンドを使用します。

```powershell
ChzzkLiveDownloader --out out
```

デフォルトでは、すべてのファイルはストリーマーごとのサブディレクトリに分類して保存されます。ストリーマーごとに分類せずに保存する場合は、次のコマンドを使用してください。

```powershell
ChzzkLiveDownloader --category none
```

このオプションをデフォルトに設定したい場合は、以下のように`--out`または`--category`のみを使用してください。

```powershell
ChzzkLiveDownloader --out --category
```

## 一時ディレクトリの設定
ダウンロード中のファイルが保存される一時ディレクトリを指定するには、以下のコマンドを使用します。

```powershell
ChzzkLiveDownloader --temp temp
```

このオプションをデフォルトに設定したい場合は、以下のように`--temp`のみを使用してください。

```powershell
ChzzkLiveDownloader --temp
```

## ディレクトリ指定方法
ディレクトリは次のように指定できます。

```powershell
ChzzkLiveDownloader --temp temp
```

実行ファイルが存在するディレクトリのサブディレクトリである`temp`ディレクトリを一時ディレクトリとして指定します。このディレクトリが存在しない場合は、新しく作成されます。

```powershell
ChzzkLiveDownloader --work \Users\Username\Documents\chzzk_work
```

現在のドライブ上の`\Users\Username\Documents\chzzk_work`ディレクトリを作業ディレクトリとして指定します。このディレクトリが存在しない場合は、新しく作成されます。

```powershell
ChzzkLiveDownloader --work C:\Users\Username\Documents\chzzk_work
```

もちろん、上記のようにドライブ(例:`C:`)を直接指定することもできます。

```powershell
ChzzkLiveDownloader --out \\192.168.0.1\chzzk\out
```

`\\192.168.0.1\chzzk\out`のUNCパスを基盤としたネットワークストレージのディレクトリを保存ディレクトリとして指定します。このディレクトリが存在しない場合は、新しく作成されます。

ネットワークストレージにファイルを保存する際、接続するためにユーザー名とパスワードを入力する必要があります。この情報は次のように指定できます。

```powershell
ChzzkLiveDownloader --work-user username --work-pass password
ChzzkLiveDownloader --out-user username --out-pass password
ChzzkLiveDownloader --temp-user username --temp-pass password
```

## 対象ファイルが既に存在する場合の保存方法の設定
デフォルトでは、同じ名前のファイルが既に存在する場合、ファイル名の後ろに`(n)`を付けて保存します。ただし、次のコマンドを使用してファイルを上書きするか、ダウンロード自体をスキップするよう設定できます。

```powershell
ChzzkLiveDownloader --exist overwrite
ChzzkLiveDownloader --exist skip
```

このオプションをデフォルトに設定したい場合は、以下のように`--exist`のみを使用してください。

```powershell
ChzzkLiveDownloader --exist
```

## 空き容量が閾値を下回った場合にダウンロードを停止する設定
デフォルトでは、保存ディレクトリおよび一時ディレクトリの空き容量が5%以下になると、ダウンロードを停止します。空き容量のしきい値を変更するには、次のコマンドを使用してください。しきい値はサイズまたはパーセント(%)で指定でき、有効範囲はディスク総容量の 1～50%です。

```powershell
ChzzkLiveDownloader --threshold 20%
ChzzkLiveDownloader --threshold 1GB
ChzzkLiveDownloader --threshold 100M
ChzzkLiveDownloader --threshold 800MiB
```

サイズでしきい値を指定する場合は、SI 単位（KB、MB、GB...）または IEC 単位（KiB、MiB、GiB...）を使用できます。また、接頭辞のみ（K、Ki、M、Mi、G、Gi...）を指定することも可能です。もちろん、単位を付けずにバイト単位で指定することもできます。

空き容量に応じたダウンロード停止機能を無効化するには、以下のコマンドを使用してください。

```powershell
ChzzkLiveDownloader --threshold -
```

このオプションをデフォルト値にリセットするには、引数なしで --threshold を使用してください。

```powershell
ChzzkLiveDownloader --threshold
```

## 設定保存時の動作設定
すべてのオプションは、デフォルトで設定ファイルに自動保存されます。

ただし、`--settings`パラメーターの後にオプションを指定することで、設定を保存するかどうか、または設定内容を確認するかを選択できます。

```powershell
ChzzkLiveDownloader --settings skip
```

- `default` – 選択したオプションを設定ファイルに保存してから、ダウンロードを進めます。
- `skip` – 選択したオプションを保存せず、現在のセッションにのみ適用してから、ダウンロードを進めます。
- `update` – 選択したオプションを設定ファイルに保存し、変更された設定内容を表示して終了します。
- `show` – 選択したオプションをすべて無視し、既存の設定内容を表示して終了します。
- `quit` – 選択したオプションを設定ファイルに保存して終了します。

なお、次の情報は別途管理されており、`--settings`パラメーターのオプションに関係なく常に保存されます。

- 保存されたストリーマーチャンネルUIDの設定
- 各ストリーマーのダウンロード対象の画質設定
- Chzzkのクッキーから取得したNAVER IDの認証キー（`NID_AUT`）
- Chzzkのクッキーから取得したNAVER IDのセッションキー（`NID_SES`）

## プラグイン
Chzzk Live Downloaderは、プラグインを通じてユーザーの個人の嗜好や環境に合わせた追加機能を提供します。

### 通知プラグイン
通知プラグインを登録すると、Chzzk Live Downloaderの動作状態を外部ソリューションを通じて簡単に確認できます。デフォルトで提供する通知プラグインは次の通りです。

- `pn_slack` - Slack通知プラグイン
- `pn_telegram` - Telegram通知プラグイン

次のように`--pnpath`パラメータを使用することで通知プラグインを登録できます。通知プラグインは一度に一つのみ有効となるため、複数回登録した場合は最後に登録されたプラグインのみが有効になります。プラグインが登録されると、以降に起動されるすべてのChzzk Live Downloaderに適用されます。

```powershell
ChzzkLiveDownloader --pnpath=pn_...
```

`--pnlanguage`パラメータを使用して通知メッセージの言語を指定できます。

```powershell
ChzzkLiveDownloader --pnpath=pn_... --pnlanguage=ko-KR
```

通知プラグインがMarkdown形式またはHTML形式をサポートしている場合は、`--pntexttype`パラメータを使用して通知メッセージのテキスト形式を指定できます。

```powershell
ChzzkLiveDownloader --pnpath=pn_... --pntexttype=html
```

通知プラグインにはユーザーが独自に開発したプラグインも指定することができ、その際にプラグインに渡す必要があるパラメータがある場合は、`--pnparams`パラメータを使用して指定できます。このときメッセージが入る位置には`%M`を指定する必要があります。

```powershell
ChzzkLiveDownloader --pnpath=userpn_... --pnparams="--user --message %M"
```

通知プラグインの登録を解除するには、プラグインを指定せずに`--pnpath`のみを使用してください。

```powershell
ChzzkLiveDownloader --pnpath
```

## すべての設定をリセット
長期使用の間に設定が複雑になった場合、すべての設定をリセットするには以下のコマンドを使用してください。

```powershell
ChzzkLiveDownloader --reset
```

これにより、以下の情報がリセットされます。

- 保存されたストリーマーチャンネルUIDの設定
- 各ストリーマーのダウンロード対象の画質設定
- Chzzkのクッキーから取得したNAVER IDの認証キー（`NID_AUT`）
- Chzzkのクッキーから取得したNAVER IDのセッションキー（`NID_SES`）
- ストリーム検出間隔の設定
- サムネイル画像の保存設定
- ダウンロード詳細の表示設定
- 最終処理の設定
- 保存ディレクトリと一時ディレクトリの設定

## バージョン情報の表示
バージョン情報を確認するには、以下のコマンドを使用します。

```powershell
ChzzkLiveDownloader --version
```

## ヘルプの表示
簡単なパラメータヘルプを表示するには、以下のコマンドを使用します。

```powershell
ChzzkLiveDownloader -h
ChzzkLiveDownloader --help
```

## パラメータの優先順位
`--reset`、`-h`、`--version`以外のパラメータは、以下のように任意の順序で使用できますが、同じパラメータを複数使用することはできません。

```powershell
ChzzkLiveDownloader -i 1 -u --detect 30 --bypass -s
```

`-h`および`--version`パラメータは、最初に使用されたもののみが処理され、その後すぐに終了します。したがって、以下のコマンドはバージョン情報のみを出力します。

```powershell
ChzzkLiveDownloader --version -h
```

`--reset`パラメータは設定をリセットし、以前に設定された値を無視して終了します。したがって、以下のコマンドでは`--detect`パラメータが無視されます。

```powershell
ChzzkLiveDownloader --detect 30 --reset
```

## 推奨初期設定
初回使用時には、以下の設定をお勧めします。このコマンドは、作業ディレクトリ（`--work`）、出力ディレクトリ（`--out`）、一時ディレクトリ（`--temp`）を一度に設定し、ダウンロードしたビデオファイルを整理しやすくします。

```powershell
ChzzkLiveDownloader --work work --out out --temp temp
```

## JSON-RPCを使用した外部からの制御
詳細な情報については、`how_to_control_chzzk_live_downloader.ja-JP.pdf` をご参照ください。

## お問い合わせ
Chzzk Downloader Suiteに関するご質問、バグ報告、または改善要望がございましたら、[GitHub]（https://github.com/Choonholic/ChzzkDownloader/）の[Issues]（https://github.com/Choonholic/ChzzkDownloader/issues/new）機能を通じてお知らせください。全ての言語に対応可能ですが、直接対応可能な言語は韓国語、英語、日本語、中国語です。他の言語については、機械翻訳を通じて対応するため、100%正確に対応できない場合があります。
