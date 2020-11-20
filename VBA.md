# フォルダ内のWordファイルをPDFにする

```vb
Sub フォルダ内のWordファイルをPDFにする()
  
  Dim fld As FileDialog  'フォルダ選択のダイアログ表示用
  Dim myFileName As String  'Wordファイル名
  Dim myFolderPath As String 'Wordファイル保存先のフォルダパス
  Dim myFilePath As String  'Wordファイル／PFDファイルのパス
  Dim myDoc As Document  'Wordファイルのオブジェクト
  Dim intPos As Integer  'Wordファイル名取得用のピリオドの位置
 
  '-------------------------------------------
  'フォルダの選択
  '-------------------------------------------
  Set fld = Application.FileDialog(msoFileDialogFolderPicker)
  If fld.Show = 0 Then Exit Sub
 
  myFolderPath = fld.SelectedItems(1)
  myFileName = Dir(myFolderPath & "\*.doc*")
 
  If myFileName = "" Then
    MsgBox "選択したフォルダ内に、Wordファイルがありません。"
    Exit Sub
  End If
 
  '-------------------------------------------
  'WordファイルをPDFファイルに変換
  '-------------------------------------------
  Do While myFileName <> ""
 
    'Wordファイルを開く（非表示）
    myFilePath = myFolderPath & "\" & myFileName
    Set myDoc = Documents.Open(FileName:=myFilePath, Visible:=False)
    DoEvents
  
    '拡張子のない名称を取得
    intPos = InStrRev(myFileName, ".")
    myFileName = Left(myFileName, intPos - 1)
  
    'PDF形式で保存（ファイル名先頭に「PDF_」と挿入）
    myDoc.ExportAsFixedFormat _
      OutputFileName:=myFolderPath & "\" & myFileName & ".pdf", _
      ExportFormat:=wdExportFormatPDF
    DoEvents
  
    'Wordファイルを閉じる
    myDoc.Close wdDoNotSaveChanges
    DoEvents
  
    '次のWordファイルを検索
    myFileName = Dir()
  
  Loop
 
  Set myDoc = Nothing
  Set fld = Nothing
 
End Sub

Private Sub DocxToPdfFile(ByVal path As String)
    
End Sub
```