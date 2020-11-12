# ACCDB

```csharp
    class Accdb {
        private readonly string accdbPath;
        private readonly string databasePath;
#if DEBUG
        private readonly string PROVIDER = @"Microsoft.Jet.OLEDB.4.0";
#else
        private readonly string PROVIDER = @"Microsoft.ACE.OLEDB.12.0;";
#endif

        private readonly string companyNameCol = "企業名：表示用";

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