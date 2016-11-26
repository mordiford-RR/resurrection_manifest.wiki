# mordiford-RR v5.7.4

こっちも日本語で書いていくぞ

![](https://avatars1.githubusercontent.com/u/4931972?v=3&s=200)

- **UNOFFICIALです**
- **OTA配信テスト実施中**
    - 新しいビルドができたらお知らせ
        - `設定 -> 高度な設定 -> アップデート` から更新の確認を有効化してください
- `android-6.0.1_r74`
    - セキュリティパッチレベル: `2016-11-05` (最新)
- UBERTCによる最適化
    - つよい。
    - `gcc version 4.9.4 20160401 (UBERTC-4.9.4)`
- 本家 [KernelAdiutor](https://github.com/Grarak/KernelAdiutor) の代わりに **[KernelAdiutor-Mod](https://github.com/yoinx/kernel_adiutor)** を使用しています。
    - おかげで旧UIのままです
- 削ぎ落とされた無駄のないmanifest (以下に挙げる一部のアプリが含まれていません)
    - apps/
        - AudioFX
            - ViPER4Android派なので
                - [Material版](http://forum.xda-developers.com/android/software/app-material-viper4android-2-3-4-0u-t3190352) 愛用してます。
                - 効果実感するほど高い耳持ってないけど。
        - Browser
            - 今時標準ブラウザなんて使わないでしょう？
            - なお一部機種には代わりにCyanogen Browser (`gello`) が入ってます
        - Calendar
            - Googleカレンダーとか使うでしょどうせ
        - Eleven
            - お好みの音楽プレイヤーあるでしょ皆さん
            - わたしは [Shuttle+](https://play.google.com/store/apps/details?id=com.simplecity.amp_pro)
        - FMRadio
            - そもそも使えない
        - TvSettings
            - そもそも(ry
        - TvProvider
            - (ry
    - screensavers/
        - 使ってる人居るのこれ？
            - PhotoTables
            - WebView
    - wallpapers/
        - サードパーティ製アプリによるライブ壁紙自体の需要はあったので機能としては残されてます
            - 以下のサンプル的な奴らはオサラバ
                - Galaxy4
                - HoloSpiral
                - NoiseField
                - PhaseBeam

## 更新履歴

- RR本体の主な更新
    - [https://github.com/ResurrectionRemix/android_vendor_resurrection/blob/marshmallow/CHANGELOG.mkdn](https://github.com/ResurrectionRemix/android_vendor_resurrection/blob/marshmallow/CHANGELOG.mkdn)
- 各端末固有の更新
    - [https://github.com/mordiford](https://github.com/mordiford) からお使いの端末のリポジトリのコミットログ見てください

## インストール方法

### 初回のクリーンインストール、所謂 Clean Flash

1. ファームウェアを推奨されているバージョンに揃える
    - ここ合ってないとインストールできないこと多いです
2. 最新のTWRPを焼く
    - [https://twrp.me/Devices/](https://twrp.me/Devices/) から見つけるかxdaとかで探しましょう
3. 必要に応じてバックアップを取る
    - もしものための。
4. `/system`, `/data`, `/cache`, `Dalvik/ART Cache` を Wipe する
    - 内部ストレージとmicroSD以外がまっさらになります
5. ROMを焼く
6. GAppsを焼く
    - 個人的にはOpenGAppsのnanoかpicoあたりが推奨
7. その他を焼く
    - カスタムカーネルなりXposedなりSuperSUなり
8. 再起動
    - 正常に起動できなかったらつらい
9. Enjoy.

### 更新時の上書きインストール、所謂 Dirty Flash

1. 必要に応じてバックアップを取る
    - もしものための。
2. ROMを焼く
3. GAppsを焼く
    - アップデート時はいるとかいらないとか言われるけどわたしは焼く派
    - 個人的にはOpenGAppsのnanoかpicoあたりが推奨
4. その他を焼く
    - カスタムカーネルなりXposedなりSuperSUなり
5. `Dalvik/ART Cache` を Wipe する
    - だいじ
6. 再起動
    - 正常に起動できなかったらつらい
7. Enjoy.

## ダウンロード

### OnePlus 3 (`oneplus3`)

- [Google Drive](https://drive.google.com/drive/folders/0ByoQOmqDxjD7bXlOX0NSU1VaMVU)
    - kazari-op3-kernel とかあります
    - **OpenGAppsとの組み合わせだと初回起動時にセットアップウィザードがコケるので、一旦GApps無しで初回起動を済ませてからTWRPでGApps焼いてください**
    - **11/10以降**のビルドはOOS **3.2.6**以上のFWを導入済の端末でのみ使用可能です。3.2.4以前では指紋認証が利用不可能です。
        - **手元で起動したりしなかったりするので安定性が欲しい人は11/6に残ってください**

### OnePlus 2 (`oneplus2`)

- [Google Drive](https://drive.google.com/drive/folders/0ByoQOmqDxjD7N3Rocm9DeGRkTkU)
    - saki-op2-kernel あります
    - 手放しました

### Samsung Galaxy Tab Pro 8.4 (`mondrianwifi`)

- [Google Drive](https://drive.google.com/drive/folders/0ByoQOmqDxjD7RmxxRkc2YnJZRnM) ![](https://img.shields.io/badge/Status-Tested-brightgreen.svg?style=flat-square)
    - 手放しました

### Xiaomi Mi 5 (`gemini`)

- [Google Drive](https://drive.google.com/drive/folders/0ByoQOmqDxjD7cVEyVThjS3RrVzg)
    - nanami-mi5-kernelあります

### Xiaomi Mi 4c/Mi 4S (`libra`/`aqua`)

- [Google Drive](https://drive.google.com/drive/folders/0ByoQOmqDxjD7ZXI0dVpnd1hjOEU)

### Nubia Z9 Max (`nx512j`)

- [Google Drive](https://drive.google.com/drive/folders/0ByoQOmqDxjD7LXNsZzFrVUJOUFU)

### Samsung GALAXY J (`sc02f`)

- [Google Drive](https://drive.google.com/drive/folders/0ByoQOmqDxjD7VUwxZ0ZzNnJEZzQ)

### HTC One M9 Sprint (`himawhl`)

- [Google Drive](https://drive.google.com/drive/folders/0ByoQOmqDxjD7RG14b1hRd0JISDQ)

## サポート

- 自己責任の下で使用すること、一切の保証はしない
    - 持ってない機種向けが大半なので
- 修正対応は場合による
- 不具合はgistかpastebinあたりにログ貼ってきて
- 動作報告ください
- 基本Twitterのみ、メールは返信遅め
- 機能追加はやる気次第で

## サンクス（敬称略）

### ソースコード

- [Resurrection Remix](https://github.com/ResurrectionRemix)
- [CyanogenMod](https://github.com/CyanogenMod)
- [KernelAdiutor-Mod](https://github.com/yoinx/kernel_adiutor)
- [UBER ToolChain](https://bitbucket.org/UBERTC/)
- 以上に対する貢献者と各デバイス向けリポジトリの貢献者各位

### 機材提供

- ahiru / [@Na0ki](https://github.com/Na0ki)
- SHIMADA Hirofumi / [@dejiko](https://github.com/dejiko)
- [さくらインターネット](https://www.sakura.ad.jp/)

## Author

### lindwurm / ほた

- Web: https://maud.io
- Twitter: https://twitter.com/lindwurm
    - たぶん窓口。日本語でおｋ
- GitHub: https://github.com/lindwurm
    - org: https://github.com/mordiford
        - こっちがAndroid方面の拠点
- xda: http://forum.xda-developers.com/member.php?u=6024671
    - 頻度低め
- 寄付: GitHubのプロフィールに書いてるメールアドレス宛にAmazonギフト券とか頂けると今後も活動を継続していく支えになります