# document
Youginについて記述する

# プロジェクト構成
[Engineフォルダー](https://github.com/heller77/Yougine/tree/master/Engine)以下にvisualstudioの複数のプロジェクトがあります。

| プロジェクトの名前       |   説明  | 
| ------------------- | --- | 
| Core                | エンジンで使うソースコードが入ってる(main.cpp無し)プロジェクト   | 
| CoreExeBuildProject | エンジンを起動するmain.cppのあるプロジェクト    | 
| GameBuildProject    | ゲームエンジンがビルドするゲームを起動するmain.cppのあるプロジェクト    | 
| TestProject         | テストコード用のプロジェクト    | 

# Coreプロジェクトについて
前章で書いた通り、Coreプロジェクトは主にエンジンで使うソースコードが入っている。

| フォルダ名       |   説明  | 
| ------------------- | --- | 
|Resource|リソース用|
|lib|サードパーティーライブラリ用|
|src|私たちが書いたソースコード|

*直下で入ってるファイルもある。

詳しいソースコードの内容は[[別ページ|Coreフォルダにあるソースコードについて]]に
