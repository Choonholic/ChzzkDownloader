# Chzzk Clip Downloader
Downloader for Chzzk clips

<div style='text-align: center'>
<img src='../../img/screenshots/screenshot_chzzkclipdownloader.png' />
<p><i>(This image may not reflect the latest information.)</i></p>
</div>

## Version
Version 2.15.0, December 13, 2026 00:00:00

## Prerequisites
- **[Mandatory]** The official major versions of FFmpeg (Requires FFmpeg 8.0 or higher)

## Usage
```
ChzzkClipDownloader [options] clip
```

### Options
Use `-h detailed` to show detailed help for all options.

#### Arguments
```
clip                    Clip UID or URL to download
-i, --input INPUT       Set download list file
```

#### General
```
-h, --help              Show help information (basic|all|detailed)
-v, --version           Show version information
-y, --yes               Answer all confirmations with 'yes' automatically
-d, --display [MODE]    Set display mode (quiet|simple|fluent|all)
```

#### Authentication
```
-a, --auth [AUTH]       Set authentication credential control method (reuse|reissue|ignore)
--authaut AUTHAUT       Set auth key of authentication credential
--authses AUTHSES       Set session key of authentication credential
--authcookie COOKIE     Set Netscape cookie file of authentication credential
--adult [ADULT]         Set handling method for adult contents when credentials are invalid (ask|skip)
```

#### Download
```
--download [DOWNLOAD]   Set download method (default|alter)
--limit [LIMIT]         Set max download speed (e.g. 512K, 10M, 1G, default: 0)
```

#### Directories
```
--work [WORK]           Set working directory
--work-user [USER]      Set username for remote working directory
--work-pass [PASS]      Set password for remote working directory
--out [OUT]             Set output directory
--out-user [USER]       Set username for remote output directory
--out-pass [PASS]       Set password for remote output directory
--temp [TEMP]           Set temporary directory
--temp-user [USER]      Set username for remote temporary directory
--temp-pass [PASS]      Set password for remote temporary directory
```

#### Output
```
--name [NAME]           Set output filename format
--category [CATEGORY]   Set output categorize method (none|streamer)
--exist [EXIST]         Set save method when the target file already exists (rename|skip|overwrite)
--threshold [THRESHOLD] Set low disk space threshold (1-50%)
--thumb [THUMB]         Set the thumbnail saving preference (skip|match|save|best)
```

#### Metadata
```
--metadata [METADATA]   Save metadata or skip (save|skip)
```

#### RPC
```
--rpc                   Activate JSON-RPC server
--rpcexpose [EXPOSE]    Set JSON-RPC server exposure method (close|open)
--snapshot SNAPSHOT     Save snapshot to a JSON file whenever changing status
--rpcport [PORT]        Set JSON-RPC server port (default: 64000, 49152-65300)
--rpcid [ID]            Set JSON-RPC server ID (default: 50)
```

#### Plugin
```
--pnpath [PATH]         Set path to notification plugin
--pnlanguage [LANGUAGE] Set language used by notification plugin
--pnparams [PARAMS]     Set parameters for notification plugin
--pntexttype [TYPE]     Set text format used by notification plugin (plain|markdown|html|slack)
```

#### Settings
```
--startup [STARTUP]     Set startup method (normal|fast)
--settings [SETTINGS]   Set action when saving settings (default|update|display|skip|quit)
--reset                 Reset all settings
```

## Example
```powershell
ChzzkClipDownloader C46IcpG11p --thumb best --work work --out out --temp temp
```

## Setting up Clips to Download
The Clip UID or URL can be set directly to download a clip.

For example, Clip UID is **C46IcpG11p** if clip URL is https://chzzk.naver.com/clips/C46IcpG11p. To download this clip, use the following commands.

```powershell
ChzzkClipDownloader C46IcpG11p
ChzzkClipDownloader https://chzzk.naver.com/clips/C46IcpG11p
```

If you want to download several clips sequentially, you can create a list file as following, then save as a text file encoded as UTF-8. (e.g. `list.txt`)

```
# List Samples
https://chzzk.naver.com/clips/YY9plBpybL
C46IcpG11p
https://chzzk.naver.com/clips/gTSq4c8HaQ
https://chzzk.naver.com/clips/nZbWU27D95
```

Then, use the following commands to download.

```powershell
ChzzkClipDownloader -i list.txt
ChzzkClipDownloader --input list.txt
```

## Resetting Authentication Credential
To download a clip that requires NAVER authentication credential, such as an adult-only clip, you must specify the following information.

- NAVER ID authentication key obtained from the Chzzk cookie (`NID_AUT`)
- NAVER ID session key obtained from the Chzzk cookie (`NID_SES`)

