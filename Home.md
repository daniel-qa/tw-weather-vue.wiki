
| Item | Status |
|------|------|
| 鑲入即時影片 | OK  |
| 封裝影片組件 | OK   |
| 地點清單 | OK |
| 搜尋功能 | OK  |
| 台灣 Map | 進行中  |
| 背景音樂 |   |

* [台灣 MAP](https://github.com/daniel-qa/tw-weather-vue/wiki/%E5%8F%B0%E7%81%A3-MAP)

* [鑲入即時影片](https://github.com/daniel-qa/tw-weather-vue/wiki/%E9%91%B2%E5%85%A5%E5%8D%B3%E6%99%82%E5%BD%B1%E7%89%87)


***
* 前置

| Item | Status |
|------|------|
| 建立 vue2 專案 | ok |
| 上傳 git hub | ok |
| Git Hub Page 檢視 | ok  |


1  新建一個  vue 專案

```
vue create vue2-hello-world
```

啟動

```
npm run serve
```

2 修改成 hello world

/src/app.vue

```
<template>
  <div id="app">
    <h1>{{ message }}</h1>
  </div>
</template>

<script>
export default {
  data() {
    return {
      message: 'Hello Vue 2!'
    }
  }
}
</script>
```