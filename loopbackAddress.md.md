# Loopback Address - 本地回环地址

如果你的地址是 `127.0.0.1` 或者 `localhost` 那么为本地回环地址, 新版的 Chrome 浏览器不允许直接访问.

解决方案:

1. 使用公网地址访问
2. 进入浏览器的 **[chrome://flags/#block-insecure-private-network-requests](chrome://flags/#block-insecure-private-network-requests) (edge: [edge://flags/#block-insecure-private-network-requests](edge://flags/#block-insecure-private-network-requests))** 页面, 将 **Block insecure private network requests** 功能禁用并重启浏览器