When the authentication credential is not found when downloading a clip that requires it, a prompt to enter your authorization will be activated.

If you enter these values, they will be set as defaults, and subsequent runs will use them without further input. For more information on how to get Chzzk authentication credential, please refer to `how_to_get_chzzk_credential.en-US.pdf`.

If your authentication credential has been changed, or if you need to reset them by logging in with a different ID, use the following commands.

```powershell
ChzzkClipDownloader clip_uid or url -a reset
ChzzkClipDownloader clip_uid or url --auth reset
```

If you need to temporarily ignore authentication credential, use the following commands.

```powershell
ChzzkClipDownloader clip_uid or url -a ignore
ChzzkClipDownloader clip_uid or url --auth ignore
```

With `-y` or `--yes` parameters, a prompt to enter the authorization will be activated automatically without any confirmation.

```powershell
ChzzkClipDownloader clip_uid or url -y
ChzzkClipDownloader clip_uid or url --yes
```

## Setting Output Filename Format
By default, the filename of clips and thumbnails to be saved will be `[{download_date}][{name}] {title}`. If you want to change this format, use the following command.

```powershell
ChzzkClipDownloader clip_uid or url --name "[{name}][{category}] {title}"
```

To reset this option to its default value, use `--name` without specifying a value, as shown below.

```powershell
ChzzkClipDownloader clip_uid or url --name
```

### Filename Format Tags
The following pre-defined tags can be used for filename format.

- `{name}` - Channel Name.
- `{verified}` - If channel is verified one, this tag will be `[✓]` or empty.
- `{clip_uid}` - Clip UID.
- `{title}` - Title of the clip.
- `{date...}` - Date-related tags depending on the context.
- `{download_date...}` - Date-related tags when the stream started.
- `{media...}` - Media information-related tags.

For the media-related tags, the following elements are available.

- `{media_quality}` - Media Quality. (e.g. `1080p`)
- `{media_video_width}` - Video width as pixels. (e.g. `1920`)
- `{media_video_height}` - Video height as pixels. (e.g. `1080`)
- `{media_video_bitrate}` - Video bitrate as bit-per-second. (e.g. `8000000`)
- `{media_audio_bitrate}` - Audio bitrate as bit-per-second. (e.g. `192000`)
- `{media_video_codec}` - Video codec. (e.g. `H264`)

For the date-related tags, the detailed elements can be expanded as below.

- `{..._date}` - Date with `%Y%m%d%H%M%S` format. (e.g. `20240607014327`)
- `{..._date_year}` or `{..._date_year_full}` - Year with century as a decimal number. (e.g. `2024`)
- `{..._date_year_short}` - Year without century as a zero-padded decimal number. (e.g. `24`)
- `{..._date_month}` - Month as a zero-padded decimal number. (`01`, `02`, ..., `12`)
- `{..._date_month_full}` - Month as full name. (`January`, `February`, ..., `December`)
- `{..._date_month_short}` - Month as abbreviated name. (`Jan`, `Feb`, ..., `Dec`)
- `{..._date_day}` - Day of the month as a zero-padded decimal number. (`01`, `02`, ..., `31`)
- `{..._date_hour}` - Hour (24-hour clock) as a zero-padded decimal number. (`00`, `01`, ..., `23`)
- `{..._date_minute}` - Minute as a zero-padded decimal number. (`00`, `01`, ..., `59`)
- `{..._date_second}` - Second as a zero-padded decimal number. (`00`, `01`, ..., `59`)

## Thumbnail Image Handling
To save thumbnail images separately, use the following command.

```powershell
ChzzkClipDownloader clip_uid or url --thumb best
```

The following handling methods can be set with options of `--thumb` parameter.

- `skip`: Do not save the thumbnail.
- `match`: Match the selected video quality (server default).
- `save`: Alias for `match`, retained for compatibility.
- `best`: Use the highest resolution available.

To reset this option to its default value, use `--thumb` without specifying a value, as shown below.

```powershell
ChzzkClipDownloader clip_uid or url --thumb
```

## Saving Metadata
To save metadata based on clip information, use the following command.

```powershell
ChzzkClipDownloader clip_uid or url --metadata save
```

To turn off this feature, use the following command.

```powershell
ChzzkClipDownloader clip_uid or url --metadata skip
```

## Setting Display Mode
By default, fluent details will be displayed. However, if you don't need the details, you can use the following command to supress them.

```powershell
ChzzkClipDownloader clip_uid or url -d quiet
ChzzkClipDownloader clip_uid or url --display quiet
```

The following display methods can be set with options of `--display` parameter.

- `quiet` - Suppress all details.
- `simple` - Show simplified details only.
- `fluent` - Show fluent details.
- `all` - Show all details.

To reset this option to its default value, use `-d` or `--display` without specifying a value, as shown below.

