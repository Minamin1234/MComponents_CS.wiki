# class `MCommand`

## クラス - Class
```cs
public class MCommand
```
## 概要 - About
前回開発したPythonモジュールクラス`Compy.py`から .NET Framework C#用に改造したクラスです．<br>
コマンドアプリケーション上でコマンドによる振る舞いを提供する為のクラスモジュール本体．<br>
基底クラスからの継承でユーザ定義のコマンドと機能の実装も可能．<br>
具体的には，コンソールからコマンド入力を受け取り，コマンドの解釈，対象モジュール・命令キーワード・引数を読み取る．<br>
そして，その対象モジュールにコマンドを実行させる．

## クラス変数 - Class Variables
```cs
public string Version = "v1.0";
protected List<MModule> Modules = new List<MModule>();
protected List<string> DefaultCommands = new List<string>();
protected char ModuleSprt = '.';
protected char SprtInArgs = ',';
```
* `Version`は本クラスのバージョンを表します．
* `Modules`はモジュールクラスのリスト標準のモジュール，ユーザ定義のモジュールを格納します．
* `DefaultCommands`はコマンドクラス本体の備え付けのモジュール名なしで呼び出し可能なコマンドです．
* `ModuleSprt`はモジュール内のコマンドを示す為の区切り文字
* `SprtInArgs`は引数内での区切りを示す為の文字

## メゾット(ユーザが実行可能)
```cs
public void Run();
public List<string> DecodeArgs(string words);
public void IncludeNewModule(MModule newmodule);
public void ShowAllModuleCommandInfo();
public void ShowAllDefaultCommands();
public void ExecuteCommand(List<string> args);
```
* `Run()`はコマンド読み取り・実行のループを開始する為の関数です．
* `DecodeArgs(string words)`は入力された文字列から区切り文字に従って命令文引数を解釈してリストにします．
* `IncludeNewModule(MModule newmodule)`は定義したモジュールをコマンドクラス本体にインクルードします．
* `ShowAllModuleCommandInfo()`は本体にインクルードされたモジュールすべてのコマンド一覧を表示させます．
* `ShowAllDefaultCommands()`は本体の備え付けコマンド一覧を表示させます．
* `ExecuteCommand(List<string> args)`はコマンドを実行します．

## イベント(ユーザによる実行は不可．定義のみが可能)
```cs
virtual protected void Initialize()
```
`Initialize()`は初期化される際に呼ばれます．

## 使用方法 - How To Use
### ダイジェスト - Overview
```cs
using MCommandCS;

namespace MYPROGRAM
{
    public class Program
    {
        static void Main(string[] args)
        {
            var CmdDev = new MCommand();
            CmdDev.Run();
        }
    }
}
```
### 解説
* 名前空間`MCommandCS`に含まれる全てのファイルををプロジェクトに追加します．
* `main`ファイルに以下のコードように記述し本コンソールクラスを`using`します．
```cs
using MCommand;
```
* `MCommand()`をインスタンス化します．
```cs
var CmdDev = new MCommand();
```
* 以下の関数を実行する事で，コンソール機能がアクティブになります．
```cs
CmdDev.Run()
```