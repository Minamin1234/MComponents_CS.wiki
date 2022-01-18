# class `MModule`

## クラス - Class
```cs
public class MModule
```

## 概要 - About
コマンドクラス本体で実行するコマンドを定義する為のコマンドモジュールクラス．基底クラス．

## メンバ変数 - Variables
```cs
public string ModuleName = "module";
public List<string> Commands = new List<string>();
```
* `ModuleName`モジュールの名称．コマンドにて呼び出す際のキーワードになります．
* `Commands`モジュール内のコマンド一覧です．

## メゾット(ユーザが実行可能)
```cs
none
```

## イベント(ユーザによる実行は不可．定義のみが可能)
```py
public MModule();
virtual public void ExecuteCommand(List<string> args);
virtual public void ShowHelp();
```
* `MModule()`はこのモジュールがインスタンス化(=本体へのモジュールの導入)される際に呼ばれます．
* `ExecuteCommand(List<string> args)`はコンソール上で本モジュールが指定され，実行されようとする際に呼ばれます．
* `ShowHelp()`はモジュールコマンドの一覧を表示されようとする際に呼ばれます．
## ユーザ定義のモジュールを定義する - How to define user's module.
### 概要 - Overview
```cs
using MCommandCS;

public class NEWMODULE : MModule
{
    public NEWMODULE()
    {
        this.ModuleName = "NEWMODULE";
        this.Commands.Add("hello");
        this.Commands.Add("foo");
    }

    public override void ExecuteCommand(List<string> args)
    {
        if(args[1] == this.Commands[0])
        {
            Console.WriteLine("Hello World!")
        }
        else if(args[1] == this.Commands[1])
        {
            Console.WriteLine("foofoofoofoofoo");
        }
    }
}
```
### 解説
ユーザ定義のモジュールを定義するには`MModule`クラスから継承します．<br>
以下のコードが必ず記述すべき内容です．<br>
```cs
using MCommandCS;

public class NEWMODULE : MModule
{
    public NEWMODULE()
    {
        this.ModuleName = "NEWMODULE";
    }

    public override void ExecuteCommand(List<string> args)
    {

    }
}
```
今回は`NEWMODULE`という名称のモジュールを定義すると仮定します．<br>
`hello`コマンド，`foo`コマンドを定義し，"Hello World!"と"foofoofoofoofoo"をコンソール上に出力するモジュールを定義します．<br>
* 名前空間(`namespace`)`MCommandCS`を追加します．
```cs
using MCommandCS;
```

* `MModule`クラスから継承します．<br>
```py
using MCommandCS;

public class NEWMODULE : MModule
{
}
```

* コンストラクタ`public NEWMODULE()`を定義します．
```cs
using MCommandCS;

public class NEWMODULE : MModule
{
    public NEWMODULE()
    {
    }
}
```

* コンストラクタにはメンバ変数`this.ModuleName`と`this.Commands`を代入する処理を定義します．<br>
```cs
using MCommandCS;

public class NEWMODULE : MModule
{
    public NEWMODULE()
    {
        this.ModuleName = "NEWMODULE";
        this.Commands.Add("hello");
        this.Commands.Add("foo");
    }
}
```

* コマンドには2つのキーワードを定義しました．<br>
```cs
this.Commands = ["hello","foo"]
#this.Commands[0] -> "hello"
#this.Commands[1] -> "foo"
```

* イベント`public override void ExecuteCommand(List<string> args)`を定義します．<br>
```cs
using MCommandCS;

public class NEWMODULE : MModule
{
    public NEWMODULE()
    {
        this.ModuleName = "NEWMODULE";
        this.Commands.Add("hello");
        this.Commands.Add("foo");
    }

    public override void ExecuteCommand(List<string> args)
    {
        if(args[1] == this.Commands[0])
        {
            Console.WriteLine("Hello World!")
        }
        else if(args[1] == this.Commands[1])
        {
            Console.WriteLine("foofoofoofoofoo");
        }
    }
}
```
コンソールから入力されたモジュール名，命令と引数の含まれるリスト`args`が渡されるので，そのリストから対象のコマンドの処理を定義します．<br>
ここでは，"Hello World!"と"foofoofoofoofoo"を表示させる処理を定義しました．
```py
        if(args[1] == this.Commands[0])
        {
            Console.WriteLine("Hello World!")
        }
        else if(args[1] == this.Commands[1])
        {
            Console.WriteLine("foofoofoofoofoo");
        }
```