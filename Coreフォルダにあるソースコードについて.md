# Coreフォルダにあるソースコードについて
今の所ライブラリのソースコードは主にCoreフォルダー以下のsrc/yougineフォルダにあります。


# ファイルの概要

|フォルダ名|フォルダにあるソースコードについて|
| ------------------- | --- | 
|BuildScript|ゲームエンジンで作ったゲームをビルドするときに走るコード|
|Editor|ゲームエンジンのUI周り|
|Projects|プロジェクトの初期化やパスなどを管理|
|SceneFiles|シーンファイルの生成と読み込み|
|component_factory|コンポーネントの生成を管理|
|components|コンポーネントを実装|
|managers|マネージャーを実装|
|utilitys|汎用的に使うクラスを実装|

なお直下に以下のファイルもあり。
```
GameObject.cpp
GameObject.h
InputManager.cpp
InputManager.h
Layer.cpp
Layer.h
Scene.cpp
Scene.h
SceneExport_tamesiMain.cpp
SceneLoader_testMain.cpp
```

# フォルダごとの詳細

## BuildScriptフォルダ
ビルドする時のコマンドをc++側から叩いてる部分。(ビルドする前にシーンファイルのエクスポートしてる)

## Editorフォルダ
前述した通りエンジンのUI周りを実装している部分。

[[Editorフォルダ詳細|Editorフォルダについて]]

