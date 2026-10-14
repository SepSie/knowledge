# Vue3

### 1.Vue3入门

官网：[Vue.js - 渐进式 JavaScript 框架 | Vue.js](https://cn.vuejs.org/)

#### 优势

![image-20260719210614485](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260719210614485.png)

#### 搭建项目

create-vue是Vue官方**新的脚手架工具**，底层切换到了 **vite**（下一代构建工具），为开发提供极速响应

#### 命令

```bash
npm init vue@latest
```

------



### 2.组合式API

#### (1) setup

在 Vue 3 中，`setup` 是 Composition API（组合式 API）的**入口函数**，它是在组件实例被创建之前、`props` 被解析之后执行的。它的核心作用是**将组件的逻辑组织得更灵活、更可复用**。

##### 传统写法

```vue
<script>
export default {
  setup () {
    // 数据
    const message = 'hello Vue3'
    // 函数
    const logMessage = () => {
      console.log(message)
    }

    return {
      message,
      logMessage
    }
  }
}
</script>

<template>
  <h1>{{ message }}</h1>
  <button @click="logMessage">按钮</button>
</template>
```

特点：

1. 执行时机比beforeCreated还要早
2. setup函数中获取不到this（this为undefined）
3. 数据和函数需要在setup的最后**return**，才能在模板中使用

##### 语法糖

```vue
<script setup>
// 数据
const message = 'hello Vue3'
// 函数
const logMessage = () => {
  console.log(message)
}
</script>
```



#### (2) reactive和ref函数

在 Vue 3 的 Composition API 中，`ref` 和 `reactive` 是**创建响应式数据**的两个核心函数。它们的目标相同——让数据变化时视图自动更新

##### reactive

```vue
<script setup>
// reactive 接收一个对象类型的数据，返回一个响应式的对象
import { reactive } from 'vue'
const state = reactive({
  count: 100
})

const addCount = () => {
  state.count++
}
</script>

<template>
  <div>{{ state.count }}</div>
  <button @click="addCount">+1</button>
</template>
```

##### ref

```vue
<script setup>
// ref 接收简单类型或复杂类型，返回一个响应式的对象
import { ref } from 'vue'
const count = ref(0)

const addCount = () => {
  count.value++
}
</script>

<template>
  <div>{{ count }}</div>
  <button @click="addCount">+1</button>
</template>

```

脚本中使用ref对象需配合.value，模板中则不用

建议**统一使用 `ref`**，因为：

- 适用范围更广（基本类型 + 对象）
- 解构安全
- 函数传递安全
- 配合 `unref` 或 `.value` 访问清晰



#### (3) computed

```vue
<script setup>
// const 计算属性 = computed(() => {
//  return 计算返回的结果
//})
import { ref, computed } from 'vue'
const list = ref([1, 2, 3, 4, 5, 6, 7])

const computedList = computed(() => {
  return list.value.filter(item => item > 3)
})

// 修改数组
const addList = () => {
  list.value.push(520)
}
</script>

<template>
  <div>{{ list }}</div>
  <div>{{ computedList }}</div>
  <button @click="addList">追加520</button>
</template>
```



#### (4) watch

侦听**一个或多个数据**的变化，数据变化时执行回调

```vue
<script setup>
import { ref, watch } from 'vue'
const count = ref(0)
const name = ref('张三')

const addCount = () => {
  count.value++
}
const setName = () => {
  name.value = '李四'
}

// 1. 侦听一个数据变化
// watch(ref对象， (newValue, oldValue) => {...})
// watch(count, (newValue, oldValue) => {
//   console.log(newValue, oldValue)
// })

// 2. 侦听多个数据变化
// watch([ref对象1, ref对象2], (newArr, oldArr) => {...})
watch([count, name], (newArr, oldArr) => {
  console.log(newArr, oldArr)
})
</script>

<template>
  <div>{{ count }}</div>
  <button @click="addCount">+1</button>
  <div>{{ name }}</div>
  <button @click="setName">改昵称</button>
</template>
```

##### immediate&deep

当 `immediate` 为 `true` 时，**侦听器会立即执行一次**，且此时 `oldVal` 为 `undefined`（因为还没有旧值）

当 `deep` 为 `true` 时，会**递归监听对象内部所有层级属性的变化**，任何嵌套属性的修改都会触发回调。

```js
// 3. 深度侦听（复杂对象）
watch(userInfo, (newValue) => {
  console.log(newValue)
}, {
  deep: true,
  immediate: true
})
```

##### 精确侦听

```js
// 4. 精确侦听某一对象中的属性
watch(() => userInfo.value.age, (newValue) => {
  console.log(newValue)
})
```



#### (5) 生命周期函数

![image-20260720153417265](C:\Users\19372\AppData\Roaming\Typora\typora-user-images\image-20260720153417265.png)



#### (6) 父子通信

```js
// 父传子
const props = defineProps({属性名，类型})
// 子传父
const emit = defineEmits(['事件名称'])
```

**示例**

父组件

```vue
<script setup>
import sonCom from '@/components/son-com.vue'
import { ref } from 'vue'

const money = ref(100)
const addMoney = () => {
  money.value += 100
}

const sub = (cost) => {
  money.value -= cost
}
</script>

<template>
  <div>
    <h1>父组件</h1>
    <button @click="addMoney">赚钱</button>
    <sonCom @subMoney="sub" car="宝马车" :money="money"></sonCom>
  </div>
</template>
```

子组件

```vue
<script setup>
// 子组件
const props = defineProps({
    car: String,
    money: Number
})

const emit = defineEmits(['subMoney'])

const subMoney = () => {
    emit('subMoney', 200)
}
</script>

<template>
    <div class="son">子组件 -- {{ car }} -- {{ money }}</div>
    <button @click="subMoney">花钱</button>
</template>

<style scoped>
.son {
    border: 1px solid black;
    padding: 30px;
}
</style>
```



#### (7) 模板引用

概念：通过**ref标识**获取真实的**dom对象或组件实例对象**

语法：

```vue
<script setup>
import { ref } from 'vue'
// 1. 调用ref函数得到ref对象
const h1Ref = ref(null)
</script>

<template>
    <!-- 2. 通过ref标识获取绑定ref对象 -->
    <h1 ref="h1Ref">我是dom标签h1</h1>
</template>
```

示例：

主页面

```vue
<script setup>
import testCom from './components/test-com.vue'
import { onMounted, ref } from 'vue'

const inp = ref(null)
const testRef = ref(null)

onMounted(() => {
  inp.value.focus()
})

const clickFn = () => {
  inp.value.focus()
}

const getCom = () => {
  console.log(testRef.value.count)
  testRef.value.sayHi()
}
</script>

<template>
  <div>
    <input ref="inp" type="text">
    <button @click="clickFn">点击聚焦</button>
  </div>
  <testCom ref="testRef"></testCom>
  <button @click="getCom">获取组件</button>
</template>
```

测试组件

```vue
<script setup>
const count = 999

const sayHi = () => {
    console.log('hello')
}

defineExpose({
    count,
    sayHi
})
</script>

<template>
    <div>我是用于测试的组件 -- {{ count }}</div>
</template>
```

注意获取组件中的数据和函数时，需要在组件中使用**编译器宏defineExpose**将数据和函数进行**暴露**



#### (8) provide和inject函数

作用：顶层组件向任意的底层组件**传递数据和方法**，实现**跨层级组件通信**

示例：

顶层组件

```vue
<script setup>
import centerCom from './components/center-com.vue'
import { provide, ref } from 'vue'

// 1. 跨层传递普通数据
provide('theme-color', 'pink')

// 2. 跨层传递响应式数据
const count = ref(100)
provide('count', count)

// 3. 跨层传递函数 => 给子孙后代传递可以修改数据的函数
provide('changeCount', (newValue) => {
  count.value = newValue
})
</script>

<template>
  <div>
    <h1>顶层组件</h1>
    <centerCom></centerCom>
  </div>
</template>
```

中层组件

```vue
<script setup>
import bottomCom from './bottom-com.vue'
</script>

<template>
  <div>
    <h2>中层组件</h2>
    <bottomCom></bottomCom>
  </div>
</template>
```

底层组件

```vue
<script setup>
import { inject } from 'vue'
const themeColor = inject('theme-color')
const count = inject('count')

const changeCount = inject('changeCount')
</script>

<template>
  <div>
    <h3>底层组件 -- {{ themeColor }} -- {{ count }}</h3>
    <button @click="changeCount(50)">修改数据</button>
  </div>
</template>
```

------



### 3.Pinia

Pinia是Vue最新的**状态管理工具**，是**Vuex的替代品**

官网：[开始 | Pinia](https://pinia.vuejs.org/zh/getting-started.html)

#### 特点

1. 提供了更加简单的API（去掉了mutation）

2. 提供符合组合式风格的API（和Vue3新语法统一）

3. 去掉了modules的概念，每一个store都是一个独立的模块
4. 配合TypeScript更加友好，提供可靠的类型判断

#### 安装

```bash
npm i pinia
```

```js
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'

const pinia = createPinia()
const app = createApp(App)

app.use(pinia)
app.mount('#app')
```

#### 定义

```js
import { defineStore } from "pinia"
import { ref, computed } from 'vue'

// defineStore('仓库名', () => {...})
export const useCounterStore = defineStore('counter', () => {
    // 声明数据 state
    const count = ref(100)
    // 声明操作数据的方法 actions (普通函数)
    const addCount = () => {
        count.value++
    }

    const subCount = () => {
        count.value--
    }
    // 声明计算属性 getters (computed函数)
    const double = computed(() => {
        return count.value * 2
    })

    // 声明数据 state - msg
    const msg = ref('hello pinia')

    return {
        count,
        msg,
        addCount,
        subCount,
        double
    }
})
```

#### 使用

```vue
// App.vue

<script setup>
import Son1 from './components/Son1.vue'
import Son2 from './components/Son2.vue'
import { useCounterStore } from '@/store/counter.js'
const counterStore = useCounterStore()
</script>

<template>
  <div>
    <h3>App.vue根组件 - {{ counterStore.count }} - {{ counterStore.msg }}</h3>
    <Son1></Son1>
    <Son2></Son2>
  </div>
</template>
```

```vue
// Son1.vue

<script setup>
import { useCounterStore } from '@/store/counter.js'
const counterStore = useCounterStore()
</script>

<template>
    <div>
        我是Son1.vue 
        - {{ counterStore.count }}
        - {{ counterStore.double }}
        - <button @click="counterStore.addCount">+</button>
    </div>
</template>
```

```vue
// Son2.vue

<script setup>
import { useCounterStore } from '@/store/counter.js'
const counterStore = useCounterStore()
</script>

<template>
    <div>
        我是Son1.vue 
        - {{ counterStore.count }}
        - {{ counterStore.double }}
        - <button @click="counterStore.addCount">+</button>
    </div>
</template>
```

#### storeToRefs函数

请注意，`store` 是一个用 `reactive` 包装的对象，这意味着不需要在 getters 后面写 `.value`。就像 `setup` 中的 `props` 一样，**我们不能对它进行解构**：

```js
const store = useCounterStore()
// ❌ 下面这部分代码不会生效，因为它的响应式被破坏了
// 与 reactive 相同
const { name, doubleCount } = store
name // 将会一直是 "Eduardo"
doubleCount // 将会一直是 0
```

为了从 store 中提取属性时**保持其响应性**，你需要使用 `storeToRefs()`。它将为每一个响应式属性创建引用。当你只使用 store 的状态而不调用任何 action 时，它会非常有用。请注意，你可以**直接从 store 中解构 action**，因为它们也被绑定到 store 上：

```vue
<script setup>
import { storeToRefs } from 'pinia'
const store = useCounterStore()
// `name` 和 `doubleCount` 都是响应式引用
// 下面的代码同样会提取那些来自插件的属性的响应式引用
// 但是会跳过所有的 action 或者非响应式（非 ref 或者 非 reactive）的属性
const { name, doubleCount } = storeToRefs(store)
// 名为 increment 的 action 可以被解构
const { increment } = store
</script>
```

------



### 4.Pinia持久化插件

官网：[开始 | Pinia Plugin Persistedstate](https://prazdevs.github.io/pinia-plugin-persistedstate/zh/guide/)

#### 安装

1. 用您喜欢的软件包管理器安装依赖项

```bash
npm i pinia-plugin-persistedstate
```

2. 将插件添加到你的 pinia 实例中

```js
import { createPinia } from 'pinia'
import piniaPluginPersistedstate from 'pinia-plugin-persistedstate'

const pinia = createPinia()
pinia.use(piniaPluginPersistedstate)
```

#### 用法

在声明您的store时，请将新`persist`选项设置为 `true`。

```js
import { defineStore } from 'pinia'
import { ref } from 'vue'

export const useStore = defineStore(
  'main',
  () => {
    const someState = ref('hello pinia')
    return { someState }
  },
  {
    persist: true,
  },
)
```

#### 配置

该插件预配置了以下内容：

- [`localStorage`](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) 作为存储。
- [`store.$id`](https://pinia.vuejs.org/api/interfaces/pinia.StoreProperties.html) 作为存储的默认 key。
- [`JSON.stringify`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify)/[`destr`](https://github.com/unjs/destr) 作为序列化器/反序列化器。
- 整个状态将持久化到存储中。

展示常用配置：

```js
import { defineStore } from 'pinia'

export const useStore = defineStore('store', {
  state: () => ({
    someState: 'hello pinia',
  }),
  persist: {
      key: 'myCount', // 本地存储的唯一标识
      pick: ['count']  // 应该存储哪些数据
  },
})
```

