# 概要

vscodeとAnacondaを用いた開発を行う際の設定方法を以下に記す。  
できるようになることは以下の通りである。

- 仮想環境でのビルドが可能になる。
- `Ctrl + b` でプロジェクトのビルドができるようになる。
- 仮想環境に対するライブラリ参照などのパスが通り、参照が容易になる。

# 設定手順

ルートディレクトリに対し、以下の構成でフォルダおよびファイルを生成する。

```
- .vscode
    - settings.json
    - tasks.json
```

## `settings.json`の編集

`settings.json`に以下の内容を記載する。  

```json
{
	// 拡張機能のロード時にターミナルでPython環境をアクティブにする。
	"python.terminal.activateEnvInCurrentTerminal": true,
	// 仮想環境のパス。作成した Anaconda仮想環境を指定する。
	"python.venvPath": "${Anacondaの仮想環境ディレクトリへのパス}",
	// Pythonコマンドのパス。作成した Anaconda仮想環境配下の python.exe を指定する。
	"python.pythonPath": "${Anacondaの仮想環境におけるpython.exeパス}",
	// condaコマンドのパス。[Anacondaインストール先]/condabin/conda.bat を指定する。
	"python.condaPath": "C:/ProgramData/Anaconda3/condabin/conda.bat",
}
```

おそらくではあるが、各仮想環境へのパスは以下の例に似ると思われる。(デフォルトインストールの場合)  
参考までに。

- `${Anacondaの仮想環境ディレクトリへのパス}` => `C:/Users/${ユーザ名}/Anaconda3/envs/${仮想環境名}`
- `${Anacondaの仮想環境におけるpython.exeパス}` => `C:/Users/${ユーザ名}/Anaconda3/envs/${仮想環境名}/python.exe`

## `tasks.json`の編集

`tasks.json`に以下の内容を記載する。

```json
{
	// See https://go.microsoft.com/fwlink/?LinkId=733558
	// for the documentation about the tasks.json format
	"version": "2.0.0",
	"tasks": [{
		"label": "build",
		"type": "shell",
		"command": "C:/Users/Sora Yamaguchi/Anaconda3/envs/solt/python.exe",
		"args": [
			"${file}"
		],
		"problemMatcher": [],
		"group": {
			"kind": "build",
			"isDefault": true
		}
	}]
}
```

## 動作確認

- 以上の設定が終わったら、一度vscodeを閉じてから再度開きなおす。  
- `Ctrl + b`でプロジェクトのビルドをして出力されるのを確認する。
- 外部のライブラリをimportして、参照できることを確認する。

問題がなければ成功である。





