# Chronospp 第三方包仓库

Chronospp 脚本语言的可选扩展包。每个包是一个 `.chm` 文件（tar.gz + manifest.json）。

## 安装

```bash
chpp install json        # 从本仓库拉取并安装
chpp install string
chpp install http
```

也可以下载 `.chm` 文件后本地安装：

```bash
chpp install json.chm
```

查看已安装：

```bash
chpp packages
```

卸载：

```bash
chpp uninstall json
```

## 可用包

| 包名 | 版本 | 说明 |
|------|------|------|
| [`json`](packages/json) | 1.0.0 | JSON 解析与生成 |
| [`string`](packages/string) | 1.0.0 | 字符串工具：大小写、填充、查找、截断 |
| [`http`](packages/http) | 1.0.0 | HTTP 请求（GET / POST / 下载，依赖 curl 或 wget） |

---

## json

```chpp
import "json"

// 解析
let obj = json.parse("{\"name\":\"Chronos\",\"version\":1}")
print(obj["name"])        // Chronos

// 嵌套
let data = json.parse("{\"tags\":[\"a\",\"b\"],\"ok\":true}")
print(data["tags"])       // [a, b]
print(data["ok"])         // true

// 生成
let text = json.stringify({"x": 1, "y": "hi"})
print(text)               // {"x":1,"y":"hi"}
```

支持类型：对象、数组、字符串、数字（整数/浮点）、布尔、null。

---

## string

```chpp
import "string"

string.capitalize("hello")        // Hello
string.title("hello world")       // Hello World
string.padLeft("7", 3, "0")       // 007
string.padRight("ab", 5, "-")     // ab---
string.padCenter("x", 5, " ")     //   x  
string.repeat("ab", 3)            // ababab
string.reverse("abc")             // cba
string.startsWith("hello", "he")  // true
string.endsWith("hello", "lo")    // true
string.indexOf("hello", "ll")     // 2（找不到返回 -1）
string.strip("  hi  ")            // hi
string.lines("a\nb")              // [a, b]
string.truncate("abcdefgh", 5)    // abcde…
string.count("banana", "an")      // 2
```

---

## http

依赖系统的 `curl` 或 `wget`（自动检测）。

```chpp
import "http"

// GET
let r = http.get("https://api.github.com/repos/polear234/chronospp")
print(r["code"])     // 0 表示成功
print(r["body"])     // 响应内容
print(r["err"])      // 错误输出

// 带请求头
let r2 = http.getWith("https://api.example.com", {"Accept": "application/json"})

// POST JSON
let r3 = http.post("https://api.example.com/create", "{\"name\":\"test\"}")

// POST 表单
let r4 = http.postForm("https://example.com/login", {"user": "a", "pass": "b"})

// 下载文件
let r5 = http.download("https://example.com/file.zip", "/tmp/file.zip")
```

> **注意**：手机 IDE 的 WASM 环境不支持子进程，`http` 包在那里不可用。

---

## 自己写包

看 [Chronos 模块开发指南](https://github.com/polear234/chronospp/blob/master/docs/MODULES.md)。

基本步骤：

1. 建目录 `packages/你的包名/src/`
2. 写 `src/manifest.json`（`name` / `version` / `description` / `main`）
3. 写 `src/index.chr`
4. 打包：`cd packages/你的包名/src && tar czf ../你的包名.chm .`
5. 提交 PR

## 许可

MIT
