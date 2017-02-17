==============================================================================

# SS5Player for Unreal Engine 4 v1.2.5
  Copyright(C) Web Technology Corp. All rights reserved.

==============================================================================
## 概要

OPTPiX SpriteStudio 5 で制作したアニメーションデータを Unreal Engine 4 上で再生するためのプログラムです。  
プラグイン形式で提供しています。

## <a name="supported_ue4_version">対応している Unreal Engine 4 のバージョン

- ビルド済みプラグインは、Windows版に対応しています。（UE4.15より、Mac版はソースコードのみの提供となりました）
- プラグイン、ソースコードの対応バージョンについては[README](https://github.com/SpriteStudio/SS5PlayerForUnrealEngine4/blob/master/README.md)を確認してください。
- 以前のバージョンに対応したプレイヤーについてはGitHubの過去Tagから取得してください。

## （重要）SpriteStudio5.7の対応について  
SpriteStudio5.7ではエフェクト機能に再現性の向上や要望の対応のため大幅な変更を行いました。  
これによりSpriteStudio5.6.1で作成したエフェクトの挙動がSpriteStudio5.7では変化します。  
SS5Player for Unreal Engine 4 v1.2.0ではSpriteStudio5.7のエフェクト機能に対応しています。  
プレイヤーのアップデートを行う場合はSpriteStudio5.7にてエフェクトの挙動を確認、調整してください。  
SpriteStudio5.6.1のエフェクト機能を使用する場合、プレイヤーのアップデートを行わない事を検討してください。  
  
[新機能についてはヒストリア様のv1.2.0紹介記事を参照してください。](http://historia.co.jp/archives/5109)  
  
SS5Player for Unreal Engine 4 v1.1.xからアップデートを行う場合、エフェクト機能を使用しているアニメーションデータは再インポートが必要です。  
[再インポートの方法はこちら](https://github.com/SpriteStudio/SS5PlayerForUnrealEngine4/issues/7)を参照してください。  
  
## <a name="tutorial">チュートリアル

導入手順から、基本的な使い方、Blueprintとコンポーネントのリファレンスまで一通りの情報が下記のリンク先に詳しく書かれています。  

<a href="http://historia.co.jp/spritestudio" target="_blank">ヒストリア様のSpriteStudio記事  </a>  
<a href="http://historia.co.jp/archives/tag/spritestudio" target="_blank">SpriteStudioの記事一覧  </a>

※こちらを一通り見れば後述のプラグインの準備、インポート、使い方については特に読む必要はありません。  
※<a href="http://historia.co.jp/" target="_blank">ヒストリア様</a>は本プラグインの開発を担当してくださっています。
  
既存プロジェクトのSS5PlayerForUE4の更新方法は[こちらを参照してください。](https://github.com/SpriteStudio/SS5PlayerForUnrealEngine4/issues/17)    
  
## <a name="ready">プラグインの準備

- シェーダファイルをエンジンのインストールフォルダにコピーします。  
  SsPlayerExamples\Plugins\SpriteStudio5\Shaders\に含まれる「SsOffScreenShader.usf」をエンジンのシェーダーフォルダ（例：Unreal Engine 4\Epic Games\バージョン番号\Engine\Shaders\）にコピーします。

### <a name="download">取得する

[本プレイヤー](https://github.com/SpriteStudio/SS5PlayerForUnrealEngine4)のリポジトリをFork、Clone、またはzip形式でダウンロードし、ローカルにコピーしてください。  
再生に必要なファイルはすべて `Players/Unreal Engine 4` 内にまとまっています。  
続けて[下記の手順](#how_to_install)に従いプラグインをインストールします。

不具合修正や、新規に実装された機能はまずdevelopブランチにコミットされます。  
最新版が必要な場合はdevelopブランチをチェックアウトしてください。

### <a name="how_to_install">インストールする

はじめに下記の手順でUnrealEngineにプラグインをインストールしておきます。

1. プロジェクトフォルダ（.uprojectファイルが存在するフォルダ）のPluginsフォルダ以下に、
SpriteStudio5フォルダをコピーします。

2. プロジェクトを開き、UnrealEngine4の下記のメニューからPluginsウィンドウを開きます。
  Window -> Plugins

3. Pluginsウィンドウの左側のリストから、Installed -> SpriteStudio5 を選択します。

4. OPTPiX SpriteStudio5 Player for UE4 の「Enabled」チェックボックスをONにします。

### <a name="for_mac">Macで使用する場合

C++プロジェクトの場合は、特に追加の手順は必要ありません。
Pluginsフォルダにコピー後に、通常の手順でビルドして下さい。

BPプロジェクトの場合、予めC++プロジェクトに変換しておく必要があります。

C++プロジェクトに変換するには、プロジェクトに空のコードを追加して下さい。
https://docs.unrealengine.com/latest/JPN/Programming/Development/ManagingGameCode/index.html





### <a name="for_ue4_5_4_6">UE4.5、UE4.6で使用する場合

このプラグインは UE4.4/4.5/4.6/4.7に対応しています。
但し、UE4.5/4.6で全機能を使用するためには、エンジンコードを修正する必要があります。
詳細は SsVersion.h をご確認下さい。

  - １．プロジェクトフォルダ（.uprojectファイルが存在するフォルダ）のPluginsフォルダ以下に、
SpriteStudio5フォルダをコピーします。

  - ２．GitHubから取得したエンジンコードから、下記のフォルダ以下を取得します。
(https://github.com/EpicGames/UnrealEngine)
  UnrealEngine\Engine\Source\ThredParty\FBX
  UnrealEngine\Engine\Source\ThredParty\ForsythTriOO
  UnrealEngine\Engine\Source\ThredParty\HACD
  UnrealEngine\Engine\Source\ThredParty\nvTriStrip
  UnrealEngine\Engine\Source\ThredParty\Windows\DX9

  - ３．先ほど取得したフォルダ以下の全ファイルを、エンジンのインストールフォルダの同階層にコピーします。
(デフォルトでは C:\Program Files\Unreal Engine\[VERSION]\Engine\Source\ThirdParty)

  - ４．SsVersion.h を開いて、使用するエンジンバージョンに応じて#defineをコメントアウトします。
デフォルトでは UE4.7 用の設定になっています。

  - ５．通常のUE4のビルド手順い沿ってビルドして下さい。

## <a name="how_to_use">使い方

### <a name="how_to_importsettings">インポート設定を確認する  

編集＞エディタの環境設定でインポート時の挙動を設定する事ができます。  

### <a name="how_to_import">アニメーションをインポートする

アニメーションはsspjファイル単位でインポートします。

 - sspjファイルをContentBrowserにドラッグ＆ドロップして下さい。
 - sspjアセットと、必要なテクスチャがロードされます。
 - sspjアセットをダブルクリックすると、ビューアが起動し、内容を確認出来ます。

### <a name="how_to_play">アニメーションを再生する

#### Actorから利用する
 - Actorを継承したBluePrintを作成し、Componentに「SsPlayer」を追加します。
 - 追加したSsPlayerの「SsAsset」プロパティに、インポートしたsspjアセットをセットします。
 - 具体的なBluePrintからの使用方法については、サンプルプロジェクトを参照して下さい。

#### HUDに利用する
 - SsHUDを継承したBluePrintを作成し、GameModeのHUDに登録します。
 - Actorと同様、SsPlayerコンポーネントを追加し、「bDrawMesh」プロパティをオフにします。
 - 具体的なBluePrintからの使用方法については、サンプルプロジェクトを参照して下さい。

### <a name="sample_program">サンプルプログラム

- `samples\Unreal Engine 4`にアタッチ、コールバック、テクスチャ差し替え、HUD等のサンプルプロジェクトが入っていますので参考にしてください。

## <a name="notice">ご注意

- <a name="warning_about_data">アニメーションデータ作成時の注意点

 - Ver.4 互換をOFFにしてください。  
   アニメーションの"プロジェクトの設定"->"互換性"にあるVer.4互換に関連する項目はすべてチェックを外した状態でアニメーションを作成してください。  
   いずれかにチェックが付いている場合、OPTPiX SpriteStudio 5 上と描画結果が異なることになります。

 - 制限について  
   [こちらのページを参照してください。■TIPS/制限事項](http://historia.co.jp/spritestudio/9)

## <a name="inquiry">お問い合わせ

### <a href="https://github.com/SpriteStudio/SS5PlayerForUnrealEngine4/issues" target="_blank">まずこちらのリンクからIssuesページを開き過去に投稿されたFAQをご確認ください。</a>
<a href="https://github.com/SpriteStudio/SS5PlayerForUnrealEngine4/labels/question" target="_blank">Issuesページの質問だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SS5PlayerForUnrealEngine4/labels/bug" target="_blank">Issuesページの不具合だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SS5PlayerForUnrealEngine4/labels/request" target="_blank">Issuesページの要望だけ表示する場合はこちら</a>  
同じ内容の質問があった場合、何か追加情報がある場合はコメントに書いて下さい。  

### 質問、不具合、要望を投稿する方法
- **投稿前に必ずお読みください**  
  - (重要)投稿した内容について  
投稿した内容は全て一般に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
  - 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちらのGitHubチュートリアル](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。
  - 別のプレイヤー、別のツールの質問は<a href="http://www.webtech.co.jp/help/ja/spritestudio/inquiries/" target="_blank">それぞれのページ</a>へ投稿してください。

- 投稿する  
Title欄に先頭にバージョン番号をvX.X.Xとつけて概要を記入し、Leave a comment に詳細を記入します。  
[Submit new issue] ボタンを押して完了です。後ほど担当者が確認しコメントいたします。  
  - <a href="https://github.com/SpriteStudio/SS5PlayerForUnrealEngine4/issues/" target="_blank">こちらのリンクからIssuesページを開き</a>緑の[New Issue]ボタンを押すと投稿フォームが開きます。  
![New Issueボタン](https://raw.githubusercontent.com/wiki/SpriteStudio/SpriteStudio5-SDK/image/newissue.png)

- 再現データの添付が必要な場合  
  - ウェブテクノロジの専用メールアドレス `github-spritestudio@webtech.co.jp` に添付して送付してください。  
 - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[SS5PlayerForUnrealEngine4]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>  
 - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
 - **※重要なデータを含んでいる場合は、.zip を暗号化し、パスワードは別途お知らせください。**

==============================================================================

株式会社ウェブテクノロジ  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

==============================================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。