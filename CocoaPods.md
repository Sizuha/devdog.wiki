# 문제 및 해결

## M1 Macで```pod install```するとエラー

https://ios-docs.dev/m1-podinstall/

```
[IMPORTANT]
Don’t forget to include the Crash Report log file under
DiagnosticReports directory in bug reports.
```

以下のコマンドで解決

```
gem install --user-install ffi -- --enable-libffi-alloc
```
