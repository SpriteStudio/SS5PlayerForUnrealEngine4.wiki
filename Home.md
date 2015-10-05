==============================================================================

# SS5Player for Unreal Engine 4 v1.0.4
  Copyright(C) Web Technology Corp. All rights reserved.

==============================================================================
## 概要

OPTPiX SpriteStudio 5 で制作したアニメーションデータを Unreal Engine 4 上で再生するためのプログラムです。  
プラグイン形式で提供しています。

## <a name="supported_ue4_version">対応している Unreal Engine 4 のバージョン

- ビルド済みプラグインは、Windows/Mac版に対応しています。
- プラグイン、ソースコードの対応バージョンについては[README](https://github.com/SpriteStudio/SS5PlayerForUnrealEngine4/blob/master/README.md)を確認してください。
- 以前のバージョンに対応したプレイヤーについてはGitHubの過去Tagから取得してください。

## （重要）SpriteStudio5.5の対応について
SpriteStudio5.5では機能追加に伴いアニメーションファイルのフォーマットが変更（新機能分の情報が追加）となります。  
  
SS5Player for Unreal Engine 4 v1.0.2では新機能エフェクト機能を使用したアニメーションを使用した場合に、ワーニングの表示を行い、NULLパーツへ変換し出力する事で互換性を維持します。  
事故を防ぐためにもをSS5Player for Unreal Engine 4 v1.0.2へ更新していただきますようにお願いいたします。
  
SpriteStudio5.5の新機能に対応したSS5Player for Unreal Engine 4を v1.1.0として作成する予定です。
インポートしたアニメーションデータの互換性を保った状態でバーションアップできる形で考えておりますが、互換性が保てない場合アニメーションの再インポートが必要となる可能性があります。  
プロジェクトの都合などで再インポートができない場合はを継続してSS5Player for Unreal Engine 4 v1.0.2を使用する事を検討していただく必要がある事をあらかじめご了承ください。  

## <a name="tutorial">チュートリアル

導入手順から、基本的な使い方、Blueprintとコンポーネントのリファレンスまで一通りの情報が下記のリンク先に詳しく書かれています。  

<a href="http://historia.co.jp/spritestudio" target="_blank">ヒストリア様のSpriteStudio記事  </a>  
<a href="http://historia.co.jp/archives/tag/spritestudio" target="_blank">SpriteStudioの記事一覧  </a>

※こちらを一通り見れば後述のプラグインの準備、インポート、使い方については特に読む必要はありません。  
※<a href="http://historia.co.jp/" target="_blank">ヒストリア様</a>は本プラグインの開発を担当してくださっています。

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

 - 使えない機能があります。  
   アルファブレンドはMIXのみ、カラーブレンドは乗算のみ有効です。また Z座標、当たり半径は反映されません。  
   [対応している機能の一覧表](https://docs.google.com/spreadsheets/d/1mdBaMO6QUVNh6cpvN7WeA5BDknqBgtwkl2QUUFTEuEE/)

## <a name="inquiry">お問い合わせ

### <a href="https://github.com/SpriteStudio/SS5PlayerForUnrealEngine4/issues?labels=question%2CUnrealEngine4" target="_blank">投稿する前にこちらのFAQをご確認ください。</a>
- (重要)投稿した内容について  
投稿した内容は全て一版に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
各プレイヤー、各ツールにはそれぞれのIssueへ投稿してください。

- 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちら](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。

### <a name="report_issue_bug">不具合を報告する
1. <a href="https://github.com/SpriteStudio/SS5PlayerForUnrealEngine4/issues?labels=bug%2CUnrealEngine4&state=open" target="_blank">こちら</a>で既に同じ内容の不具合が無いかご確認ください。  

1. 同じ内容の報告があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の報告がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 先頭にプレイヤーのバージョン番号をvX.X.Xとつけて概要を Title に記入し、
 - 詳細を Leave a comment に記入します。
  - 同じ欄に、ご利用の SS5Player のバージョンを記載
  - 同じ欄に、ご利用の UnrealEngine のバージョンを記載
 - [Submit new issue] を押して完了です。

1. 再現データの添付が必要な場合
 - メール添付にて送付してください。
 - 宛て先はウェブテクノロジの専用アドレス `github-spritestudio@webtech.co.jp` になります。
 - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[SS5PlayerForUE4]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>
 - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
 - **※重要なデータを含んでいる場合は、添付ファイルを暗号化し、パスワードは別途お知らせください。**

### <a name="report_issue_question">質問を投稿する
1. <a href="https://github.com/SpriteStudio/SS5PlayerForUnrealEngine4/issues?labels=question%2CUnrealEngine4" target="_blank">こちら</a>で既に同じ内容の質問が無いかご確認ください。  

1. 同じ内容の質問があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の質問がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 先頭にプレイヤーのバージョン番号をvX.X.Xとつけて概要を Title に記入し、
 - 詳細を Leave a comment に記入して、
 - [Submit new issue] を押して完了です。

### <a name="report_issue_request">要望を投稿する
1. <a href="https://github.com/SpriteStudio/SS5PlayerForUnrealEngine4/issues?labels=request%2CUnrealEngine4" target="_blank">こちら</a>で既に同じ内容の要望が無いかご確認ください。  

1. 同じ内容の要望があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の要望がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 先頭にプレイヤーのバージョン番号をvX.X.Xとつけて概要を Title に記入し、
 - 詳細を Leave a comment に記入して、
 - [Submit new issue] を押して完了です。

==============================================================================

株式会社ウェブテクノロジ  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

==============================================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。