# Loopback Address - 本地回环地址

如果你的地址是 `127.0.0.1` 或者 `localhost` 那么为本地回环地址, 新版的 Chrome 浏览器不允许直接访问.

解决方案:

1. 使用公网地址访问
2. 进入浏览器的 **chrome://flags/#unsafely-treat-insecure-origin-as-secure (EDGE浏览器: edge://flags/#unsafely-treat-insecure-origin-as-secure)** 页面, 在 **Insecure origins treated as secure** 功能下方的编辑框中加入下面两个条目并点击右侧的下拉框选择为 **已启用**

```
http://maid.neko-craft.com
https://maid.neko-craft.com
```
