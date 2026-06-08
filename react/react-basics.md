# React 基础知识点（Vue 开发者视角）

## 目录
1. [React vs Vue 核心对比](#react-vs-vue-核心对比)
2. [JSX 与模板语法](#jsx-与模板语法)
3. [组件与 Props](#组件与-props)
4. [状态管理](#状态管理)
5. [Hooks 详解](#hooks-详解)
6. [生命周期](#生命周期)
7. [事件处理](#事件处理)
8. [条件渲染与列表](#条件渲染与列表)
9. [样式处理](#样式处理)
10. [状态管理方案](#状态管理方案)
11. [常见面试题](#常见面试题)

---

## React vs Vue 核心对比

### 设计理念

| 维度 | React | Vue |
|------|-------|-----|
| 核心理念 | 函数式、不可变 | 响应式、可变 |
| 模板 | JSX (JS 语法) | 模板语法 (HTML) |
| 状态更新 | setState/useState | 直接赋值 |
| 组件通信 | 单向数据流 | 双向绑定 (v-model) |
| API 风格 | Hooks | Composition API |
| 响应式原理 | 手动触发更新 | 自动依赖收集 |

### 快速对比表

```javascript
// ==================== 计数器对比 ====================

// Vue 3
<template>
  <button @click="increment">
    Count: {{ count }}
  </button>
</template>

<script setup>
import { ref } from 'vue'

const count = ref(0)
const increment = () => count.value++
</script>

// React
import { useState } from 'react'

function Counter() {
  const [count, setCount] = useState(0)

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  )
}
```

---

## JSX 与模板语法

### JSX 基础

```jsx
// JSX 本质是 JavaScript 的语法扩展
const element = <h1>Hello, world!</h1>

// 编译后
const element = React.createElement('h1', null, 'Hello, world!')

// 表达式嵌入
const name = 'Alice'
const element = <h1>Hello, {name}</h1>

// 属性
const element = <div id="app" className="container" />

// 条件渲染
const element = (
  <div>
    {isLoggedIn ? <UserPanel /> : <LoginButton />}
  </div>
)

// 列表渲染
const items = ['Apple', 'Banana', 'Orange']
const list = (
  <ul>
    {items.map((item, index) => (
      <li key={index}>{item}</li>
    ))}
  </ul>
)
```

### 与 Vue 模板对比

```jsx
// ==================== 条件渲染 ====================

// Vue
<template>
  <div v-if="show">显示内容</div>
  <div v-else>隐藏内容</div>
</template>

// React - 三元表达式
<div>
  {show ? <div>显示内容</div> : <div>隐藏内容</div>}
</div>

// React - && 短路
<div>
  {show && <div>显示内容</div>}
</div>

// ==================== 列表渲染 ====================

// Vue
<ul>
  <li v-for="item in items" :key="item.id">
    {{ item.name }}
  </li>
</ul>

// React
<ul>
  {items.map(item => (
    <li key={item.id}>{item.name}</li>
  ))}
</ul>

// ==================== 事件处理 ====================

// Vue
<button @click="handleClick">Click</button>
<button @click="handleClick($event, 'arg')">Click</button>

// React
<button onClick={handleClick}>Click</button>
<button onClick={(e) => handleClick(e, 'arg')}>Click</button>

// ==================== 双向绑定 ====================

// Vue
<input v-model="text" />

// React - 受控组件
<input
  value={text}
  onChange={(e) => setText(e.target.value)}
/>
```

---

## 组件与 Props

### 函数组件（推荐）

```jsx
// 基础组件
function Welcome({ name }) {
  return <h1>Hello, {name}</h1>
}

// 箭头函数
const Welcome = ({ name }) => <h1>Hello, {name}</h1>

// Props 默认值
function Welcome({ name = 'Guest' }) {
  return <h1>Hello, {name}</h1>
}

// Props 类型检查 (需要 prop-types 库)
import PropTypes from 'prop-types'

function Welcome({ name, age }) {
  return <h1>{name}, {age}</h1>
}

Welcome.propTypes = {
  name: PropTypes.string.isRequired,
  age: PropTypes.number
}

Welcome.defaultProps = {
  age: 18
}
```

### 类组件（旧版，了解即可）

```jsx
class Welcome extends React.Component {
  render() {
    const { name } = this.props
    return <h1>Hello, {name}</h1>
  }
}
```

### Props vs Vue Props

```jsx
// Vue
<template>
  <Child
    :title="pageTitle"
    :items="filteredItems"
    @update="handleUpdate"
  />
</template>

<script setup>
const props = defineProps({
  title: String,
  items: Array
})

const emit = defineEmits(['update'])
</script>

// React
function Parent() {
  const handleUpdate = (data) => {
    // 处理更新
  }

  return (
    <Child
      title={pageTitle}
      items={filteredItems}
      onUpdate={handleUpdate}
    />
  )
}

// Child
function Child({ title, items, onUpdate }) {
  return (
    <div>
      <h1>{title}</h1>
      <button onClick={() => onUpdate({ id: 1 })}>
        Update
      </button>
    </div>
  )
}
```

---

## 状态管理

### useState

```jsx
import { useState } from 'react'

function Counter() {
  // [状态值, 更新函数]
  const [count, setCount] = useState(0)

  // 更新方式
  setCount(count + 1)           // 直接更新
  setCount(prev => prev + 1)    // 函数更新（推荐）

  // 对象状态 - 需要完全替换
  const [user, setUser] = useState({ name: '', age: 0 })

  setUser({ ...user, name: 'Alice' })  // 展开运算符

  // 数组状态
  const [items, setItems] = useState([])

  setItems([...items, newItem])           // 添加
  setItems(items.filter(item => item.id !== id))  // 删除
  setItems(items.map(item =>              // 更新
    item.id === id ? { ...item, done: true } : item
  ))
}
```

### useReducer - 复杂状态管理

```jsx
import { useReducer } from 'react'

// 类似 Vuex 的 reducer
const initialState = { count: 0 }

function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 }
    case 'decrement':
      return { count: state.count - 1 }
    case 'reset':
      return { count: action.payload }
    default:
      throw new Error('Unknown action')
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, initialState)

  return (
    <div>
      <p>Count: {state.count}</p>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
      <button onClick={() => dispatch({ type: 'reset', payload: 0 })}>Reset</button>
    </div>
  )
}
```

### Vue 响应式 vs React 状态

```javascript
// Vue - 响应式，直接修改
const state = reactive({ count: 0 })
state.count++  // 自动触发更新

// React - 不可变，需要 setState
const [state, setState] = useState({ count: 0 })
state.count++  // 不会触发更新！
setState({ ...state, count: state.count + 1 })  // 正确方式
```

---

## Hooks 详解

### useEffect - 副作用处理

```jsx
import { useEffect, useState } from 'react'

function UserList() {
  const [users, setUsers] = useState([])

  // 组件挂载时执行（类似 mounted）
  useEffect(() => {
    fetchUsers()
  }, [])  // 空依赖数组

  // 依赖变化时执行
  useEffect(() => {
    document.title = `Users: ${users.length}`
  }, [users])  // 依赖数组

  // 清理函数（类似 onUnmounted）
  useEffect(() => {
    const timer = setInterval(() => {
      console.log('tick')
    }, 1000)

    return () => {
      clearInterval(timer)  // 清理
    }
  }, [])

  return <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>
}
```

### 常用 Hooks

```jsx
import {
  useState,
  useEffect,
  useRef,
  useMemo,
  useCallback,
  useContext,
  useReducer,
  useLayoutEffect
} from 'react'

// useRef - 引用 DOM 或存储可变值
function TextInput() {
  const inputRef = useRef(null)

  const focus = () => {
    inputRef.current.focus()
  }

  return <input ref={inputRef} />
}

// useMemo - 缓存计算结果（类似 computed）
const expensiveValue = useMemo(() => {
  return heavyComputation(data)
}, [data])

// useCallback - 缓存函数
const handleClick = useCallback(() => {
  doSomething(id)
}, [id])  // 只有 id 变化才重新创建

// useContext - 跨组件通信（类似 provide/inject）
const ThemeContext = createContext('light')

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Toolbar />
    </ThemeContext.Provider>
  )
}

function Button() {
  const theme = useContext(ThemeContext)
  return <button className={theme}>Click</button>
}

// useLayoutEffect - DOM 更新后同步执行
useLayoutEffect(() => {
  // 测量 DOM、手动修改 DOM 等
}, [])
```

### 自定义 Hook

```jsx
// 类似 Vue 的 Composables
function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue)

  const increment = () => setCount(c => c + 1)
  const decrement = () => setCount(c => c - 1)
  const reset = () => setCount(initialValue)

  return { count, increment, decrement, reset }
}

// 使用
function Counter() {
  const { count, increment, decrement } = useCounter(10)
  return (
    <div>
      <span>{count}</span>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
    </div>
  )
}

// 自定义 Hook - 数据获取
function useFetch(url) {
  const [data, setData] = useState(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState(null)

  useEffect(() => {
    const abortController = new AbortController()

    async function fetchData() {
      try {
        const response = await fetch(url, { signal: abortController.signal })
        const json = await response.json()
        setData(json)
      } catch (err) {
        if (err.name !== 'AbortError') {
          setError(err)
        }
      } finally {
        setLoading(false)
      }
    }

    fetchData()

    return () => abortController.abort()
  }, [url])

  return { data, loading, error }
}

// 使用
function UserList() {
  const { data: users, loading, error } = useFetch('/api/users')

  if (loading) return <div>Loading...</div>
  if (error) return <div>Error: {error.message}</div>

  return <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>
}
```

---

## 生命周期

### 函数组件生命周期对应

```jsx
// Vue 3 Composition API
onMounted(() => {})
onUpdated(() => {})
onUnmounted(() => {})

// React Hooks
useEffect(() => {
  // mounted
  return () => {
    // unmounted
  }
}, [])

useEffect(() => {
  // updated (依赖变化时)
}, [dependency])
```

### 类组件生命周期（了解）

```jsx
class MyComponent extends React.Component {
  // 挂载
  componentDidMount() {
    // 类似 mounted
  }

  // 更新
  componentDidUpdate(prevProps, prevState) {
    // 类似 updated
  }

  // 卸载
  componentWillUnmount() {
    // 类似 onUnmounted
  }

  // 性能优化
  shouldComponentUpdate(nextProps, nextState) {
    // 返回 false 阻止更新
    return nextProps.id !== this.props.id
  }

  render() {
    return <div>Content</div>
  }
}
```

---

## 事件处理

```jsx
function EventDemo() {
  const handleClick = (e) => {
    e.preventDefault()
    console.log('clicked')
  }

  const handleMouseEnter = (e, id) => {
    console.log('mouseenter', id)
  }

  return (
    <div>
      {/* 直接传递函数 */}
      <button onClick={handleClick}>Click</button>

      {/* 箭头函数传参 */}
      <button onClick={(e) => handleMouseEnter(e, 123)}>
        Hover
      </button>

      {/* bind 传参 */}
      <button onClick={handleMouseEnter.bind(null, 123)}>
        Hover
      </button>

      {/* 阻止默认行为 */}
      <a href="#" onClick={(e) => {
        e.preventDefault()
        handleClick()
      }}>
        Link
      </a>
    </div>
  )
}
```

---

## 条件渲染与列表

### 条件渲染

```jsx
function ConditionalRender({ isLoading, error, data }) {
  // 提前返回
  if (isLoading) return <div>Loading...</div>
  if (error) return <div>Error: {error}</div>

  // 三元表达式
  return (
    <div>
      {data ? (
        <DataDisplay data={data} />
      ) : (
        <EmptyState />
      )}
    </div>
  )

  // && 短路
  return (
    <div>
      {data.length > 0 && <DataList data={data} />}
    </div>
  )
}
```

### 列表渲染

```jsx
function ListDemo({ items }) {
  return (
    <ul>
      {items.map((item, index) => (
        <li key={item.id}>
          {index + 1}. {item.name}
        </li>
      ))}
    </ul>
  )
}

// key 的作用
// - 帮助 React 识别哪些元素改变/添加/删除
// - 应该使用稳定的 ID，而不是索引（除非列表是静态的）
```

---

## 样式处理

### 内联样式

```jsx
const style = {
  color: 'red',
  backgroundColor: 'blue',  // 驼峰命名
  fontSize: '16px',
  padding: '10px 20px'
}

<div style={style}>Styled Text</div>
```

### CSS Modules

```jsx
// Button.module.css
.button {
  background: blue;
  color: white;
}

// Button.jsx
import styles from './Button.module.css'

function Button() {
  return <button className={styles.button}>Click</button>
}
```

### styled-components

```jsx
import styled from 'styled-components'

const Button = styled.button`
  background: ${props => props.primary ? 'blue' : 'white'};
  color: ${props => props.primary ? 'white' : 'blue'};
  padding: 10px 20px;
  border-radius: 4px;

  &:hover {
    opacity: 0.8;
  }
`

<Button primary>Primary</Button>
<Button>Default</Button>
```

### Tailwind CSS

```jsx
// 类似 Vue 中的使用
<div className="flex items-center justify-between p-4 bg-white rounded-lg shadow">
  <span className="text-lg font-bold">Title</span>
  <button className="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">
    Click
  </button>
</div>
```

---

## 状态管理方案

### Context + useReducer

```jsx
// 类似 Vuex/Pinia
const CountContext = createContext()

function CountProvider({ children }) {
  const [state, dispatch] = useReducer(reducer, initialState)

  return (
    <CountContext.Provider value={{ state, dispatch }}>
      {children}
    </CountContext.Provider>
  )
}

// 自定义 Hook
function useCount() {
  const context = useContext(CountContext)
  if (!context) {
    throw new Error('useCount must be used within CountProvider')
  }
  return context
}

// 使用
function Counter() {
  const { state, dispatch } = useCount()

  return (
    <div>
      <span>{state.count}</span>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
    </div>
  )
}
```

### Redux Toolkit（了解）

```jsx
// store.js
import { configureStore, createSlice } from '@reduxjs/toolkit'

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: state => { state.value += 1 },
    decrement: state => { state.value -= 1 }
  }
})

const store = configureStore({
  reducer: {
    counter: counterSlice.reducer
  }
})

// 使用
import { useSelector, useDispatch } from 'react-redux'

function Counter() {
  const count = useSelector(state => state.counter.value)
  const dispatch = useDispatch()

  return (
    <div>
      <span>{count}</span>
      <button onClick={() => dispatch(increment())}>+</button>
    </div>
  )
}
```

### Zustand（轻量级推荐）

```jsx
import { create } from 'zustand'

const useStore = create((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 }))
}))

function Counter() {
  const { count, increment, decrement } = useStore()

  return (
    <div>
      <span>{count}</span>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
    </div>
  )
}
```

---

## 常见面试题

### 1. React 为什么需要 Key？

Key 帮助 React 识别列表中的元素，用于 Diff 算法：
- 没有 Key：元素顺序变化会导致不必要的重新渲染
- 使用索引作为 Key：如果列表有增删操作，可能导致性能问题和 bug
- 使用稳定 ID 作为 Key：最优选择

### 2. useEffect 的依赖数组？

```jsx
// 无依赖 - 每次渲染都执行
useEffect(() => {})

// 空数组 - 只在挂载时执行一次
useEffect(() => {}, [])

// 有依赖 - 依赖变化时执行
useEffect(() => {}, [count])

// 清理函数
useEffect(() => {
  const subscription = subscribe()
  return () => {
    subscription.unsubscribe()  // 组件卸载或依赖变化时执行
  }
}, [])
```

### 3. useMemo 和 useCallback 的区别？

```jsx
// useMemo - 缓存值
const memoizedValue = useMemo(() => {
  return computeExpensiveValue(a, b)
}, [a, b])

// useCallback - 缓存函数
const memoizedCallback = useCallback(() => {
  doSomething(a, b)
}, [a, b])

// useCallback(fn, deps) 等价于 useMemo(() => fn, deps)
```

### 4. 什么是 React Fiber？

Fiber 是 React 16 引入的新协调算法：
- **可中断渲染**：将大任务拆分为小单元，可暂停和恢复
- **优先级调度**：高优先级更新可打断低优先级
- **增量渲染**：渲染工作可分散到多个帧

### 5. 受控组件 vs 非受控组件？

```jsx
// 受控组件 - React 管理状态
function ControlledInput() {
  const [value, setValue] = useState('')

  return (
    <input
      value={value}
      onChange={(e) => setValue(e.target.value)}
    />
  )
}

// 非受控组件 - DOM 管理状态
function UncontrolledInput() {
  const inputRef = useRef()

  const handleSubmit = () => {
    console.log(inputRef.current.value)
  }

  return (
    <form onSubmit={handleSubmit}>
      <input ref={inputRef} defaultValue="initial" />
    </form>
  )
}
```

### 6. React 性能优化方法？

```jsx
// 1. React.memo - 组件记忆化
const MemoComponent = React.memo(function MyComponent(props) {
  /* 仅在 props 变化时重新渲染 */
})

// 2. useMemo - 缓存计算值
const memoizedValue = useMemo(() => computeExpensive(a, b), [a, b])

// 3. useCallback - 缓存回调函数
const memoizedCallback = useCallback(() => doSomething(id), [id])

// 4. 代码分割
const LazyComponent = React.lazy(() => import('./HeavyComponent'))

function App() {
  return (
    <React.Suspense fallback={<Loading />}>
      <LazyComponent />
    </React.Suspense>
  )
}

// 5. 虚拟列表
import { FixedSizeList } from 'react-window'

function VirtualList({ items }) {
  return (
    <FixedSizeList
      height={600}
      itemCount={items.length}
      itemSize={50}
    >
      {({ index, style }) => (
        <div style={style}>{items[index].name}</div>
      )}
    </FixedSizeList>
  )
}
```

### 7. useEffect 执行时机？

```jsx
// useEffect 在渲染后异步执行
// useLayoutEffect 在 DOM 变更后同步执行

function LayoutExample() {
  const [count, setCount] = useState(0)

  // 异步执行，不阻塞渲染
  useEffect(() => {
    console.log('useEffect')
  })

  // 同步执行，阻塞渲染（用于 DOM 测量）
  useLayoutEffect(() => {
    console.log('useLayoutEffect')
  })
}
```

### 8. 什么是 SSR？Next.js 了解吗？

**SSR (Server-Side Rendering)** - 服务端渲染：
- 首屏渲染更快，SEO 友好
- Next.js 是 React 的 SSR 框架
- 支持 SSG (静态生成)、SSR (服务端渲染)、ISR (增量静态再生)

```jsx
// Next.js 示例
export async function getServerSideProps() {
  const data = await fetchData()
  return { props: { data } }
}

function Page({ data }) {
  return <div>{data.title}</div>
}

export default Page
```

---

## 快速迁移指南

### Vue → React 对照表

| Vue | React |
|-----|-------|
| `<template>` | JSX |
| `v-if` | `{condition && <A />}` 或三元表达式 |
| `v-for` | `.map()` |
| `v-model` | 受控组件 `value + onChange` |
| `v-show` | `style={{ display: condition ? 'block' : 'none' }}` |
| `@click` | `onClick` |
| `:class` | `className` |
| `:style` | `style={{ camelCase }}` |
| `ref` | `useRef` |
| `reactive/ref` | `useState` |
| `computed` | `useMemo` |
| `watch/watchEffect` | `useEffect` |
| `onMounted` | `useEffect(..., [])` |
| `onUnmounted` | `useEffect return cleanup` |
| `provide/inject` | `createContext/useContext` |
| `defineProps` | 函数参数解构 |
| `defineEmits` | props 传递回调函数 |
| `Composables` | Custom Hooks |
| `v-slot` | `children` / render props |
| `keep-alive` | 无内置，需要库支持 |
| `nextTick` | `useEffect` 或 `flushSync` |
