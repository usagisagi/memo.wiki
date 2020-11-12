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
    private IEnumerable<string> GetResults(string path, string queryString, string colName) {
        var conStr = @"Provider=" + PROVIDER + @";Data Source=" + path;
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

# ファイルかフォルダ（ディレクトリ）かを確認する方法

```cs
var isDirectory = File.GetAttributes(path).HasFlag(FileAttributes.Directory);
```



