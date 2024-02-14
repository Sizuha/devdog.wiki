## WebView (Chrome)

### WebViewのLong Clickを無効化

役に、WebView内のJava ScriptのLong Clickイベントを有効にする。

```kotlin
// webViewは「android.webkit.WebView」
webView.isLongClickable = true
webView.setOnLongClickListener {
    return@setOnLongClickListener true
}
```