```powershell
ChzzkClipDownloader clip_uid or url -d
ChzzkClipDownloader clip_uid or url --display
```

## Setting Working Directory
You can use the following command to specify the directory where required files are stored to work properly.

```powershell
ChzzkClipDownloader clip_uid or url --work work
```

To reset this option to its default value, use `--work` without specifying a value, as shown below.

```powershell
ChzzkClipDownloader clip_uid or url --work
```

## Setting Output Directory
You can use the following command to specify the directory where downloaded files are saved.

```powershell
ChzzkClipDownloader clip_uid or url --out out
```

By default, all files are categorized and saved in subdirectories by streamer. If you want to save files without categorizing them by streamer, use the following command.

```powershell
ChzzkClipDownloader clip_uid or url --category none
```

To reset this option to its default value, use `--out` and `--category` without specifying a value, as shown below.

```powershell
ChzzkClipDownloader clip_uid or url --out --category
```

## Setting Temporary Directory
You can use the following command to specify the temporary directory where the files being downloaded are saved.

```powershell
ChzzkClipDownloader clip_uid or url --temp temp
```

To reset this option to its default value, use `--temp` without specifying a value, as shown below.

```powershell
ChzzkClipDownloader clip_uid or url --temp
```

## Directory Specification
You can specify directories in several ways as follows.

```powershell
ChzzkClipDownloader clip_uid or url --temp temp
```

Specifies the `temp` directory under the current directory where the executable is located as the temporary directory. If the directory does not exist, it will be created.

```powershell
ChzzkClipDownloader clip_uid or url --work \Users\Username\Documents\chzzk_work
```

Specifies the `\Users\Username\Documents\chzzk_work` directory on current drive as the working directory. If the directory does not exist, it will be created.

```powershell
ChzzkClipDownloader clip_uid or url --work C:\Users\Username\Documents\chzzk_work
```

Of course, you can specify the drive (e.g. `C:`) directly as shown above.

```powershell
ChzzkClipDownloader clip_uid or url --out \\192.168.0.1\chzzk\out
```

Specifies the `\\192.168.0.1\chzzk\out` directory on a network storage based on a UNC path as the output directory. If the directory does not exist, it will be created.

When saving files to network storage, you may need to enter a username and password to connect to the network storage. This information can be specified as follows.

```powershell
ChzzkClipDownloader clip_uid or url --work-user username --work-pass password
ChzzkClipDownloader clip_uid or url --out-user username --out-pass password
ChzzkClipDownloader clip_uid or url --temp-user username --temp-pass password
```

## Setting how to save when the target file already exists
By default, when a file with the same name already exists, the file is saved with `(n)` appended to its name. However, you can use the following command to overwrite the file or skip download itself instead.

```powershell
ChzzkClipDownloader clip_uid or url --exist overwrite
ChzzkClipDownloader clip_uid or url --exist skip
```

To reset this option to its default value, use `--exist` without specifying a value, as shown below.

```powershell
ChzzkClipDownloader clip_uid or url --exist
```

## Setting max download speed to control network bandwidth
Use the following command when you need to limit the download speed to control network bandwidth. `0` means unrestricted. You can append `K`, `M` or `G`. (`1K`=`1024`, `1M`=`1024K`, `1G`=`1024M`)

```powershell
ChzzkClipDownloader clip_uid or url --limit 10M
```

To reset this option to its default value, use `--limit` without specifying a value, as shown below.

```powershell
ChzzkClipDownloader clip_uid or url --limit
```

## Setting the threshold for stopping downloads when disk space is low
By default, downloads stop when the free space in the output directory and the temporary directory drops to 5% or less. To set a different free-space threshold, use the following command. The threshold can be specified as an absolute size or as a percentage (%), and the valid range is 1% to 50% of the total disk capacity.

```powershell
ChzzkClipDownloader clip_uid or url --threshold 20%
ChzzkClipDownloader clip_uid or url --threshold 1GB
ChzzkClipDownloader clip_uid or url --threshold 100M
ChzzkClipDownloader clip_uid or url --threshold 800MiB
```

When specifying the threshold as an absolute size, you can use SI units (KB, MB, GB...) or IEC units (KiB, MiB, GiB...). You may also specify prefixes only (K, Ki, M, Mi, G, Gi...). Of course, you can also specify the value in bytes without any unit.

To disable the feature that stops downloads based on free disk space, use the following command.

```powershell
ChzzkClipDownloader clip_uid or url --threshold -
```

To reset this option to its default value, use `--threshold` without specifying a value, as shown below.

```powershell
ChzzkClipDownloader clip_uid or url --threshold
```

## Setting Download Method
A lightweight download module was included as an alternative. To try out the alternative module, use the following command.

