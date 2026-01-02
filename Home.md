
| Item | Status |
|------|------|
| 鑲入即時影片 |   |
| 台灣 Map |   |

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