<p align="center"><img src="https://avatars.githubusercontent.com/u/4168812?s=200&v=4" alt="webview logo" width="150" height="150"></p>

# hxwebview

Haxe/hxcpp @:native bindings for [webview](https://github.com/webview/webview).

---

This library only works with the Haxe `cpp` target via `hxcpp`.

---

## Installation

```
haxelib git hxwebview https://github.com/ShadowEngineTeam/hxwebview
```

## Linux Usage
In order to use the library in Linux you must have `webkit2gtk` and `gtk3` installed in your system.

You can check [this](https://github.com/webview/webview?tab=readme-ov-file#linux-and-bsd) file to see the specific name libraries for your distro.

### Regarding embedding
With the current header file, you should be able to embed the WebView into an existing window in any platform but it requires using widgets.

As I currently don't know how to use widgets on Haxe, embedding is somewhat a difficult topic.

However I will keep looking for a way to do it and keep y'all updated.

### Usage examples
Check out the [examples folder](https://github.com/ShadowEngineTeam/hxwebview/tree/master/examples) for examples on how you can use these webview bindings, the examples are the same as the [official](https://github.com/webview/webview/tree/master/examples) ones.

### Licensing

This **hxwebview fork** is licensed under the **MIT License**. See [LICENSE](LICENSE) for details.

`HxWebView` is made available via the [MIT](https://github.com/ShadowEngineTeam/hxwebview/blob/master/LICENSE-HxWebView) license, the same license as [webview](https://github.com/webview/webview/blob/master/LICENSE).

--- 
Using webview [f244320](https://github.com/webview/webview/commit/f244320ab0)

Using the [1.0.4402.50](https://www.nuget.org/packages/Microsoft.Web.WebView2/1.0.4402.50) WebView2 SDK, with its loader linked statically