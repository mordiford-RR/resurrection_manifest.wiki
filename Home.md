# mordiford-RR v5.8.0

**Marshmallowな v5.7.4 は [こっち](https://github.com/mordiford-RR/resurrection_manifest/wiki/marshmallow)**

![](https://avatars1.githubusercontent.com/u/4931972?v=3&s=200)

- **UNOFFICIALです**
- **OTA配信テスト実施中**
    - 新しいビルドができたらお知らせ
        - `設定 -> 高度な設定 -> アップデート` から更新の確認を有効化してください
- `android-7.1.0_r7`
    - セキュリティパッチレベル: `2016-11-05` (最新)
- 一部機種: kernelのみUBERTCによる最適化
    - `gcc version 4.9.4 20160401 (UBERTC-4.9.4)`
- 以下に挙げる一部のアプリが含まれていません
    - apps/
        - Calendar
            - Googleカレンダーとか使うでしょどうせ
        - Eleven
            - お好みの音楽プレイヤーあるでしょ皆さん
            - わたしは [Shuttle+](https://play.google.com/store/apps/details?id=com.simplecity.amp_pro)
- 本家RRよりも日本語訳の進行度が高い

## 更新履歴

- RR本体の主な更新
    - [https://github.com/ResurrectionRemix/android_vendor_resurrection/blob/nougat/CHANGELOG.mkdn](https://github.com/ResurrectionRemix/android_vendor_resurrection/blob/nougat/CHANGELOG.mkdn)
- 各端末固有の更新
    - お使いの端末のリポジトリのコミットログ見てください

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
    - カスタムカーネルなりSuperSUなり[Koruri-Installer](https://drive.google.com/open?id=0ByoQOmqDxjD7djJybkt3LWxhSE0)なり
8. 再起動
    - 正常に起動できなかったらつらい
9. Enjoy.

### 更新時の上書きインストール、所謂 Dirty Flash

1. 必要に応じてバックアップを取る
    - もしものための。
2. ROMを焼く
3. GAppsを焼く
    - アップデート時はいるとかいらないとか言われるけどわたしは焼く派
4. その他を焼く
    - カスタムカーネルなりSuperSUなりKoruri-Installerなり
5. `Dalvik/ART Cache` を Wipe する
    - だいじ
6. 再起動
    - 正常に起動できなかったらつらい
7. Enjoy.

## ダウンロード

- [Devices](https://github.com/mordiford-RR/resurrection_manifest/wiki/Devices) を参照のこと。
- 追加・廃止はリリースごとにTwitterでの需要を見て判断します。
- 廃止はアナウンスしたあとでも必要があれば覆せるので要望と動作報告は投げて欲しいです
    - Google Driveでダウンロード数見れないのでユーザ数把握してません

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
- [UBER ToolChain](https://bitbucket.org/UBERTC/)
- 以上に対する貢献者と各デバイス向けリポジトリの貢献者各位

### 機材提供

- SHIMADA Hirofumi / [@dejiko](https://github.com/dejiko)
- [さくらインターネット](https://www.sakura.ad.jp/)

### 翻訳協力

- [ResurrectionRemix - Crowdin](https://crowdin.com/project/resurrectionremix/ja)
    - @a1ces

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