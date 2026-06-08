# Vue2 & Vue3 高级面试知识点

> 本文深入讲解 Vue2 和 Vue3 的核心原理、差异对比、性能优化及高频面试题，适合中高级前端工程师准备面试。

## 目录
1. [核心差异对比](#核心差异对比)
2. [响应式原理](#响应式原理)
3. [虚拟DOM与Diff算法](#虚拟dom与diff算法)
4. [组件设计模式](#组件设计模式)
5. [性能优化](#性能优化)
6. [源码理解](#源码理解)
7. [高频面试题](#高频面试题)
8. [实战案例与最佳实践](#实战案例与最佳实践)

---

## 核心差异对比

### 架构层面

| 特性 | Vue2 | Vue3 | 改进意义 |
|------|------|------|----------|
| API 风格 | Options API | Composition API（推荐） + Options API | 更好的逻辑复用和代码组织 |
| 响应式 | Object.defineProperty | Proxy | 更完善的响应式能力 |
| 生命周期 | beforeCreate/created 等 | setup + onMounted 等 | 更灵活的生命周期管理 |
| TypeScript | 支持有限 | 原生支持，类型推断完善 | 更好的开发体验 |
| Tree-shaking | 不支持 | 支持，打包体积更小 | 按需引入，减少体积 |
| Fragment | 单根节点 | 支持多根节点 | 减少无意义嵌套 |
| Teleport | 无 | 内置 Teleport 组件 | 解决弹窗层级问题 |
| Suspense | 无 | 内置 Suspense 组件 | 优雅处理异步组件 |
| 自定义渲染器 | 需要修改源码 | 提供createRenderer API | 跨平台渲染更容易 |

### Options API vs Composition API

```javascript
// Options API (Vue2 风格)
export default {
  data() {
    return { count: 0 }
  },
  computed: {
    doubleCount() {
      return this.count * 2
    }
  },
  methods: {
    increment() {
      this.count++
    }
  },
  mounted() {
    console.log('mounted')
  }
}

// Composition API (Vue3 风格)
import { ref, computed, onMounted } from 'vue'

export default {
  setup() {
    const count = ref(0)
    const doubleCount = computed(() => count.value * 2)

    const increment = () => count.value++

    onMounted(() => console.log('mounted'))

    return { count, doubleCount, increment }
  }
}

// <script setup> 语法糖 (推荐)
<script setup>
import { ref, computed, onMounted } from 'vue'

const count = ref(0)
const doubleCount = computed(() => count.value * 2)
const increment = () => count.value++

onMounted(() => console.log('mounted'))
</script>
```

### Composition API 的优势详解

#### 1. 更好的逻辑复用

**Vue2 的混入(mixin)问题：**
```javascript
// Vue2 - Mixin 存在的问题
const mouseMixin = {
  data() {
    return { x: 0, y: 0 }
  },
  mounted() {
    window.addEventListener('mousemove', this.handleMouseMove)
  },
  destroyed() {
    window.removeEventListener('mousemove', this.handleMouseMove)
  },
  methods: {
    handleMouseMove(e) {
      this.x = e.clientX
      this.y = e.clientY
    }
  }
}

// 问题：
// 1. 数据来源不明确 - 模板中使用了 x, y，但不知道来自哪个 mixin
// 2. 命名冲突 - 多个 mixin 可能有相同的 data/methods
// 3. 隐式依赖 - mixin 内部可能依赖组件的某些属性
```

**Vue3 的 Composables：**
```javascript
// useMouse.js - 清晰、独立、可测试
import { ref, onMounted, onUnmounted } from 'vue'

export function useMouse() {
  const x = ref(0)
  const y = ref(0)

  function handleMouseMove(e) {
    x.value = e.clientX
    y.value = e.clientY
  }

  onMounted(() => {
    window.addEventListener('mousemove', handleMouseMove)
  })

  onUnmounted(() => {
    window.removeEventListener('mousemove', handleMouseMove)
  })

  return { x, y }
}

// 使用 - 数据来源清晰
<script setup>
import { useMouse } from './useMouse'
const { x, y } = useMouse() // 清楚地知道来自 useMouse
</script>
```

#### 2. 更好的类型推断

```typescript
// Vue2 Options API - 类型推断有限
export default {
  data() {
    return {
      user: { name: 'John', age: 20 } as User
    }
  },
  methods: {
    greet() {
      // this.user 类型推断不完美
      console.log(this.user.name) // 可能需要额外类型标注
    }
  }
}

// Vue3 Composition API - 完美的类型推断
<script setup lang="ts">
import { ref, computed } from 'vue'

interface User {
  name: string
  age: number
}

// ref 自动推断类型
const user = ref<User>({ name: 'John', age: 20 })

// computed 自动推断返回类型
const greeting = computed(() => `Hello, ${user.value.name}`)

// 函数参数自动推断
const updateAge = (newAge: number) => {
  user.value.age = newAge // 完美的类型检查
}
</script>
```

#### 3. 更好的代码组织

```javascript
// Vue2 - 按选项类型组织，相关逻辑分散
export default {
  data() {
    return {
      // 搜索相关
      searchQuery: '',
      searchResults: [],
      // 分页相关
      currentPage: 1,
      pageSize: 10,
      // 用户相关
      user: null,
      isLoggedIn: false
    }
  },
  computed: {
    // 搜索相关
    filteredResults() { /* ... */ },
    // 分页相关
    totalPages() { /* ... */ },
    // 用户相关
    userName() { /* ... */ }
  },
  methods: {
    // 搜索相关
    search() { /* ... */ },
    // 分页相关
    changePage() { /* ... */ },
    // 用户相关
    login() { /* ... */ }
  },
  mounted() {
    // 搜索、分页、用户的初始化逻辑混在一起
    this.search()
    this.fetchUser()
  }
}

// Vue3 - 按功能组织，相关逻辑聚合
<script setup>
import { ref, computed, onMounted } from 'vue'
import { useSearch } from './useSearch'
import { usePagination } from './usePagination'
import { useUser } from './useUser'

// 搜索功能 - 所有相关逻辑在一起
const { searchQuery, searchResults, search } = useSearch()

// 分页功能 - 独立、可复用
const { currentPage, totalPages, changePage } = usePagination(searchResults)

// 用户功能 - 清晰分离
const { user, isLoggedIn, login } = useUser()

onMounted(() => {
  search()
  login()
})
</script>
```

#### 4. Tree-shaking 支持

```javascript
// Vue2 - 无论用不用，全部打包
import Vue from 'vue'
// 即使只用了 Vue.component，整个 Vue 都会被打包

// Vue3 - 按需引入
import { ref, computed, watch, onMounted } from 'vue'
// 打包时只会包含这些用到的功能

// 这对库开发者特别重要
// Vue3 核心运行时只有 ~10KB (gzip)
```

---

## 响应式原理

### 响应式系统的核心概念

响应式系统本质上是一个**依赖收集 + 派发更新**的机制：

```
        ┌─────────────────────────────────────┐
        │           响应式数据                  │
        │  (getter/setter 或 Proxy)            │
        └─────────────────────────────────────┘
                    │
        ┌───────────┴───────────┐
        │                       │
        ▼                       ▼
   ┌─────────┐            ┌─────────┐
   │ getter  │            │ setter  │
   └─────────┘            └─────────┘
        │                       │
        ▼                       ▼
   ┌─────────┐            ┌─────────┐
   │收集依赖 │            │触发更新 │
   │  Dep    │            │  Notify │
   └─────────┘            └─────────┘
        │                       │
        ▼                       ▼
   ┌─────────┐            ┌─────────┐
   │ Watcher │            │ Watcher │
   │ (渲染函数)│            │ (回调)   │
   └─────────┘            └─────────┘
```

### Vue2: Object.defineProperty

#### 完整实现解析

```javascript
// 依赖收集器 - 每个 reactive 属性都有一个 Dep
class Dep {
  static target = null // 当前正在收集依赖的 Watcher

  constructor() {
    this.subs = [] // 存储所有依赖(Watcher)
  }

  // 添加依赖
  addSub(sub) {
    this.subs.push(sub)
  }

  // 移除依赖
  removeSub(sub) {
    const index = this.subs.indexOf(sub)
    if (index > -1) {
      this.subs.splice(index, 1)
    }
  }

  // 收集依赖
  depend() {
    if (Dep.target) {
      this.addSub(Dep.target)
    }
  }

  // 通知更新
  notify() {
    const subs = this.subs.slice()
    subs.forEach(sub => sub.update())
  }
}

// 观察者 - 可以是渲染函数或 watch 回调
class Watcher {
  constructor(vm, expOrFn, cb, options) {
    this.vm = vm
    this.getter = expOrFn
    this.cb = cb
    this.value = this.get() // 立即执行，触发依赖收集
  }

  // 执行 getter，收集依赖
  get() {
    Dep.target = this // 标记当前 Watcher
    try {
      this.value = this.getter.call(this.vm, this.vm)
    } finally {
      Dep.target = null // 重置
    }
  }

  // 响应更新
  update() {
    // 异步更新队列
    queueWatcher(this)
  }

  run() {
    const value = this.get()
    if (value !== this.value) {
      const oldValue = this.value
      this.value = value
      this.cb.call(this.vm, value, oldValue)
    }
  }
}

// 定义响应式属性
function defineReactive(obj, key, val) {
  const dep = new Dep() // 每个属性都有自己的 Dep

  // 递归处理嵌套对象
  let childOb = observe(val)

  Object.defineProperty(obj, key, {
    enumerable: true,
    configurable: true,
    get() {
      // 依赖收集
      if (Dep.target) {
        dep.depend()
        // 子对象也要收集依赖
        if (childOb) {
          childOb.dep.depend()
        }
      }
      return val
    },
    set(newVal) {
      if (newVal === val) return
      val = newVal
      // 新值也需要观察
      childOb = observe(newVal)
      // 通知更新
      dep.notify()
    }
  })
}

// 观察者工厂
function observe(value) {
  if (!isObject(value)) return null
  return new Observer(value)
}

class Observer {
  constructor(value) {
    this.value = value
    this.dep = new Dep() // 对象级别的依赖

    // 添加 __ob__ 属性，指向 Observer 实例
    Object.defineProperty(value, '__ob__', {
      value: this,
      enumerable: false
    })

    if (Array.isArray(value)) {
      // 数组特殊处理
      this.observeArray(value)
    } else {
      // 对象遍历
      this.walk(value)
    }
  }

  walk(obj) {
    Object.keys(obj).forEach(key => {
      defineReactive(obj, key, obj[key])
    })
  }

  observeArray(items) {
    items.forEach(item => observe(item))
  }
}
```

#### Vue2 响应式的局限性

```javascript
// 1. 无法检测对象属性的添加/删除
const vm = new Vue({
  data: {
    obj: { name: 'John' }
  }
})

vm.obj.newProp = 'value' // 不是响应式的！
Vue.set(vm.obj, 'newProp', 'value') // 必须使用 Vue.set

delete vm.obj.name // 不是响应式的！
Vue.delete(vm.obj, 'name') // 必须使用 Vue.delete

// 2. 无法检测数组索引直接赋值
const vm = new Vue({
  data: {
    arr: [1, 2, 3]
  }
})

vm.arr[0] = 100 // 不是响应式的！
Vue.set(vm.arr, 0, 100) // 必须使用 Vue.set

vm.arr.length = 0 // 不是响应式的！
vm.arr.splice(0) // 必须使用 splice

// 3. 初始化时就递归遍历所有属性
// 如果数据量大，会有性能问题
const vm = new Vue({
  data: {
    bigData: hugeObject // 初始化时就全部转换为 getter/setter
  }
})
```

#### Vue2 数组响应式 hack

由于 `Object.defineProperty` 无法拦截数组索引和 `length` 变化，Vue2 采用了**重写数组原型方法**的方式：

```javascript
const arrayProto = Array.prototype
const arrayMethods = Object.create(arrayProto)

const methodsToPatch = [
  'push', 'pop', 'shift', 'unshift',
  'splice', 'sort', 'reverse'
]

methodsToPatch.forEach(method => {
  const original = arrayProto[method]
  Object.defineProperty(arrayMethods, method, {
    value: function mutator(...args) {
      const result = original.apply(this, args)

      const ob = this.__ob__

      // 如果是新增元素的方法，需要对新元素进行响应式处理
      let inserted
      switch (method) {
        case 'push':
        case 'unshift':
          inserted = args
          break
        case 'splice':
          inserted = args.slice(2)
          break
      }
      if (inserted) ob.observeArray(inserted)

      // 触发更新
      ob.dep.notify()

      return result
    }
  })
})

// 在 Observer 中应用
class Observer {
  constructor(value) {
    // ...
    if (Array.isArray(value)) {
      // 将数组的原型指向重写后的方法
      value.__proto__ = arrayMethods
      this.observeArray(value)
    }
  }
}
```

**数组方法响应式支持情况：**

| 方法 | 是否响应式 | 说明 |
|------|-----------|------|
| push() | ✅ | 支持新增元素响应式 |
| pop() | ✅ | - |
| shift() | ✅ | - |
| unshift() | ✅ | 支持新增元素响应式 |
| splice() | ✅ | 支持新增元素响应式 |
| sort() | ✅ | - |
| reverse() | ✅ | - |
| filter() | ❌ | 返回新数组，不修改原数组 |
| map() | ❌ | 返回新数组 |
| arr[index] = x | ❌ | 索引赋值不支持 |
| arr.length = x | ❌ | 长度修改不支持 |

### Vue3: Proxy

#### 完整实现解析

Vue3 使用 ES6 Proxy 实现响应式，Proxy 可以拦截对象的所有操作：

```javascript
// 依赖映射表 - 存储所有依赖关系
const targetMap = new WeakMap()
let activeEffect = null // 当前正在执行的副作用

// 依赖收集
function track(target, key) {
  if (!activeEffect) return

  // 获取目标的依赖映射
  let depsMap = targetMap.get(target)
  if (!depsMap) {
    targetMap.set(target, (depsMap = new Map()))
  }

  // 获取属性的依赖集合
  let dep = depsMap.get(key)
  if (!dep) {
    depsMap.set(key, (dep = new Set()))
  }

  // 添加当前副作用
  dep.add(activeEffect)
}

// 触发更新
function trigger(target, key) {
  const depsMap = targetMap.get(target)
  if (!depsMap) return

  const dep = depsMap.get(key)
  if (dep) {
    dep.forEach(effect => effect())
  }
}

// 副作用函数
function effect(fn) {
  activeEffect = fn
  fn() // 执行时收集依赖
  activeEffect = null
}

// 响应式转换
const reactive = (target) => {
  return new Proxy(target, {
    // 拦截读取操作
    get(target, key, receiver) {
      const result = Reflect.get(target, key, receiver)

      // 依赖收集
      track(target, key)

      // 懒响应式：只有访问时才转换嵌套对象
      if (typeof result === 'object' && result !== null) {
        return reactive(result)
      }

      return result
    },

    // 拦截设置操作
    set(target, key, value, receiver) {
      const oldValue = target[key]

      // 判断是新增还是修改
      const hadKey = Object.prototype.hasOwnProperty.call(target, key)

      const result = Reflect.set(target, key, value, receiver)

      if (!hadKey) {
        // 新增属性 - 触发 ADD 类型更新
        trigger(target, key, 'ADD')
      } else if (oldValue !== value) {
        // 修改属性 - 触发 SET 类型更新
        trigger(target, key, 'SET')
      }

      return result
    },

    // 拦截删除操作
    deleteProperty(target, key) {
      const hadKey = Object.prototype.hasOwnProperty.call(target, key)
      const result = Reflect.deleteProperty(target, key)

      if (hadKey) {
        trigger(target, key, 'DELETE')
      }

      return result
    },

    // 拦截 in 操作符
    has(target, key) {
      track(target, key)
      return Reflect.has(target, key)
    },

    // 拦截 Object.keys 等
    ownKeys(target) {
      track(target, Symbol('iterate'))
      return Reflect.ownKeys(target)
    }
  })
}
```

#### Proxy 的核心优势

```javascript
const state = reactive({
  arr: [1, 2, 3],
  obj: { name: 'John' }
})

// ✅ 1. 可以检测属性添加
state.obj.newProp = 'value' // 响应式！
// Vue2 需要使用 Vue.set

// ✅ 2. 可以检测属性删除
delete state.obj.name // 响应式！
// Vue2 需要使用 Vue.delete

// ✅ 3. 可以检测数组索引
state.arr[0] = 100 // 响应式！
// Vue2 不支持

// ✅ 4. 可以检测数组长度
state.arr.length = 0 // 响应式！
// Vue2 不支持

// ✅ 5. 懒响应式 - 按需转换
const bigData = reactive({
  nested: {
    deep: {
      data: hugeArray // 只有访问时才转换为响应式
    }
  }
})
// Vue2 初始化时就会递归转换所有属性

// ✅ 6. 支持 Map、Set、WeakMap、WeakSet
const collection = reactive(new Map())
collection.set('key', 'value') // 响应式！
// Vue2 完全不支持
```

#### Proxy vs Object.defineProperty 对比

| 特性 | Object.defineProperty | Proxy |
|------|----------------------|-------|
| 属性添加 | ❌ 需要额外API | ✅ 自动检测 |
| 属性删除 | ❌ 需要额外API | ✅ 自动检测 |
| 数组索引 | ❌ 不支持 | ✅ 支持 |
| 数组长度 | ❌ 不支持 | ✅ 支持 |
| 嵌套对象 | 初始化时递归转换 | 访问时懒转换 |
| Map/Set | ❌ 不支持 | ✅ 支持 |
| 性能 | 较差 | 更好 |
| 浏览器兼容 | IE9+ | 不支持IE |

#### 懒响应式的性能优势

```javascript
// Vue2 - 初始化时全部转换
const vm = new Vue({
  data: {
    hugeArray: new Array(10000).fill({ /* 复杂对象 */ })
    // 初始化时就要递归转换 10000 个对象，性能开销大
  }
})

// Vue3 - 懒响应式
const state = reactive({
  hugeArray: new Array(10000).fill({ /* 复杂对象 */ })
  // 初始化时不转换，只有访问时才转换
})

// 只有访问到的元素才会被转换
state.hugeArray[0] // 只有第 0 个元素被转换
state.hugeArray.slice(0, 10) // 只有前 10 个元素被转换
```

### Ref vs Reactive 深度对比

#### 基本使用

```javascript
import { ref, reactive, toRef, toRefs, shallowRef, shallowReactive } from 'vue'

// ref: 用于基本类型，也可用于对象
const count = ref(0)
const user = ref({ name: 'John' })
console.log(count.value) // 需要 .value
console.log(user.value.name) // 对象也需要 .value

// reactive: 只能用于对象类型
const state = reactive({
  count: 0,
  user: { name: 'John' }
})
console.log(state.count) // 不需要 .value
```

#### ref 的实现原理

```javascript
class RefImpl {
  private _value
  public dep = new Set()

  constructor(value) {
    this._value = value
  }

  get value() {
    // 依赖收集
    trackRefValue(this)
    return this._value
  }

  set value(newVal) {
    if (Object.is(newVal, this._value)) return
    this._value = newVal
    // 触发更新
    triggerRefValue(this)
  }
}

function ref(value) {
  return new RefImpl(value)
}
```

#### 何时使用 ref vs reactive

| 场景 | 推荐 | 原因 |
|------|------|------|
| 基本类型 | ref | reactive 不支持基本类型 |
| 单个对象 | ref 或 reactive | 都可以，ref 需要 .value |
| 多个相关属性 | reactive | 不需要 .value，更自然 |
| 需要重新赋值整个对象 | ref | reactive 会丢失响应性 |
| 解构后需要保持响应性 | ref + toRefs | reactive 解构会丢失响应性 |
| 组合式函数返回值 | ref | 调用方可以选择是否需要 .value |

#### reactive 解构丢失响应性的问题

```javascript
const state = reactive({
  count: 0,
  name: 'John'
})

// ❌ 错误：解构后失去响应性
let { count, name } = state
count++ // 不会触发更新！因为 count 是普通变量

// ✅ 正确：使用 toRefs
const { count, name } = toRefs(state)
count.value++ // 会触发更新

// ✅ 或者使用 toRef 获取单个属性
const countRef = toRef(state, 'count')
countRef.value++
```

#### ref 重新赋值 vs reactive 重新赋值

```javascript
// ref - 可以重新赋值整个对象
const user = ref({ name: 'John' })
user.value = { name: 'Jane' } // ✅ 响应性保持

// reactive - 不能重新赋值整个对象
const state = reactive({ name: 'John' })
state = { name: 'Jane' } // ❌ 失去响应性！
// state 指向了新的普通对象，原来的 Proxy 失效

// 如果需要重新赋值，应该：
// 方案1：使用 ref
const stateRef = ref({ name: 'John' })
stateRef.value = { name: 'Jane' } // ✅

// 方案2：使用 Object.assign
Object.assign(state, { name: 'Jane' }) // ✅
```

#### shallowRef 和 shallowReactive

```javascript
import { shallowRef, shallowReactive, triggerRef } from 'vue'

// shallowRef: 只有 .value 是响应式的，嵌套对象不是
const shallow = shallowRef({ nested: { count: 0 } })
shallow.value = { nested: { count: 1 } } // ✅ 触发更新
shallow.value.nested.count = 2 // ❌ 不触发更新

// 如果需要手动触发更新
shallow.value.nested.count = 2
triggerRef(shallow) // 手动触发

// shallowReactive: 只有顶层属性是响应式的
const shallowState = shallowReactive({
  count: 0,
  nested: { value: 1 }
})
shallowState.count++ // ✅ 触发更新
shallowState.nested.value++ // ❌ 不触发更新

// 使用场景：大型不可变数据结构、性能敏感场景
```

---

## 虚拟DOM与Diff算法

### 为什么需要虚拟DOM？

```javascript
// 直接操作 DOM 的代价
document.getElementById('app').innerHTML = `
  <div>
    <span>${state.name}</span>
    <span>${state.age}</span>
  </div>
`
// 每次状态变化都要重新创建 DOM，性能差

// 虚拟DOM 的优势
// 1. 批量更新：多次状态变化合并为一次 DOM 更新
// 2. 差异更新：只更新变化的部分
// 3. 跨平台：可以渲染到 DOM、Canvas、Native 等
```

### VNode 结构详解

```javascript
// Vue3 的 VNode 结构
const vnode = {
  // 节点类型：字符串(原生元素)、对象(组件)、Symbol(注释/文本等)
  type: 'div',

  // 节点属性
  props: {
    id: 'app',
    class: 'container',
    onClick: handler
  },

  // 子节点：字符串、数组、VNode
  children: [
    { type: 'span', children: 'Hello' }
  ],

  // 用于 diff 的标识
  key: null,  // 列表渲染的 key
  ref: null,  // 模板引用

  // 内部属性
  shapeFlag: 0,   // 节点类型标志位
  patchFlag: 0,   // 更新类型标志位 (Vue3 编译优化)
  dynamicProps: null, // 动态属性列表

  // 组件特有属性
  component: null, // 组件实例
  suspense: null,  // suspense 相关

  // DOM 引用
  el: null,        // 对应的真实 DOM
  anchor: null,    // 锚点(用于 Fragment)
}

// shapeFlag 标志位
const enum ShapeFlags {
  ELEMENT = 1,           // 原生元素
  STATEFUL_COMPONENT = 1 << 1,  // 有状态组件
  FUNCTIONAL_COMPONENT = 1 << 2, // 函数式组件
  TEXT_CHILDREN = 1 << 3,  // 子节点是文本
  ARRAY_CHILDREN = 1 << 4, // 子节点是数组
  SLOTS_CHILDREN = 1 << 5, // 子节点是插槽
  COMPONENT = ShapeFlags.STATEFUL_COMPONENT | ShapeFlags.FUNCTIONAL_COMPONENT
}
```

### Diff 算法核心思想

Diff 算法的目标是：**用最少的操作，把旧 DOM 树转换为新 DOM 树**

**三步走策略：**

1. **同层比较** - 只比较同一层级节点，不跨层级
2. **类型判断** - 不同类型直接替换，不深度比较
3. **key 标识** - 通过 key 复用节点，减少创建/销毁

```
        旧树                    新树
          A                       A
        / | \                   / | \
       B  C  D                 B  C  E
          |                        |
          E                        F

同层比较：A 和 A 比较，B 和 B 比较，C 和 C 比较...
类型相同则更新属性，不同则替换
通过 key 判断 D 和 E 是否是同一个节点
```

### Vue2 的 Double Diff (双端比较)

Vue2 使用四个指针，同时从两端向中间比较：

```
旧子节点列表: [A, B, C, D, E]
新子节点列表: [A, C, D, B, E]

初始状态：
旧: [A, B, C, D, E]
    ↑           ↑
  oldStart   oldEnd

新: [A, C, D, B, E]
    ↑           ↑
  newStart   newEnd

比较顺序：
1. oldStart vs newStart (头头)
2. oldEnd vs newEnd (尾尾)
3. oldStart vs newEnd (头尾)
4. oldEnd vs newStart (尾头)
5. 都不匹配，用 key 查找
```

```javascript
function updateChildren(parentElm, oldCh, newCh) {
  let oldStartIdx = 0
  let oldEndIdx = oldCh.length - 1
  let newStartIdx = 0
  let newEndIdx = newCh.length - 1

  let oldStartVnode = oldCh[oldStartIdx]
  let oldEndVnode = oldCh[oldEndIdx]
  let newStartVnode = newCh[newStartIdx]
  let newEndVnode = newCh[newEndIdx]

  // 旧节点 key -> index 映射，用于快速查找
  const oldKeyToIdx = createKeyToOldIdx(oldCh, oldStartIdx, oldEndIdx)

  while (oldStartIdx <= oldEndIdx && newStartIdx <= newEndIdx) {
    if (isUndef(oldStartVnode)) {
      // 旧头节点已被移动，跳过
      oldStartVnode = oldCh[++oldStartIdx]
    } else if (isUndef(oldEndVnode)) {
      // 旧尾节点已被移动，跳过
      oldEndVnode = oldCh[--oldEndIdx]
    } else if (sameVnode(oldStartVnode, newStartVnode)) {
      // 头头匹配：位置不变，更新内容
      patchVnode(oldStartVnode, newStartVnode)
      oldStartVnode = oldCh[++oldStartIdx]
      newStartVnode = newCh[++newStartIdx]
    } else if (sameVnode(oldEndVnode, newEndVnode)) {
      // 尾尾匹配：位置不变，更新内容
      patchVnode(oldEndVnode, newEndVnode)
      oldEndVnode = oldCh[--oldEndIdx]
      newEndVnode = newCh[--newEndIdx]
    } else if (sameVnode(oldStartVnode, newEndVnode)) {
      // 头尾匹配：移动到末尾
      patchVnode(oldStartVnode, newEndVnode)
      parentElm.insertBefore(oldStartVnode.elm, oldEndVnode.elm.nextSibling)
      oldStartVnode = oldCh[++oldStartIdx]
      newEndVnode = newCh[--newEndIdx]
    } else if (sameVnode(oldEndVnode, newStartVnode)) {
      // 尾头匹配：移动到开头
      patchVnode(oldEndVnode, newStartVnode)
      parentElm.insertBefore(oldEndVnode.elm, oldStartVnode.elm)
      oldEndVnode = oldCh[--oldEndIdx]
      newStartVnode = newCh[++newStartIdx]
    } else {
      // 都不匹配，用 key 查找
      const idxInOld = oldKeyToIdx[newStartVnode.key]
      if (isUndef(idxInOld)) {
        // 新节点，创建并插入
        createElm(newStartVnode, parentElm, oldStartVnode.elm)
      } else {
        // 找到了，移动并更新
        const vnodeToMove = oldCh[idxInOld]
        patchVnode(vnodeToMove, newStartVnode)
        oldCh[idxInOld] = undefined // 标记为已移动
        parentElm.insertBefore(vnodeToMove.elm, oldStartVnode.elm)
      }
      newStartVnode = newCh[++newStartIdx]
    }
  }

  // 处理剩余节点
  if (oldStartIdx > oldEndIdx) {
    // 旧节点处理完了，批量添加新节点
    const refElm = isUndef(newCh[newEndIdx + 1]) ? null : newCh[newEndIdx + 1].elm
    addVnodes(parentElm, refElm, newCh, newStartIdx, newEndIdx)
  } else if (newStartIdx > newEndIdx) {
    // 新节点处理完了，批量删除旧节点
    removeVnodes(oldCh, oldStartIdx, oldEndIdx)
  }
}

// 判断两个节点是否相同
function sameVnode(a, b) {
  return (
    a.key === b.key &&  // key 相同
    a.tag === b.tag &&  // 标签名相同
    a.isComment === b.isComment && // 是否注释节点
    isDef(a.data) === isDef(b.data) // data 是否都定义了
  )
}
```

**双端比较的优缺点：**

| 优点 | 缺点 |
|------|------|
| 首尾匹配效率高 | 乱序时需要 key 查找 |
| 减少移动操作 | 复杂度 O(n) 但常数较大 |
| 实现相对简单 | 最优解不一定 |

### Vue3 的 LIS Diff (最长递增子序列)

Vue3 对 Diff 算法进行了重大优化，使用最长递增子序列减少 DOM 移动操作。

#### 核心优化点

```
1. 预处理：从两端去除相同节点
2. 简单序列：快速处理新增/删除
3. 最长递增子序列：最小化移动操作
```

#### 算法图解

```
旧子节点: [a, b, c, d, e, f, g]
新子节点: [a, b, e, d, c, h, f, g]

步骤1：预处理 - 去除首尾相同节点
旧: [a, b, c, d, e, f, g]  → 中间: [c, d, e]
新: [a, b, e, d, c, h, f, g]  → 中间: [e, d, c, h]

步骤2：建立映射
旧节点索引: c→0, d→1, e→2
新节点序列: [e, d, c, h]
索引映射: [2, 1, 0, -1]  (h 不在旧节点中，为 -1)

步骤3：求最长递增子序列 (LIS)
序列: [2, 1, 0, -1]
LIS: [2] 或 [1] 或 [0] (任一长度为1的递增序列)
假设取 [1] (即 d)，则 d 不动

步骤4：移动其他节点
e: 移动到 d 前面
c: 移动到 h 前面
h: 新创建
```

#### 完整实现

```javascript
function updateChildren(n1, n2, container) {
  const oldChildren = n1.children
  const newChildren = n2.children

  // 旧子节点指针
  let oldStartIdx = 0
  let oldEndIdx = oldChildren.length - 1

  // 新子节点指针
  let newStartIdx = 0
  let newEndIdx = newChildren.length - 1

  // 预处理：从两端去除相同节点
  // 头部相同
  while (oldStartIdx <= oldEndIdx && newStartIdx <= newEndIdx) {
    if (isSameVNodeType(oldChildren[oldStartIdx], newChildren[newStartIdx])) {
      patch(oldChildren[oldStartIdx], newChildren[newStartIdx], container)
      oldStartIdx++
      newStartIdx++
    } else {
      break
    }
  }

  // 尾部相同
  while (oldStartIdx <= oldEndIdx && newStartIdx <= newEndIdx) {
    if (isSameVNodeType(oldChildren[oldEndIdx], newChildren[newEndIdx])) {
      patch(oldChildren[oldEndIdx], newChildren[newEndIdx], container)
      oldEndIdx--
      newEndIdx--
    } else {
      break
    }
  }

  // 简单序列：新增
  if (oldStartIdx > oldEndIdx) {
    if (newStartIdx <= newEndIdx) {
      for (let i = newStartIdx; i <= newEndIdx; i++) {
        patch(null, newChildren[i], container)
      }
    }
    return
  }

  // 简单序列：删除
  if (newStartIdx > newEndIdx) {
    for (let i = oldStartIdx; i <= oldEndIdx; i++) {
      unmount(oldChildren[i])
    }
    return
  }

  // 复杂序列：使用 LIS 优化
  const oldLength = oldEndIdx - oldStartIdx + 1
  const newLength = newEndIdx - newStartIdx + 1

  // 建立 key -> index 映射
  const oldKeyToNewIndexMap = new Map()
  for (let i = oldStartIdx; i <= oldEndIdx; i++) {
    oldKeyToNewIndexMap.set(oldChildren[i].key, i)
  }

  // 新节点在旧节点中的位置数组
  const newIndexToOldIndexMap = new Array(newLength).fill(-1)

  let moved = false
  let maxNewIndexSoFar = 0

  // 遍历新节点，建立映射关系
  for (let i = 0; i < newLength; i++) {
    const newChild = newChildren[newStartIdx + i]
    const oldIndex = oldKeyToNewIndexMap.get(newChild.key)

    if (oldIndex !== undefined) {
      newIndexToOldIndexMap[i] = oldIndex
      patch(oldChildren[oldIndex], newChild, container)

      if (oldIndex < maxNewIndexSoFar) {
        moved = true
      } else {
        maxNewIndexSoFar = oldIndex
      }
    }
  }

  // 计算 LIS
  const increasingNewIndexSequence = moved
    ? getSequence(newIndexToOldIndexMap)
    : []

  // 移动节点
  let j = increasingNewIndexSequence.length - 1
  for (let i = newLength - 1; i >= 0; i--) {
    const nextPos = newStartIdx + i
    const newChild = newChildren[nextPos]

    if (newIndexToOldIndexMap[i] === -1) {
      // 新节点
      patch(null, newChild, container)
    } else if (moved) {
      // 检查是否需要移动
      if (j < 0 || i !== increasingNewIndexSequence[j]) {
        move(newChild, container)
      } else {
        j--
      }
    }
  }
}

// 最长递增子序列 - O(n log n)
function getSequence(arr) {
  const result = [0]
  const p = arr.slice() // 前驱节点索引

  for (let i = 0; i < arr.length; i++) {
    const arrI = arr[i]
    if (arrI !== 0) {
      const j = result[result.length - 1]
      if (arr[j] < arrI) {
        p[i] = j
        result.push(i)
        continue
      }

      // 二分查找插入位置
      let left = 0, right = result.length - 1
      while (left < right) {
        const mid = (left + right) >> 1
        if (arr[result[mid]] < arrI) {
          left = mid + 1
        } else {
          right = mid
        }
      }

      if (arrI < arr[result[left]]) {
        if (left > 0) p[i] = result[left - 1]
        result[left] = i
      }
    }
  }

  // 回溯修正结果
  let i = result.length
  let last = result[i - 1]
  while (i-- > 0) {
    result[i] = last
    last = p[last]
  }

  return result
}
```

#### Vue2 vs Vue3 Diff 对比

| 特性 | Vue2 双端比较 | Vue3 LIS |
|------|--------------|----------|
| 预处理 | 无 | 去除首尾相同节点 |
| 移动策略 | 头尾匹配 | 最小移动次数 |
| 时间复杂度 | O(n) | O(n log n) |
| 最优性 | 不一定最优 | 保证移动次数最少 |
| 空间复杂度 | O(1) | O(n) |

#### 示例：为什么 LIS 更优

```
旧: [a, b, c, d, e]
新: [a, e, b, c, d]

Vue2 双端比较：
1. 头头：a == a ✓
2. 尾尾：e != d ✗
3. 头尾：b != d ✗
4. 尾头：e == e ✓，移动 e 到 b 前面
结果：移动 1 次

Vue3 LIS：
1. 预处理：去除首尾 a
   旧: [b, c, d, e]
   新: [e, b, c, d]
2. 索引映射：[e→3, b→0, c→1, d→2] → [3, 0, 1, 2]
3. LIS: [0, 1, 2] (即 b, c, d)
4. 只移动 e 到 b 前面
结果：移动 1 次

复杂场景下 LIS 优势明显：
旧: [a, b, c, d, e, f, g]
新: [a, d, e, b, c, f, g]

Vue2 需要多次移动
Vue3 只需移动 d, e 到正确位置
```

### Vue3 编译优化 - Patch Flags

Vue3 在编译时会对模板进行静态分析，标记动态内容，更新时只检查标记的部分。

#### 编译对比

```vue
<!-- 模板 -->
<div>
  <span class="static">静态内容</span>
  <span :class="dynamicClass">{{ message }}</span>
</div>
```

```javascript
// Vue2 渲染函数 - 无优化
function render() {
  with(this) {
    return _c('div', [
      _c('span', { staticClass: 'static' }, [_v("静态内容")]),
      _c('span', { class: dynamicClass }, [_v(_s(message))])
    ])
  }
}
// 更新时：遍历整个 vnode 树检查所有节点

// Vue3 渲染函数 - Patch Flags 优化
import { createElementVNode as _createElementVNode, toDisplayString as _toDisplayString, openBlock as _openBlock, createElementBlock as _createElementBlock } from "vue"

export function render(_ctx, _cache, $props, $setup, $data, $options) {
  return (
    _openBlock(),
    _createElementBlock("div", null, [
      // 静态节点 - 没有标记，永不更新
      _createElementVNode("span", { class: "static" }, "静态内容"),
      // 动态节点 - 标记 TEXT | CLASS
      _createElementVNode("span", {
        class: _ctx.dynamicClass
      }, _toDisplayString(_ctx.message), 3 /* TEXT | CLASS */)
    ])
  )
}
```

#### Patch Flags 枚举

```javascript
export const enum PatchFlags {
  TEXT = 1,              // 动态文本内容
  CLASS = 1 << 1,        // 动态 class
  STYLE = 1 << 2,        // 动态 style
  PROPS = 1 << 3,        // 动态属性（除 class/style）
  FULL_PROPS = 1 << 4,   // 有动态 key 的属性
  HYDRATE_EVENTS = 1 << 5, // 有事件监听器
  STABLE_FRAGMENT = 1 << 6, // Fragment 子节点顺序稳定
  KEYED_FRAGMENT = 1 << 7,  // 带有 key 的 Fragment
  UNKEYED_FRAGMENT = 1 << 8, // 不带 key 的 Fragment
  NEED_PATCH = 1 << 9,   // 只需要非 props 补丁
  DYNAMIC_SLOTS = 1 << 10, // 动态插槽
  HOISTED = -1,          // 静态提升的节点
  BAIL = -2              // 退出优化模式
}

// 位运算组合多个标记
const flags = PatchFlags.TEXT | PatchFlags.CLASS // 3
```

#### 静态提升 (Static Hoisting)

```vue
<!-- 模板 -->
<div>
  <p class="static">这段文字永远不会改变</p>
  <p>{{ dynamic }}</p>
</div>
```

```javascript
// 编译结果 - 静态节点提升到渲染函数外
// 只创建一次，后续渲染直接复用
const _hoisted_1 = /*#__PURE__*/_createElementVNode("p",
  { class: "static" },
  "这段文字永远不会改变"
)

export function render(_ctx, _cache) {
  return (
    _openBlock(),
    _createElementBlock("div", null, [
      _hoisted_1, // 直接复用
      _createElementVNode("p", null, _toDisplayString(_ctx.dynamic), 1 /* TEXT */)
    ])
  )
}
```

#### 事件缓存

```vue
<!-- 模板 -->
<button @click="handleClick">Click me</button>
```

```javascript
// Vue2 - 每次渲染创建新函数
function render() {
  return _c('button', { on: { click: handleClick } }, ['Click me'])
}

// Vue3 - 缓存事件处理函数
export function render(_ctx, _cache) {
  return (
    _openBlock(),
    _createElementBlock("button", {
      onClick: _cache[0] || (
        _setBlockTracking(-1),
        _cache[0] = (...args) => (_ctx.handleClick && _ctx.handleClick(...args)),
        _setBlockTracking(1),
        _cache[0]
      )
    }, "Click me")
  )
}
// 第一次渲染后缓存，后续直接使用缓存
```

#### 性能提升总结

| 优化技术 | 效果 |
|----------|------|
| Patch Flags | 更新时跳过静态节点 |
| 静态提升 | 减少创建 VNode 开销 |
| 事件缓存 | 避免不必要的重渲染 |
| Block Tree | 扁平化更新路径 |

```javascript
// Vue3 更新时的优化路径
// 假设有 1000 个节点，只有 1 个动态
// Vue2: 检查 1000 个节点
// Vue3: 只检查 1 个标记的节点

// 复杂模板对比
// 模板有 100 个节点，5 个动态
// Vue2: diff 100 个节点
// Vue3: diff 5 个节点 + 静态节点直接跳过
```

---

## 组件设计模式

### 组件通信方式全览

```
┌─────────────────────────────────────────────────────────────┐
│                        组件通信方式                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  父 → 子          Props, v-model, refs                      │
│  子 → 父          Emit, v-model, callback props             │
│  兄弟组件          Event Bus(Vue2), 状态管理, 父组件中转      │
│  跨层级           Provide/Inject, 状态管理, $attrs          │
│  任意组件          Pinia/Vuex                                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Props 传递详解

```vue
<!-- 父组件 -->
<template>
  <ChildComponent
    :title="pageTitle"
    :items="filteredItems"
    @update="handleUpdate"
  />
</template>

<!-- 子组件 -->
<script setup>
// Vue3 的 defineProps 是编译器宏，无需导入
const props = defineProps({
  title: {
    type: String,
    required: true,
    validator: (value) => value.length > 0 // 自定义验证
  },
  items: {
    type: Array,
    default: () => [] // 对象/数组默认值必须是工厂函数
  },
  count: {
    type: Number,
    default: 0
  }
})

// 使用 toRefs 解构保持响应性
const { title, items } = toRefs(props)

// 或使用 computed 获取
const computedTitle = computed(() => props.title.toUpperCase())

const emit = defineEmits(['update'])

const handleClick = () => {
  emit('update', newValue)
}
</script>
```

#### Props 最佳实践

```javascript
// ✅ 好的做法：明确的类型和验证
defineProps({
  user: {
    type: Object as PropType<{ name: string; age: number }>,
    required: true
  },
  callback: {
    type: Function as PropType<(result: string) => void>,
    default: () => {}
  }
})

// ❌ 避免：直接修改 props
props.title = 'new title' // 警告！不应该直接修改

// ✅ 正确：使用 computed 或 emit
const localTitle = computed(() => props.title)
emit('update:title', 'new title')
```

### v-model 详解

Vue3 的 v-model 是一个语法糖，本质上是 prop + emit 的组合：

```vue
<!-- 使用 v-model -->
<CustomInput v-model="searchText" />

<!-- 等价于 -->
<CustomInput
  :modelValue="searchText"
  @update:modelValue="newValue => searchText = newValue"
/>

<!-- Vue3 支持多个 v-model -->
<UserForm
  v-model:firstName="firstName"
  v-model:lastName="lastName"
/>
```

#### 自定义输入组件

```vue
<!-- CustomInput.vue -->
<template>
  <input
    :value="modelValue"
    @input="$emit('update:modelValue', $event.target.value)"
  />
</template>

<script setup>
defineProps(['modelValue'])
defineEmits(['update:modelValue'])
</script>
```

#### 自定义 v-model 参数

```vue
<!-- UserForm.vue -->
<template>
  <form>
    <input
      :value="firstName"
      @input="$emit('update:firstName', $event.target.value)"
    />
    <input
      :value="lastName"
      @input="$emit('update:lastName', $event.target.value)"
    />
  </form>
</template>

<script setup>
defineProps({
  firstName: String,
  lastName: String
})

defineEmits(['update:firstName', 'update:lastName'])
</script>
```

#### 自定义 v-model 修饰符

```vue
<!-- 使用自定义修饰符 -->
<MyInput v-model.capitalize="text" />

<!-- MyInput.vue -->
<script setup>
const props = defineProps({
  modelValue: String,
  modelModifiers: { default: () => ({}) }
})

const emit = defineEmits(['update:modelValue'])

function handleInput(e) {
  let value = e.target.value

  // 检查修饰符
  if (props.modelModifiers.capitalize) {
    value = value.charAt(0).toUpperCase() + value.slice(1)
  }

  emit('update:modelValue', value)
}
</script>
```

#### Vue2 vs Vue3 v-model 对比

| 特性 | Vue2 | Vue3 |
|------|------|------|
| 默认 prop | value | modelValue |
| 默认事件 | input | update:modelValue |
| 多个 v-model | 不支持 | 支持 v-model:xxx |
| 修饰符 | .trim/.number/.lazy | 支持自定义修饰符 |

### 依赖注入 (Provide/Inject) 详解

Provide/Inject 用于跨层级组件通信，避免 props 逐层传递。

```javascript
// 祖先组件 - 提供数据
import { provide, ref, readonly, computed } from 'vue'

// 方式1：直接提供值
provide('staticValue', 'hello')

// 方式2：提供响应式值（推荐 readonly）
const theme = ref('dark')
provide('theme', readonly(theme))

// 方式3：提供计算属性
const isDark = computed(() => theme.value === 'dark')
provide('isDark', isDark)

// 方式4：提供修改方法（控制修改权限）
provide('updateTheme', (newTheme) => {
  theme.value = newTheme
})

// 方式5：提供完整的服务
provide('themeService', {
  theme: readonly(theme),
  isDark,
  toggle: () => {
    theme.value = theme.value === 'dark' ? 'light' : 'dark'
  }
})
```

```javascript
// 后代组件 - 注入数据
import { inject, computed } from 'vue'

// 基本注入
const theme = inject('theme', 'light') // 第二个参数是默认值

// 注入服务
const themeService = inject('themeService')

// 使用
console.log(themeService.theme.value)
themeService.toggle()

// 响应式使用
const isDark = computed(() => themeService.isDark.value)
```

#### 使用 Symbol 避免命名冲突

```javascript
// keys.js - 集中管理注入 key
export const ThemeKey = Symbol('theme')
export const UserKey = Symbol('user')

// 祖先组件
import { ThemeKey } from './keys'
provide(ThemeKey, themeService)

// 后代组件
import { ThemeKey } from './keys'
const themeService = inject(ThemeKey)
```

#### 与 TypeScript 配合

```typescript
// types.ts
import type { InjectionKey, Ref } from 'vue'

export interface ThemeService {
  theme: Ref<string>
  toggle: () => void
}

export const ThemeKey: InjectionKey<ThemeService> = Symbol('theme')

// 使用时自动获得类型提示
const themeService = inject(ThemeKey)! // 非空断言
themeService.toggle() // 有类型提示
```

### 插槽模式详解

插槽是 Vue 的内容分发机制，让组件更灵活。

#### 默认插槽

```vue
<!-- Card.vue -->
<template>
  <div class="card">
    <slot>默认内容</slot>
  </div>
</template>

<!-- 使用 -->
<Card>自定义内容</Card>
```

#### 具名插槽

```vue
<!-- Layout.vue -->
<template>
  <div class="layout">
    <header>
      <slot name="header"></slot>
    </header>
    <main>
      <slot></slot> <!-- 默认插槽 -->
    </main>
    <footer>
      <slot name="footer"></slot>
    </footer>
  </div>
</template>

<!-- 使用 -->
<Layout>
  <template #header>
    <h1>页面标题</h1>
  </template>

  <p>主要内容</p>
  <!-- 等价于 <template #default><p>主要内容</p></template> -->

  <template #footer>
    <p>页脚信息</p>
  </template>
</Layout>
```

#### 作用域插槽

作用域插槽允许子组件向插槽传递数据：

```vue
<!-- List.vue -->
<template>
  <ul>
    <li v-for="(item, index) in items" :key="item.id">
      <slot :item="item" :index="index" :remove="() => removeItem(index)">
        <!-- 默认渲染 -->
        {{ item.name }}
      </slot>
    </li>
  </ul>
</template>

<script setup>
defineProps({ items: Array })
const emit = defineEmits(['remove'])

const removeItem = (index) => {
  emit('remove', index)
}
</script>

<!-- 使用1：默认渲染 -->
<List :items="users" />

<!-- 使用2：自定义渲染 -->
<List :items="users">
  <template #default="{ item, index, remove }">
    <span class="index">{{ index + 1 }}</span>
    <span class="name">{{ item.name }}</span>
    <button @click="remove">删除</button>
  </template>
</List>

<!-- 使用3：解构 + 重命名 -->
<List :items="users">
  <template #default="{ item: user, index: i }">
    <div>{{ i }}: {{ user.name }}</div>
  </template>
</List>
```

#### 高级插槽模式：渲染函数

```vue
<!-- DataTable.vue -->
<script setup>
import { useSlots, computed } from 'vue'

const props = defineProps({
  columns: Array,
  data: Array
})

const slots = useSlots()

// 检查是否有自定义列渲染
const hasCustomCell = (column) => {
  return slots[`cell-${column.key}`]
}
</script>

<template>
  <table>
    <thead>
      <tr>
        <th v-for="col in columns" :key="col.key">{{ col.title }}</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="(row, index) in data" :key="index">
        <td v-for="col in columns" :key="col.key">
          <!-- 使用自定义插槽或默认渲染 -->
          <slot
            v-if="hasCustomCell(col)"
            :name="`cell-${col.key}`"
            :row="row"
            :value="row[col.key]"
          />
          <template v-else>{{ row[col.key] }}</template>
        </td>
      </tr>
    </tbody>
  </table>
</template>

<!-- 使用 -->
<DataTable :columns="columns" :data="users">
  <template #cell-avatar="{ row }">
    <img :src="row.avatar" :alt="row.name" />
  </template>
  <template #cell-actions="{ row }">
    <button @click="edit(row)">编辑</button>
    <button @click="delete(row)">删除</button>
  </template>
</DataTable>
```

### Composables - 组合式函数

Composables 是 Vue3 中复用逻辑的推荐方式，替代 Vue2 的 mixins。

#### 为什么不用 Mixins？

```javascript
// Vue2 Mixin 的问题
const mixinA = {
  data() { return { count: 0 } },
  methods: { increment() { this.count++ } }
}

const mixinB = {
  data() { return { count: 10 } }, // 命名冲突！
  methods: { increment() { /* 不同实现 */ } } // 被覆盖
}

// 使用组件时不知道 count 来自哪个 mixin
// 调试困难，不知道方法来自哪里
```

#### Composables 的优势

```javascript
// 1. 数据来源清晰
const { count, increment } = useCounter()
const { user, login } = useUser()
// 清楚地知道每个变量来自哪个 composable

// 2. 没有命名冲突
const { count: counterA } = useCounter()
const { count: counterB } = useCounter()
// 可以重命名避免冲突

// 3. 可以访问组件状态
const { search } = useSearch(props.userId) // 可以传参
```

#### 实用 Composables 示例

**1. useMouse - 鼠标位置追踪**

```javascript
import { ref, onMounted, onUnmounted } from 'vue'

export function useMouse() {
  const x = ref(0)
  const y = ref(0)

  function update(e) {
    x.value = e.clientX
    y.value = e.clientY
  }

  onMounted(() => window.addEventListener('mousemove', update))
  onUnmounted(() => window.removeEventListener('mousemove', update))

  return { x, y }
}

// 使用
const { x, y } = useMouse()
```

**2. useFetch - 数据请求**

```javascript
import { ref, watchEffect, toValue } from 'vue'

export function useFetch(url) {
  const data = ref(null)
  const error = ref(null)
  const loading = ref(false)

  async function fetchData() {
    loading.value = true
    error.value = null

    try {
      const response = await fetch(toValue(url))
      data.value = await response.json()
    } catch (e) {
      error.value = e
    } finally {
      loading.value = false
    }
  }

  // 支持响应式 URL
  watchEffect(() => {
    fetchData()
  })

  return { data, error, loading, refetch: fetchData }
}

// 使用
const { data, error, loading } = useFetch('/api/users')
const { data: user } = useFetch(() => `/api/users/${userId.value}`)
```

**3. useLocalStorage - 本地存储同步**

```javascript
import { ref, watch } from 'vue'

export function useLocalStorage(key, defaultValue) {
  const stored = localStorage.getItem(key)
  const data = ref(stored ? JSON.parse(stored) : defaultValue)

  watch(
    data,
    (newValue) => {
      if (newValue === null) {
        localStorage.removeItem(key)
      } else {
        localStorage.setItem(key, JSON.stringify(newValue))
      }
    },
    { deep: true }
  )

  return data
}

// 使用
const theme = useLocalStorage('theme', 'light')
theme.value = 'dark' // 自动同步到 localStorage
```

**4. useDebounce - 防抖**

```javascript
import { ref, watch } from 'vue'

export function useDebounce(value, delay = 300) {
  const debouncedValue = ref(value.value)
  let timeout

  watch(value, (newValue) => {
    clearTimeout(timeout)
    timeout = setTimeout(() => {
      debouncedValue.value = newValue
    }, delay)
  })

  return debouncedValue
}

// 使用
const searchQuery = ref('')
const debouncedQuery = useDebounce(searchQuery, 500)
// 只有用户停止输入 500ms 后才触发搜索
```

**5. useToggle - 切换状态**

```javascript
import { ref } from 'vue'

export function useToggle(initialValue = false) {
  const value = ref(initialValue)

  function toggle() {
    value.value = !value.value
  }

  function setTrue() {
    value.value = true
  }

  function setFalse() {
    value.value = false
  }

  return { value, toggle, setTrue, setFalse }
}

// 使用
const { value: isOpen, toggle, setFalse: close } = useToggle()
```

**6. useEventListener - 事件监听**

```javascript
import { onMounted, onUnmounted } from 'vue'

export function useEventListener(target, event, callback) {
  onMounted(() => target.addEventListener(event, callback))
  onUnmounted(() => target.removeEventListener(event, callback))
}

// 使用
useEventListener(window, 'resize', () => {
  console.log('window resized')
})
```

#### Composables 最佳实践

```javascript
// ✅ 好的做法

// 1. 以 use 开头命名
export function useCounter() { /* ... */ }

// 2. 返回响应式引用
export function useUser() {
  const user = ref(null)
  return { user } // 返回 ref，调用方可以控制响应性
}

// 3. 接受 ref 或 getter 作为参数
export function useSearch(query) {
  // toValue 可以处理 ref、getter、普通值
  const searchQuery = toValue(query)
}

// 4. 返回清理函数（如果需要）
export function useTimer(callback, interval) {
  let timer
  onMounted(() => {
    timer = setInterval(callback, interval)
  })

  const stop = () => clearInterval(timer)

  onUnmounted(stop)

  return { stop }
}

// ❌ 避免

// 1. 不要在 composable 外部修改 ref
export function useCounter() {
  const count = ref(0)
  window.count = count // 不要这样做！
  return { count }
}

// 2. 不要在 composable 内部直接使用 this
export function useSomething() {
  this.method() // this 是 undefined
}
```

---

## 性能优化

### 编译时优化

Vue3 的编译器会自动进行多种优化：

#### 1. 静态提升 (Static Hoisting)

```vue
<!-- 模板 -->
<div>
  <p class="static">这段文字永远不会改变</p>
  <p>{{ message }}</p>
</div>
```

```javascript
// 编译结果
// 静态节点提升到渲染函数外，只创建一次
const _hoisted_1 = /*#__PURE__*/_createElementVNode("p",
  { class: "static" },
  "这段文字永远不会改变"
)

function render(_ctx, _cache) {
  return (
    _openBlock(),
    _createElementBlock("div", null, [
      _hoisted_1, // 直接复用
      _createElementVNode("p", null, _toDisplayString(_ctx.message), 1 /* TEXT */)
    ])
  )
}
```

#### 2. 预字符串化 (Pre-Stringification)

```vue
<!-- 多个连续静态节点 -->
<div>
  <p>段落1</p>
  <p>段落2</p>
  <p>段落3</p>
  <p>段落4</p>
  <p>段落5</p>
</div>
```

```javascript
// 编译后合并为一个字符串
const _hoisted_1 = /*#__PURE__*/_createElementVNode("div", null, [
  /*#__PURE__*/_createElementVNode("p", null, "段落1"),
  /*#__PURE__*/_createElementVNode("p", null, "段落2"),
  /*#__PURE__*/_createElementVNode("p", null, "段落3"),
  /*#__PURE__*/_createElementVNode("p", null, "段落4"),
  /*#__PURE__*/_createElementVNode("p", null, "段落5")
], -1 /* HOISTED */)

// 或者预字符串化为静态 HTML
const _hoisted_1 = "<div><p>段落1</p><p>段落2</p>...</div>"
```

#### 3. 缓存事件处理函数

```vue
<button @click="handleClick">Click</button>
```

```javascript
// Vue2 - 每次渲染创建新函数
render() {
  return _c('button', { on: { click: handleClick } })
}

// Vue3 - 缓存函数
function render(_ctx, _cache) {
  return (
    _openBlock(),
    _createElementBlock("button", {
      onClick: _cache[0] || (_cache[0] = (...args) => (_ctx.handleClick && _ctx.handleClick(...args)))
    }, "Click")
  )
}
```

### 运行时优化

#### 1. shallowRef / shallowReactive - 浅层响应式

```javascript
import { shallowRef, shallowReactive, triggerRef } from 'vue'

// shallowRef: 只有 .value 的变化是响应式的
const state = shallowRef({
  nested: { count: 0 }
})

state.value = { nested: { count: 1 } } // ✅ 触发更新
state.value.nested.count = 2 // ❌ 不触发更新

// 如果需要强制更新
state.value.nested.count = 2
triggerRef(state) // 手动触发

// shallowReactive: 只有顶层属性是响应式的
const shallowState = shallowReactive({
  count: 0,
  nested: { value: 1 }
})

shallowState.count++ // ✅ 触发更新
shallowState.nested.value++ // ❌ 不触发更新

// 使用场景：
// - 大型不可变数据结构
// - 性能敏感场景
// - 第三方库返回的对象
```

#### 2. computed 缓存

```javascript
// computed 自动缓存结果
const expensive = computed(() => {
  console.log('计算中...')
  return heavyCalculation(source.value)
})

expensive.value // 打印 "计算中..."
expensive.value // 不打印，直接返回缓存
expensive.value // 不打印，直接返回缓存

source.value = 1 // 依赖变化
expensive.value // 打印 "计算中..."，重新计算

// 对比 method
function expensiveMethod() {
  console.log('计算中...')
  return heavyCalculation(source.value)
}

expensiveMethod() // 每次都打印
expensiveMethod() // 每次都打印
```

#### 3. 虚拟列表

```vue
<script setup>
import { ref } from 'vue'
import { useVirtualList } from '@vueuse/core'

const largeList = ref(Array.from({ length: 10000 }, (_, i) => ({
  id: i,
  name: `Item ${i}`
})))

const { list, containerProps, wrapperProps } = useVirtualList(largeList, {
  itemHeight: 50, // 每项高度
  overscan: 10    // 预渲染数量
})
</script>

<template>
  <div v-bind="containerProps" style="height: 500px; overflow: auto;">
    <div v-bind="wrapperProps">
      <div
        v-for="{ data, index } in list"
        :key="index"
        style="height: 50px;"
      >
        {{ data.name }}
      </div>
    </div>
  </div>
</template>

<!-- 只渲染可见区域的元素，而不是全部 10000 个 -->
```

#### 4. v-once - 永久缓存

```vue
<!-- 只渲染一次，后续直接跳过 -->
<div v-once>
  <h1>{{ title }}</h1>
  <p>这段内容永远不会更新</p>
</div>

<!-- 适用场景：静态内容、不需要更新的内容 -->
```

#### 5. v-memo - 条件缓存

```vue
<!-- 只有 selected 变化时才重新渲染 -->
<div v-memo="[selected]">
  <p>{{ item.id }}</p>
  <p>{{ item.name }}</p>
  <p>{{ selected ? '已选择' : '未选择' }}</p>
</div>

<!-- 列表场景：只更新选中项 -->
<div v-for="item in list" :key="item.id" v-memo="[item.id === selectedId]">
  <!-- 只有选中状态变化的项才会更新 -->
</div>

<!-- 性能敏感场景 -->
<ExpensiveComponent v-memo="[dependency]" />
```

#### 6. key 优化

```vue
<!-- ❌ 不要用 index 作为 key -->
<div v-for="(item, index) in list" :key="index">
  {{ item.name }}
</div>

<!-- 当列表发生变化时，Vue 无法正确复用 DOM -->
<!-- 导致不必要的重新渲染 -->

<!-- ✅ 使用唯一 id 作为 key -->
<div v-for="item in list" :key="item.id">
  {{ item.name }}
</div>
```

### 打包优化

```javascript
// vite.config.js
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  build: {
    // 代码分割
    rollupOptions: {
      output: {
        manualChunks: {
          // 第三方库分离
          'vue-vendor': ['vue', 'vue-router', 'pinia'],
          'ui-vendor': ['element-plus', '@element-plus/icons-vue'],
          'utils': ['lodash-es', 'dayjs']
        }
      }
    },

    // 压缩配置
    minify: 'terser',
    terserOptions: {
      compress: {
        drop_console: true, // 移除 console
        drop_debugger: true // 移除 debugger
      }
    },

    // chunk 大小警告阈值
    chunkSizeWarningLimit: 1000,

    // 启用 CSS 代码分割
    cssCodeSplit: true,

    // 启用 source map（生产环境可关闭）
    sourcemap: false
  }
})

// 路由懒加载
const routes = [
  {
    path: '/dashboard',
    component: () => import('./views/Dashboard.vue')
  },
  {
    path: '/settings',
    component: () => import('./views/Settings.vue')
  }
]

// 组件懒加载
const AsyncComponent = defineAsyncComponent(() =>
  import('./components/HeavyComponent.vue')
)
```

### 性能优化检查清单

| 优化项 | 描述 |
|--------|------|
| v-for 使用 key | 使用唯一 id 而非 index |
| computed 缓存 | 避免在模板中调用方法计算 |
| 虚拟列表 | 大列表使用虚拟滚动 |
| 路由懒加载 | 按需加载页面组件 |
| 组件懒加载 | 大型组件异步加载 |
| 图片懒加载 | 使用 loading="lazy" |
| 防抖节流 | 频繁操作使用防抖节流 |
| shallowRef | 大对象使用浅层响应式 |
| v-memo | 条件渲染使用缓存 |
| 代码分割 | 第三方库分离打包 |

---

## 源码理解

### Vue3 初始化流程详解

```
createApp(App)
  ↓
app.mount('#app')
  ↓
createVNode(App) // 创建根组件 VNode
  ↓
render(vnode, container) // 渲染
  ↓
patch(null, vnode, container) // 首次渲染，oldVNode 为 null
  ↓
processComponent() // 处理组件
  ↓
mountComponent() // 挂载组件
  ↓
createComponentInstance() // 创建组件实例
  ↓
setupComponent() // 设置组件
  ↓
setupStatefulComponent() // 执行 setup
  ↓
finishComponentSetup() // 完成设置
  ↓
handleSetupResult() // 处理 setup 返回值
  ↓
setupRenderEffect() // 建立响应式副作用
  ↓
effect() // 创建响应式效果
  ↓
componentUpdateFn() // 组件更新函数
  ↓
subTree = render() // 执行 render 生成子树
  ↓
patch(null, subTree) // 递归 patch 子节点
```

### 模板编译流程

```
template
  ↓
parse() // 解析为 AST
  ↓
transform() // 转换 AST
  ↓
generate() // 生成代码
  ↓
render() // 渲染函数
```

```javascript
// 编译示例
// 模板
<div id="app">
  <p>{{ message }}</p>
  <button @click="increment">Count: {{ count }}</button>
</div>

// 生成的渲染函数
export function render(_ctx, _cache) {
  return (
    openBlock(),
    createElementBlock("div", { id: "app" }, [
      createElementVNode("p", null, toDisplayString(_ctx.message), 1 /* TEXT */),
      createElementVNode("button", {
        onClick: _ctx.increment
      }, [
        createTextVNode("Count: "),
        toDisplayString(_ctx.count)
      ], 8 /* PROPS */, ["onClick"])
    ])
  )
}
```

---

## 高频面试题

### 1. Vue2 和 Vue3 响应式原理的区别？

**标准回答：**

Vue2 使用 `Object.defineProperty` 劫持对象属性，有以下限制：
- 无法检测对象属性的添加/删除（需要 `Vue.set`/`Vue.delete`）
- 无法检测数组索引和 length 变化（需要重写数组方法）
- 初始化时递归遍历所有属性，性能开销大

Vue3 使用 `Proxy` 代理整个对象：
- 可以检测属性的添加/删除
- 可以检测数组索引和 length 变化
- 懒响应式，访问时才转换嵌套对象
- 支持 Map、Set、WeakMap、WeakSet

**加分回答：**

```javascript
// Vue2 的 Dep 和 Watcher
class Dep {
  constructor() {
    this.subs = [] // 存储所有 Watcher
  }
  depend() { /* 依赖收集 */ }
  notify() { /* 派发更新 */ }
}

// Vue3 的 targetMap
const targetMap = new WeakMap()
// target -> key -> Set(effect)

// Vue3 的响应式是懒的
const state = reactive({
  nested: { deep: { value: 1 } }
})
// 只有访问 state.nested.deep 时才转换为响应式
```

### 2. Vue 的 Diff 算法是怎样的？

**标准回答：**

Diff 算法的核心思想：
1. **同层比较** - 只比较同一层级节点，不跨层级
2. **类型判断** - 类型不同直接替换，不深度比较
3. **key 标识** - 通过 key 复用节点

Vue2 使用**双端比较**：四个指针同时从两端向中间比较
- 头头比较、尾尾比较、头尾比较、尾头比较
- 都不匹配则用 key 查找

Vue3 使用**最长递增子序列 (LIS)**：
- 预处理：去除首尾相同节点
- 计算最长递增子序列，最小化移动操作
- 时间复杂度 O(n log n)

**加分回答：**

```
示例：old: [a, b, c, d, e], new: [a, c, d, b, e]

Vue2 双端比较：
- 头头：a == a ✓
- 尾尾：e == e ✓
- 中间 [b, c, d] vs [c, d, b]，需要多次移动

Vue3 LIS：
- 预处理去掉首尾 a, e
- 索引映射：[1, 2, 0]（c->1, d->2, b->0）
- LIS: [1, 2]（c, d 不动）
- 只需移动 b
```

### 3. computed 和 watch 的区别？

**标准回答：**

| 特性 | computed | watch |
|------|----------|-------|
| 缓存 | 有缓存，依赖不变不重算 | 无缓存，每次都执行 |
| 返回值 | 必须返回值 | 不需要返回值 |
| 异步 | 不支持 | 支持 |
| 适用场景 | 派生数据 | 副作用、异步操作 |

```javascript
// computed - 有缓存
const fullName = computed(() => {
  console.log('计算了') // 只有依赖变化才打印
  return firstName.value + ' ' + lastName.value
})

fullName.value // "计算了"
fullName.value // 不打印，返回缓存
firstName.value = 'John'
fullName.value // "计算了"

// watch - 适合副作用
watch(() => props.id, async (newId, oldId) => {
  // 可以执行异步操作
  data.value = await fetchData(newId)
}, {
  immediate: true,  // 立即执行一次
  deep: true,       // 深度监听
  flush: 'post'     // DOM 更新后执行
})

// watchEffect - 自动收集依赖
watchEffect((onCleanup) => {
  console.log(count.value) // 自动追踪 count

  onCleanup(() => {
    // 清理函数，下次执行前调用
  })
})
```

### 4. Vue 组件通信方式有哪些？

| 方式 | 方向 | 适用场景 | Vue3 |
|------|------|----------|------|
| Props | 父→子 | 传递数据 | ✅ |
| Emit | 子→父 | 触发事件 | ✅ |
| v-model | 双向 | 表单组件 | ✅ 多个支持 |
| Provide/Inject | 跨层级 | 深层嵌套 | ✅ |
| $attrs | 父→子 | 属性透传 | ✅ |
| $refs | 父→子 | 直接访问 | ✅ |
| $parent/$root | 子→父 | 直接访问 | ❌ 移除 |
| Event Bus | 任意 | Vue2 全局事件 | ❌ 用 mitt 替代 |
| Pinia/Vuex | 全局 | 状态管理 | ✅ |

### 5. nextTick 的原理？

**标准回答：**

`nextTick` 在 DOM 更新后执行回调。原理是利用微任务队列：

```javascript
// 使用
const count = ref(0)
count.value++
console.log(document.getElementById('count').textContent) // 旧值

nextTick(() => {
  console.log(document.getElementById('count').textContent) // 新值
})
```

**实现原理：**

```javascript
// Vue3 nextTick 实现
const resolvedPromise = Promise.resolve()
let currentFlushPromise = null

export function nextTick(fn) {
  const p = currentFlushPromise || resolvedPromise
  return fn ? p.then(fn) : p
}

// 优先级从高到低：
// 1. Promise.then
// 2. MutationObserver (不支持 Promise 时)
// 3. setImmediate (Node.js)
// 4. setTimeout (降级)
```

**为什么需要 nextTick？**

Vue 的更新是异步的，多次数据变化会合并为一次 DOM 更新：

```javascript
const count = ref(0)

count.value = 1
count.value = 2
count.value = 3
// 只触发一次 DOM 更新，最终显示 3
```

### 6. keep-alive 的原理？

**标准回答：**

`keep-alive` 缓存组件实例，避免重复渲染。

```vue
<keep-alive :include="['Home']" :exclude="['About']" :max="10">
  <component :is="currentComponent" />
</keep-alive>

<script setup>
import { onActivated, onDeactivated } from 'vue'

onActivated(() => {
  console.log('组件被激活')
})

onDeactivated(() => {
  console.log('组件被缓存')
})
</script>
```

**实现原理：**

```javascript
// 简化实现
const KeepAlive = {
  setup(props, { slots }) {
    const cache = new Map() // 缓存组件实例
    const keys = new Set()  // LRU 队列

    return () => {
      const vnode = slots.default()[0]

      if (cache.has(vnode.type)) {
        // 命中缓存，直接复用
        const cached = cache.get(vnode.type)
        vnode.component = cached.component
      } else {
        // 缓存新实例
        cache.set(vnode.type, vnode)

        // LRU 淘汰
        if (cache.size > props.max) {
          const oldest = keys.values().next().value
          cache.delete(oldest)
          keys.delete(oldest)
        }
      }

      return vnode
    }
  }
}
```

### 7. v-if 和 v-show 的区别？

| 特性 | v-if | v-show |
|------|------|--------|
| 渲染 | 条件为 false 不渲染 | 始终渲染 |
| 切换开销 | 高（销毁/重建） | 低（CSS 切换） |
| 初始开销 | 低（不渲染则无开销） | 高（始终渲染） |
| 适用场景 | 条件很少改变 | 频繁切换 |

```vue
<!-- v-if - 真正的条件渲染 -->
<div v-if="show">内容</div>
<!-- show 为 false 时，DOM 中不存在该元素 -->

<!-- v-show - CSS 显示切换 -->
<div v-show="show">内容</div>
<!-- 始终渲染，show 为 false 时 display: none -->
```

### 8. Vue3 为什么更快？

**回答要点：**

1. **Proxy 响应式** - 懒响应式，性能更好
2. **Patch Flags** - 编译时标记动态内容，更新时只检查标记部分
3. **静态提升** - 静态节点提升到渲染函数外，避免重复创建
4. **事件缓存** - 事件处理函数缓存，避免重复创建
5. **Tree-shaking** - 按需引入，打包体积更小
6. **Block Tree** - 扁平化更新路径，减少遍历

```
性能对比：
- Vue2: 更新时检查整个 vnode 树
- Vue3: 只检查标记的动态节点

示例：100 个节点的模板，5 个动态
- Vue2: 检查 100 个节点
- Vue3: 检查 5 个节点
```

### 9. Vue 的生命周期？

**Vue2 vs Vue3 对比：**

```javascript
// Vue2 Options API
beforeCreate  // 实例初始化之后，数据观测之前
created       // 实例创建完成，数据观测完成
beforeMount   // 挂载开始之前
mounted       // 挂载完成
beforeUpdate  // 数据更新时，DOM 重新渲染之前
updated       // 数据更新后，DOM 重新渲染完成
beforeDestroy // 实例销毁之前
destroyed     // 实例销毁后

// Vue3 Options API (改名)
beforeCreate → beforeCreate
created → created
beforeMount → beforeMount
mounted → mounted
beforeUpdate → beforeUpdate
updated → updated
beforeDestroy → beforeUnmount  // 改名
destroyed → unmounted          // 改名

// Vue3 Composition API
setup()           // 替代 beforeCreate 和 created
onBeforeMount()   // 挂载前
onMounted()       // 挂载后
onBeforeUpdate()  // 更新前
onUpdated()       // 更新后
onBeforeUnmount() // 卸载前
onUnmounted()     // 卸载后
```

### 10. key 的作用是什么？

**标准回答：**

key 是 Vue 识别节点的唯一标识，用于：
1. **Diff 算法** - 判断两个节点是否相同
2. **复用节点** - 相同 key 的节点会被复用
3. **强制刷新** - 改变 key 可以强制重新渲染

```vue
<!-- ❌ 不要用 index 作为 key -->
<div v-for="(item, index) in list" :key="index">
  {{ item.name }}
</div>

<!-- 问题：当列表顺序变化时，index 变化但数据未变 -->
<!-- Vue 会认为是不同节点，导致不必要的重新渲染 -->

<!-- ✅ 使用唯一 id -->
<div v-for="item in list" :key="item.id">
  {{ item.name }}
</div>

<!-- 强制刷新组件 -->
<UserProfile :key="userId" />
<!-- userId 变化时，组件会完全重新渲染 -->
```

---

## 实战案例与最佳实践

### 1. 大型列表优化

```vue
<script setup>
import { ref, computed, shallowRef } from 'vue'
import { useVirtualList } from '@vueuse/core'

// 1. 使用 shallowRef 减少响应式开销
const largeData = shallowRef(Array.from({ length: 100000 }, (_, i) => ({
  id: i,
  name: `Item ${i}`
})))

// 2. 虚拟列表
const { list, containerProps, wrapperProps } = useVirtualList(largeData, {
  itemHeight: 50
})

// 3. 分页加载
const page = ref(1)
const pageSize = 100
const displayData = computed(() => {
  const start = (page.value - 1) * pageSize
  return largeData.value.slice(start, start + pageSize)
})
</script>
```

### 2. 表单验证

```javascript
// useFormValidation.js
import { ref, computed, watch } from 'vue'

export function useFormValidation(rules) {
  const errors = ref({})
  const touched = ref({})

  const validate = (field, value) => {
    const fieldRules = rules[field] || []
    for (const rule of fieldRules) {
      const error = rule(value)
      if (error) {
        errors.value[field] = error
        return false
      }
    }
    delete errors.value[field]
    return true
  }

  const isValid = computed(() => {
    return Object.keys(errors.value).length === 0
  })

  const touch = (field) => {
    touched.value[field] = true
  }

  return { errors, touched, validate, isValid, touch }
}

// 使用
const { errors, validate, isValid } = useFormValidation({
  email: [
    v => !v && '请输入邮箱',
    v => !v.includes('@') && '邮箱格式不正确'
  ],
  password: [
    v => !v && '请输入密码',
    v => v.length < 6 && '密码至少6位'
  ]
})
```

### 3. 错误处理

```vue
<script setup>
import { ref, onErrorCaptured } from 'vue'

const error = ref(null)

// 捕获子组件错误
onErrorCaptured((err, instance, info) => {
  console.error('捕获到错误:', err)
  console.log('组件:', instance)
  console.log('错误来源:', info)

  error.value = err.message

  return false // 阻止错误继续向上传播
})
</script>

<template>
  <div v-if="error" class="error">
    {{ error }}
    <button @click="error = null">重试</button>
  </div>
  <slot v-else />
</template>
```

---

## 附录：常用 Composition API 速查

```javascript
import {
  // 响应式 API
  ref,              // 创建响应式引用
  reactive,         // 创建响应式对象
  computed,         // 创建计算属性
  readonly,         // 创建只读代理
  shallowRef,       // 创建浅层响应式引用
  shallowReactive,  // 创建浅层响应式对象
  toRef,            // 为属性创建 ref
  toRefs,           // 解构响应式对象
  toRaw,            // 获取原始对象
  markRaw,          // 标记对象不可响应式
  unref,            // 解包 ref

  // 侦听 API
  watch,            // 侦听数据源
  watchEffect,      // 自动追踪依赖
  watchPostEffect,  // DOM 更新后执行
  watchSyncEffect,  // 同步执行

  // 生命周期
  onBeforeMount,
  onMounted,
  onBeforeUpdate,
  onUpdated,
  onBeforeUnmount,
  onUnmounted,
  onActivated,      // keep-alive 激活
  onDeactivated,    // keep-alive 停用
  onErrorCaptured,  // 捕获错误

  // 依赖注入
  provide,
  inject,
  hasInjectionContext,

  // 模板引用
  useTemplateRef,

  // 工具函数
  nextTick,
  defineComponent,
  defineAsyncComponent,
  defineProps,
  defineEmits,
  defineExpose,
  defineModel,
  defineOptions,
  defineSlots,
  useSlots,
  useAttrs,

  // 服务端渲染
  onServerPrefetch,

  // 效果作用域
  effectScope,
  getCurrentScope,
  onScopeDispose
} from 'vue'
```
  toRef, toRefs, shallowRef, shallowReactive,

  // 侦听
  watch, watchEffect,

  // 生命周期
  onMounted, onUpdated, onUnmounted,
  onBeforeMount, onBeforeUpdate, onBeforeUnmount,

  // 依赖注入
  provide, inject,

  // 模板引用
  templateRef,

  // 工具
  nextTick, defineComponent, defineProps, defineEmits
} from 'vue'
```
