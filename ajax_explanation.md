# Ajax 执行原理全解析

下面以面试交流的口吻，总结浏览器端 Ajax (Asynchronous JavaScript and XML) 的执行过程、关键 API，以及与现代 `fetch` 的关系。

## 核心思想

Ajax 的核心是**使用 JavaScript 异步发起 HTTP 请求，并在收到响应后更新页面而无需整页刷新**。浏览器提供了 `XMLHttpRequest` 对象作为底层接口，后来又提供了基于 Promise 的 `fetch` API，它们本质上都调用浏览器网络栈在后台发送请求。

## 执行流程

1. **创建请求对象**：`const xhr = new XMLHttpRequest();`
2. **配置请求**：调用 `xhr.open(method, url, async)` 指定请求方法、目标 URL 和是否异步。第三个参数默认 `true`，如果设为 `false` 就会阻塞主线程，不推荐在生产环境使用。
3. **监听状态变化**：通过 `xhr.onreadystatechange` 或 `xhr.addEventListener('readystatechange', handler)` 观察 `readyState`。该属性从 `0` 到 `4` 依次表示“未初始化、已打开、已发送、正在接收、完成”。
4. **可选设置请求头 / 请求体**：如 `xhr.setRequestHeader('Content-Type', 'application/json')` 或在 `send` 时传入序列化后的请求体。
5. **发送请求**：`xhr.send(body?)` 会把任务丢给浏览器的网络线程，JS 主线程继续执行，不会被阻塞。
6. **处理响应**：当 `readyState === 4` 且 `status` 在 `200-299` 之间时，说明成功，可使用 `xhr.responseText`（文本）或 `xhr.response`（可配合 `responseType`）处理数据。失败时依据 `status`/`statusText` 做兜底。
7. **更新 UI / 状态管理**：把解析后的数据渲染到 DOM、或更新全局状态、调用回调函数等。

## 典型示例

参考 [`ajax_demo.html`](./ajax_demo.html) 文件：

- `XMLHttpRequest` 版本完整演示了 readyState 的每次跳转，并在日志面板中展示。
- `fetch` 版本说明了 Promise/async await 的写法，突出错误处理和响应解析。

两者的网络流程一致，只是 `fetch` 把状态机封装在 Promise 里，语义更清晰，但也有默认不抛出 HTTP 错误、无法中断请求等限制，可配合 `AbortController` 使用。

## 面试中的答题要点

- 解释 Ajax 的含义和目标（异步 + 局部刷新）。
- 画出或描述 `XMLHttpRequest` 的状态机 (`readyState` 0-4)。
- 提到事件循环：`send()` 后 JS 线程不会阻塞，响应由浏览器线程完成后把回调排入任务队列。
- 扩展提及：
  - 跨域限制与 CORS 预检。
  - 与 `fetch` 的区别（Promise、默认不带 cookie、取消请求需要 `AbortController`）。
  - 在现代框架中常用的封装（如 Axios）其实底层仍然基于 `XMLHttpRequest` 或 `fetch`。

掌握这些要点，就能向面试官完整回答 Ajax 的执行原理，并结合代码例子说明每一步。祝面试顺利！