```powershell
ChzzkClipDownloader clip_uid or url --download alter
```

## Setting Action When Saving Settings
All options are automatically saved to the configuration file by default.

However, by specifying an option after the `--settings` parameter, you can control whether to save the settings or view the current settings.

```powershell
ChzzkClipDownloader clip_uid or url --settings skip
```

- `default` – Saves the selected options to the configuration file and proceeds with the downloads.
- `skip` – Applies the selected options only to the current session without saving, and then proceeds with the downloads.
- `update` – Saves the selected options to the configuration file, displays the updated settings, and then quits.
- `show` – Ignores all selected options, displays the existing settings, and then quits.
- `quit` – Saves the selected options to the configuration file and then quits.

The following information is managed separately and is always saved regardless of the `--settings` parameter:

- NAVER ID authentication key obtained from the Chzzk cookie (`NID_AUT`)
- NAVER ID session key obtained from the Chzzk cookie (`NID_SES`)

## Plugins
Chzzk Clip Downloader provides additional features tailored to the user's personal preferences and environment through plugins.

### Notification Plugins
By registering a notification plugin, you can easily monitor the operational status of Chzzk Clip Downloader through an external solution. The following notification plugin is provided by default:

- `pn_slack` - Slack notification plugin
- `pn_telegram` - Telegram notification plugin

You can register a notification plugin using `--pnpath` parameter as shown below. Since only one plugin can be active at a time, if multiple registrations are made, only the last one will be active. After the plugin is registered, it applies to all future runs of Chzzk Clip Downloader.

```powershell
ChzzkClipDownloader clip_uid or url --pnpath=pn_...
```

You can specify the language for the notification messages using `--pnlanguage` parameter as shown below.

```powershell
ChzzkClipDownloader clip_uid or url --pnpath=pn_... --pnlanguage=ko-KR
```

If the notification plugin supports Markdown or HTML formats, you can specify the text format of the notification messages using `--pntexttype` parameter as shown below.

```powershell
ChzzkClipDownloader clip_uid or url --pnpath=pn_... --pntexttype=html
```

You can also specify custom plugins as notification plugins. If additional parameters need to be passed to the plugin, use `--pnparams` parameter. In this case, `%M` should be used to indicate where the message should be inserted.

```powershell
ChzzkClipDownloader clip_uid or url --pnpath=userpn_... --pnparams="--user --message %M"
```

To unregister a notification plugin, just use `--pnpath` without specifying a plugin like below.

```powershell
ChzzkClipDownloader clip_uid or url --pnpath
```

## Resetting All Configurations
Over time, you may find that you've mixed things up and want to reset your settings. To reset all configurations, use the following command.

```powershell
ChzzkClipDownloader --reset
```

This will reset the following information.

- NAVER ID authentication key obtained from the Chzzk cookie (`NID_AUT`)
- NAVER ID session key obtained from the Chzzk cookie (`NID_SES`)
- Settings for Saving thumbnail image
- Settings for displaying download details
- Settings for output and temporary directories

## Displaying Version Information
You can check the version information by using the following command.

```powershell
ChzzkClipDownloader --version
```

## Getting help
You can use the following command to get simple parameter help.

```powershell
ChzzkClipDownloader -h
ChzzkClipDownloader --help
```

## Parameter precedence
Except `--reset`, `-h` and `--version`, the parameters can be used in any order as shown below. However, multiple copies of the same parameter cannot be assigned.

```powershell
ChzzkClipDownloader C46IcpG11p --out out
```

The `-h` and `--version` parameters are processed only with the first one used, and then terminated immediately afterward. Therefore, the following command will output only the version information.

```powershell
ChzzkClipDownloader --version -h
```

The `--reset` parameter resets the settings, ignoring any previously set values, then exits. Therefore, the clip UID will be ignored in the following command.

```powershell
ChzzkClipDownloader C46IcpG11p --reset
```

## Recommended Initial Settings
The following settings are recommeneded for the first use. The following command will set working directory (`--work`), output directory (`--out`), temporary directory (`--temp`) at once to making it easy to organize the downloaded clip files.

```powershell
ChzzkClipDownloader clip_uid or url --work work --out out --temp temp
```

## Controlling Externally Using JSON-RPC
Please read `how_to_control_chzzk_clip_downloader.en-US.pdf` for detailed information.

## Contact Us
If you have any questions, bug reports, or improvement requests regarding the Chzzk Downloader Suite, please submit them through [GitHub](https://github.com/Choonholic/ChzzkDownloader/)‘s [Issues](https://github.com/Choonholic/ChzzkDownloader/issues/new) feature. We can respond to all languages; however, the languages we directly support are Korean, English, Japanese, and Chinese. For other languages, responses may not be fully accurate due to the use of machine translation.
