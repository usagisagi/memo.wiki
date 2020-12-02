# ACCDB

```csharp
    class Accdb {
        private readonly string accdbPath;

#if DEBUG
        private readonly string PROVIDER = @"Microsoft.Jet.OLEDB.4.0";
#else
    private readonly string PROVIDER = @"Microsoft.ACE.OLEDB.12.0;";
#endif

        public Accdb(string accdbPath) {
            this.accdbPath = accdbPath;
        }

        /// <summary>
        /// 
        /// </summary>
        /// <param name="path">Accessのファイルパス</param>
        /// <param name="queryString">SQL</param>
        /// <param name="colName">取得カラム名</param>
        /// <returns>結果のstring</returns>
        public IEnumerable<string> GetResults(string queryString, string colName) {
            var conStr = @"Provider=" + PROVIDER + @";Data Source=" + this.accdbPath;
            Console.WriteLine(queryString);

            using (var oleConn = new OleDbConnection(conStr))
            using (var oleCmd = new OleDbCommand()) {
                oleConn.Open();
                oleCmd.Connection = oleConn;
                oleCmd.CommandText = queryString;

                var reader = oleCmd.ExecuteReader();

                while (reader.Read()) {
                    yield return reader[colName].ToString();
                }
            }
        }
    }
```

# Config

Configration.Builderを使う。

NuGetでMicrosoft.Extensions.Configurationをインストールします。
必要に応じて以下をインストール
- Microsoft.Extensions.Configuration.FileExtensions
- Microsoft.Extensions.Configuration.Json
- Microsoft.Extensions.Configuration.EnvironmentVariables
- Microsoft.Extensions.Configuration.UserSecrets

https://tech-blog.cloud-config.jp/2019-7-11-how-to-configuration-builder/

## Json
https://mseeeen.msen.jp/load-settings-to-own-class-from-configuration-in-dotnet-core/

```cs
builder.AddJsonFile(@"Resource/settings.json");

var config = builder.Build();

uris = config
    .GetSection("webHookUrls")
    .GetChildren()
    .AsEnumerable()
    .Select(kv => new Uri(kv.Value))
    .ToList();
```
# ファイルIO

## ファイルかフォルダ（ディレクトリ）かを確認する方法

```cs
var isDirectory = File.GetAttributes(path).HasFlag(FileAttributes.Directory);
```
## 再帰コピー

https://docs.microsoft.com/ja-jp/dotnet/standard/io/how-to-copy-directories

```cs
using System;
using System.IO;

class DirectoryCopyExample
{
    static void Main()
    {
        // Copy from the current directory, include subdirectories.
        DirectoryCopy(".", @".\temp", true);
    }

    private static void DirectoryCopy(string sourceDirName, string destDirName, bool copySubDirs)
    {
        // Get the subdirectories for the specified directory.
        DirectoryInfo dir = new DirectoryInfo(sourceDirName);

        if (!dir.Exists)
        {
            throw new DirectoryNotFoundException(
                "Source directory does not exist or could not be found: "
                + sourceDirName);
        }

        DirectoryInfo[] dirs = dir.GetDirectories();
        
        // If the destination directory doesn't exist, create it.       
        Directory.CreateDirectory(destDirName);        

        // Get the files in the directory and copy them to the new location.
        FileInfo[] files = dir.GetFiles();
        foreach (FileInfo file in files)
        {
            string tempPath = Path.Combine(destDirName, file.Name);
            file.CopyTo(tempPath, false);
        }

        // If copying subdirectories, copy them and their contents to new location.
        if (copySubDirs)
        {
            foreach (DirectoryInfo subdir in dirs)
            {
                string tempPath = Path.Combine(destDirName, subdir.Name);
                DirectoryCopy(subdir.FullName, tempPath, copySubDirs);
            }
        }
    }
}
```
## いい感じにコピーしてくれる

```cs
class ObjectCopier {
    DirectoryInfo dstDir;

    public ObjectCopier(DirectoryInfo dstDir) {
        this.dstDir = dstDir;
    }

    /// <summary>
    /// いい感じにコピーしてくれる
    /// </summary>
    /// <param name="path">ディレクトリ or ファイル</param>
    public void ObjectCopy(string path) {
        var isDirectory = File.GetAttributes(path).HasFlag(FileAttributes.Directory);

        if (isDirectory) {
            RecursiveDirCopy(path, this.dstDir.FullName);
        } else {
            FileCopy(new FileInfo(path), this.dstDir.FullName);
        }
    }

    /// <see>https://docs.microsoft.com/ja-jp/dotnet/standard/io/how-to-copy-directories </see>
    void RecursiveDirCopy(string sourceDirPath, string destDirPath) {
        // Get the subdirectories for the specified directory.
        DirectoryInfo currentDi = new DirectoryInfo(sourceDirPath);

        if (!currentDi.Exists) {
            throw new DirectoryNotFoundException(
                $"Source directory does not exist or could not be found: {sourceDirPath}");
        }

        // If the destination directory doesn't exist, create it.       
        Directory.CreateDirectory(destDirPath);

        // Get the files in the directory and copy them to the new location.
        foreach (FileInfo file in currentDi.GetFiles()) {
            FileCopy(file, destDirPath);
        }

        // If copying subdirectories, copy them and their contents to new location.            
        foreach (DirectoryInfo subdir in currentDi.GetDirectories()) {
            var dstSubDir = Path.Combine(destDirPath, subdir.Name);
            RecursiveDirCopy(subdir.FullName, dstSubDir);
        }
    }

    private static void FileCopy(FileInfo file, string destDirName) {
        var tempPath = Path.Combine(destDirName, file.Name);
        file.CopyTo(tempPath, false);
    }
}
```

# 実行中パスの取得

```cs
Assembly.GetEntryAssembly().Location
```
# CSをPSで実行

https://qiita.com/Kosen-amai/items/d68b9590c9e8e8b06377

# DLL -> exeにまとめる

https://qiita.com/krsak/items/75a257cc0866a7e8e4aa

Nuget -> 依存関係 -> パッケージ -> ILMergeをエクスプローラーで開く


ビルドかけたときに自動でexeとDLLをマージしてくれるようにします。

Windowsアプリケーションを出力するプロジェクトのプロパティで、
「ビルド イベント」の「ビルド後に実行するコマンドライン」に
次の内容を追加するとビルド後にマージを行うようになります。
（コピペですぐ使えるはず）

```bat:ビルド後に実行するコマンドライン
set fname_new=$(TargetName)_merge$(TargetExt)
"C:¥Program Files¥Microsoft¥ILMerge¥ILMerge" /wildcards /out:%fname_new% $(TargetFileName) *.dll
```

説明不要かと思いますが、一応。（Visual C# がごにょごにょしてくれる）

- $(TargetName) … アプリケーションのアセンブリ名
- $(TargetExt) … 拡張子（.exe）
- $(TargetFileName) … 出力される実行ファイル名

# Tab補完ライブラリ

https://github.com/fjunqueira/hinter