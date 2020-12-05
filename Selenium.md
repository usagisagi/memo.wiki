# Selenium(Chrome Driver)

## 起動時に設定を上書きする方法

動作としては、ここの設定を上書きする。

`%LOCALAPPDATA%\Google\Chrome\User Data`

> https://chromium.googlesource.com/chromium/src/+/master/docs/user_data_dir.md

上書き可能なOption
> https://chromedriver.chromium.org/capabilities

### PDFで保存したい

例えばPDFで保存したいときは`printing.print_preview_sticky_settings.appState`を書き換える。
