# LeetCode 常见算法题精选

## 目录
1. [数组与双指针](#数组与双指针)
2. [哈希表](#哈希表)
3. [链表](#链表)
4. [二叉树](#二叉树)
5. [动态规划](#动态规划)
6. [回溯算法](#回溯算法)
7. [其他高频题](#其他高频题)

---

## 数组与双指针

### 1. 两数之和 (Easy) ⭐⭐⭐⭐⭐

**题目：** 给定数组和目标值，返回两数之和等于目标值的索引。

**示例：**
```
输入: nums = [2, 7, 11, 15], target = 9
输出: [0, 1]
解释: nums[0] + nums[1] = 2 + 7 = 9

输入: nums = [3, 2, 4], target = 6
输出: [1, 2]
解释: nums[1] + nums[2] = 2 + 4 = 6

输入: nums = [3, 3], target = 6
输出: [0, 1]
解释: nums[0] + nums[1] = 3 + 3 = 6
```

**反例（无解情况）：**
```
输入: nums = [1, 2, 3], target = 10
输出: []
解释: 没有任何两个数之和等于 10
```

```javascript
/**
 * 两数之和 - 哈希表解法
 * 时间复杂度: O(n)
 * 空间复杂度: O(n)
 * 
 * 核心思路: 用哈希表记录已遍历的数字及其索引
 * 对于每个数，检查 target - nums[i] 是否在哈希表中
 */
function twoSum(nums, target) {
  // 哈希表：存储 数字 -> 索引 的映射
  const map = new Map()

  for (let i = 0; i < nums.length; i++) {
    // 计算需要的另一个数（补数）
    const complement = target - nums[i]
    
    // 如果补数已经在哈希表中，说明找到了答案
    if (map.has(complement)) {
      return [map.get(complement), i] // 返回 [补数的索引, 当前索引]
    }
    
    // 将当前数字存入哈希表
    map.set(nums[i], i)
  }

  // 没找到则返回空数组
  return []
}
```

**考点：** 哈希表、空间换时间

---

### 2. 移动零 (Easy) ⭐⭐⭐⭐

**题目：** 将所有 0 移到数组末尾，保持非零元素相对顺序。

**示例：**
```
输入: nums = [0, 1, 0, 3, 12]
输出: [1, 3, 12, 0, 0]
解释: 非零元素 1, 3, 12 保持相对顺序，0 都移到末尾

输入: nums = [0]
输出: [0]

输入: nums = [1, 2, 3]
输出: [1, 2, 3]
解释: 没有 0，数组不变
```

**注意：** 必须原地操作，不能使用额外数组

```javascript
/**
 * 移动零 - 双指针解法
 * 时间复杂度: O(n)
 * 空间复杂度: O(1) - 原地操作
 * 
 * 核心思路:
 * - slow 指针：指向下一个非零元素应该放置的位置
 * - fast 指针：遍历数组寻找非零元素
 * 
 * 过程演示: [0, 1, 0, 3, 12]
 * - fast=0: nums[0]=0，跳过
 * - fast=1: nums[1]=1≠0，交换 nums[0]和nums[1]，slow=1 → [1, 0, 0, 3, 12]
 * - fast=2: nums[2]=0，跳过
 * - fast=3: nums[3]=3≠0，交换 nums[1]和nums[3]，slow=2 → [1, 3, 0, 0, 12]
 * - fast=4: nums[4]=12≠0，交换 nums[2]和nums[4]，slow=3 → [1, 3, 12, 0, 0]
 */
function moveZeroes(nums) {
  let slow = 0  // 指向下一个非零元素应该放的位置

  for (let fast = 0; fast < nums.length; fast++) {
    // 遇到非零元素，交换到前面
    if (nums[fast] !== 0) {
      // 交换 nums[slow] 和 nums[fast]
      [nums[slow], nums[fast]] = [nums[fast], nums[slow]]
      slow++  // slow 指针前移
    }
    // 遇到 0 则跳过，fast 继续前进
  }
}
```

**考点：** 双指针、原地操作

---

### 3. 三数之和 (Medium) ⭐⭐⭐⭐⭐

**题目：** 找出数组中和为 0 的三元组，不能重复。

**示例：**
```
输入: nums = [-1, 0, 1, 2, -1, -4]
输出: [[-1, -1, 2], [-1, 0, 1]]
解释:
  -1 + -1 + 2 = 0
  -1 + 0 + 1 = 0
  注意：[-1, 0, 1] 和 [0, 1, -1] 是相同的三元组，只保留一个

输入: nums = [0, 1, 1]
输出: []
解释: 没有三个数之和为 0

输入: nums = [0, 0, 0]
输出: [[0, 0, 0]]
```

**反例（注意去重）：**
```
输入: nums = [-2, 0, 0, 2, 2]
输出: [[-2, 0, 2]]
解释: 虽然有两对 [0, 2]，但结果只能有一个 [-2, 0, 2]
```

```javascript
/**
 * 三数之和 - 排序 + 双指针
 * 时间复杂度: O(n²)
 * 空间复杂度: O(1) (不包括结果数组)
 * 
 * 核心思路:
 * 1. 先排序，方便去重和使用双指针
 * 2. 固定第一个数 nums[i]，用双指针找另外两个数
 * 3. 根据三数之和与 0 的关系移动指针
 * 
 * 去重关键:
 * - 外层循环：跳过重复的第一个数
 * - 内层循环：跳过重复的第二个、第三个数
 */
function threeSum(nums) {
  const result = []
  
  // 排序：方便双指针移动和去重
  nums.sort((a, b) => a - b)

  for (let i = 0; i < nums.length - 2; i++) {
    // 剪枝：最小的数已经 > 0，不可能和为 0
    if (nums[i] > 0) break
    
    // 跳过重复的第一个数
    if (i > 0 && nums[i] === nums[i - 1]) continue

    // 双指针找另外两个数
    let left = i + 1
    let right = nums.length - 1

    while (left < right) {
      const sum = nums[i] + nums[left] + nums[right]

      if (sum === 0) {
        // 找到一组解
        result.push([nums[i], nums[left], nums[right]])
        
        // 跳过重复的第二个数
        while (left < right && nums[left] === nums[left + 1]) left++
        // 跳过重复的第三个数
        while (left < right && nums[right] === nums[right - 1]) right--
        
        // 移动指针继续寻找
        left++
        right--
      } else if (sum < 0) {
        // 和太小，左指针右移增大
        left++
      } else {
        // 和太大，右指针左移减小
        right--
      }
    }
  }

  return result
}
```

**考点：** 排序、双指针、去重

---

### 4. 盛最多水的容器 (Medium) ⭐⭐⭐⭐

**题目：** 找出两条线，使它们与 x 轴构成的容器可以容纳最多的水。

**示例：**
```
输入: height = [1, 8, 6, 2, 5, 4, 8, 3, 7]
输出: 49
解释: 选择索引 1 和 8 的两条线
      高度 = min(8, 7) = 7
      宽度 = 8 - 1 = 7
      面积 = 7 * 7 = 49

输入: height = [1, 1]
输出: 1
解释: 高度 = 1, 宽度 = 1, 面积 = 1

输入: height = [4, 3, 2, 1, 4]
输出: 16
解释: 选择索引 0 和 4 的两条线
      高度 = min(4, 4) = 4
      宽度 = 4 - 0 = 4
      面积 = 4 * 4 = 16
```

```javascript
/**
 * 盛最多水的容器 - 双指针
 * 时间复杂度: O(n)
 * 空间复杂度: O(1)
 * 
 * 核心思路:
 * 1. 左右两个指针从两端向中间移动
 * 2. 面积 = min(左高, 右高) * 宽度
 * 3. 每次移动较矮的一边（贪心思想）
 *    - 移动较高的一边不可能得到更大的面积（高度受限，宽度减小）
 *    - 只有移动较矮的一边才可能遇到更高的线，增大面积
 */
function maxArea(height) {
  let left = 0                    // 左指针
  let right = height.length - 1   // 右指针
  let maxArea = 0                 // 记录最大面积

  while (left < right) {
    // 计算当前容器面积
    // 高度 = min(左边高度, 右边高度)
    // 宽度 = right - left
    const area = Math.min(height[left], height[right]) * (right - left)
    maxArea = Math.max(maxArea, area)

    // 关键：移动较矮的一边
    // 因为面积受限于较矮的一边，移动较高的那边不可能增大面积
    if (height[left] < height[right]) {
      left++   // 左边矮，移动左指针
    } else {
      right--  // 右边矮或相等，移动右指针
    }
  }

  return maxArea
}
```

**考点：** 双指针、贪心思想

---

## 哈希表

### 5. 无重复字符的最长子串 (Medium) ⭐⭐⭐⭐⭐

**题目：** 找出不含重复字符的最长子串长度。

**示例：**
```
输入: s = "abcabcbb"
输出: 3
解释: 最长子串是 "abc"，长度为 3

输入: s = "bbbbb"
输出: 1
解释: 最长子串是 "b"，长度为 1

输入: s = "pwwkew"
输出: 3
解释: 最长子串是 "wke"，长度为 3
      注意："pwke" 是子序列，不是子串

输入: s = ""
输出: 0
```

**反例（注意子串是连续的）：**
```
输入: s = "abba"
输出: 2
解释: 最长子串是 "ab" 或 "ba"，长度为 2
      不能是 "aba"（包含重复的 'a'）
```

```javascript
/**
 * 无重复字符的最长子串 - 滑动窗口
 * 时间复杂度: O(n)
 * 空间复杂度: O(min(m, n)) m 为字符集大小
 * 
 * 核心思路:
 * - 维护一个滑动窗口 [start, end]
 * - 用哈希表记录每个字符的最新位置
 * - 遇到重复字符时，将窗口起点跳到重复字符的下一位
 * 
 * 过程演示: s = "abcabcbb"
 * - end=0: 'a', 窗口[0,0], "a", 长度1
 * - end=1: 'b', 窗口[0,1], "ab", 长度2
 * - end=2: 'c', 窗口[0,2], "abc", 长度3 ✓ 最长
 * - end=3: 'a'重复(位置0), 窗口跳到[1,3], "bca", 长度3
 * - end=4: 'b'重复(位置1), 窗口跳到[2,4], "cab", 长度3
 * - end=5: 'c'重复(位置2), 窗口跳到[3,5], "abc", 长度3
 * - end=6: 'b'重复(位置4), 窗口跳到[5,6], "cb", 长度2
 * - end=7: 'b'重复(位置6), 窗口跳到[7,7], "b", 长度1
 */
function lengthOfLongestSubstring(s) {
  const map = new Map()  // 存储字符 -> 最新索引
  let maxLen = 0
  let start = 0          // 窗口起点

  for (let end = 0; end < s.length; end++) {
    const char = s[end]

    // 如果字符已存在且在当前窗口内，移动窗口起点
    if (map.has(char) && map.get(char) >= start) {
      // 关键：直接跳到重复字符的下一位，而不是一步步移动
      start = map.get(char) + 1
    }

    // 更新字符的最新位置
    map.set(char, end)
    
    // 更新最大长度
    maxLen = Math.max(maxLen, end - start + 1)
  }

  return maxLen
}
```

**考点：** 滑动窗口、哈希表

---

### 6. 字母异位词分组 (Medium) ⭐⭐⭐

**题目：** 将字母异位词（相同字母重新排列）分组。

**示例：**
```
输入: strs = ["eat", "tea", "tan", "ate", "nat", "bat"]
输出: [["eat", "tea", "ate"], ["tan", "nat"], ["bat"]]
解释:
  - "eat", "tea", "ate" 都是字母异位词（都有 e, a, t）
  - "tan", "nat" 是字母异位词（都有 t, a, n）
  - "bat" 没有异位词

输入: strs = [""]
输出: [[""]]

输入: strs = ["a"]
输出: [["a"]]
```

**反例（不同的字母异位词组）：**
```
输入: strs = ["abc", "def", "cba", "fed"]
输出: [["abc", "cba"], ["def", "fed"]]
解释: "abc"和"cba"是一组，"def"和"fed"是另一组
```

```javascript
/**
 * 字母异位词分组 - 哈希表 + 排序
 * 时间复杂度: O(n * klogk)，n 是字符串数量，k 是字符串最大长度
 * 空间复杂度: O(n * k)
 * 
 * 核心思路:
 * 1. 字母异位词排序后得到相同的字符串
 * 2. 用排序后的字符串作为 key 分组
 * 
 * 例如: "eat" → 排序 → "aet"
 *       "tea" → 排序 → "aet"
 *       "ate" → 排序 → "aet"
 * 三者 key 相同，分到同一组
 */
function groupAnagrams(strs) {
  const map = new Map()

  for (const str of strs) {
    // 将字符串排序作为 key
    // "eat" → ['e','a','t'] → ['a','e','t'] → "aet"
    const key = str.split('').sort().join('')
    
    // 分组
    if (!map.has(key)) {
      map.set(key, [])
    }
    map.get(key).push(str)
  }

  // 返回所有分组
  return Array.from(map.values())
}

/**
 * 方法2: 计数法（不排序）
 * 适用于字符串只包含小写字母的情况
 * 时间复杂度: O(n * k)
 */
function groupAnagramsCount(strs) {
  const map = new Map()

  for (const str of strs) {
    // 用26个字母的计数作为 key
    const count = new Array(26).fill(0)
    for (const char of str) {
      count[char.charCodeAt(0) - 'a'.charCodeAt(0)]++
    }
    // 将计数数组转为字符串作为 key
    // 例如: "aabbcc" → "2#2#2#0#0#..."
    const key = count.join('#')

    if (!map.has(key)) {
      map.set(key, [])
    }
    map.get(key).push(str)
  }

  return Array.from(map.values())
}
```

**考点：** 哈希表、排序技巧

---

## 链表

### 7. 反转链表 (Easy) ⭐⭐⭐⭐⭐

**题目：** 反转单链表。

**示例：**
```
输入: 1 → 2 → 3 → 4 → 5 → null
输出: 5 → 4 → 3 → 2 → 1 → null

输入: 1 → 2 → null
输出: 2 → 1 → null

输入: null (空链表)
输出: null

输入: 1 → null (单节点)
输出: 1 → null
```

```javascript
/**
 * 反转链表 - 迭代法
 * 时间复杂度: O(n)
 * 空间复杂度: O(1)
 * 
 * 核心思路:
 * 1. 三个指针: prev, curr, next
 * 2. 遍历链表，逐个反转指针方向
 * 
 * 过程演示: 1 → 2 → 3 → null
 * 初始: prev=null, curr=1
 * 第1轮: next=2, 1→null, prev=1, curr=2  →  null ← 1   2 → 3
 * 第2轮: next=3, 2→1, prev=2, curr=3     →  null ← 1 ← 2   3
 * 第3轮: next=null, 3→2, prev=3, curr=null → null ← 1 ← 2 ← 3
 * 结束: 返回 prev=3
 */
function reverseList(head) {
  let prev = null   // 前一个节点，初始为 null
  let curr = head   // 当前节点

  while (curr) {
    const next = curr.next  // 先保存下一个节点，防止丢失
    curr.next = prev        // 反转：当前节点指向前一个节点
    prev = curr             // prev 前移
    curr = next             // curr 前移
  }

  return prev  // 返回新的头节点
}

/**
 * 反转链表 - 递归法
 * 时间复杂度: O(n)
 * 空间复杂度: O(n) - 递归调用栈
 * 
 * 核心思路:
 * 1. 递归到链表末尾，找到新的头节点
 * 2. 回溯时反转指针方向
 * 
 * 例如: 1 → 2 → 3 → null
 * 递归到 3，返回 3 作为 newHead
 * 回溯: 2.next.next = 2 → 3 → 2
 * 回溯: 1.next.next = 1 → 2 → 3 → 1
 * 最后: 1.next = null → 3 → 2 → 1 → null
 */
function reverseListRecursive(head) {
  // 终止条件：空节点或最后一个节点
  if (!head || !head.next) return head

  // 递归反转后面的链表
  const newHead = reverseListRecursive(head.next)
  
  // 反转当前节点和下一个节点的指针
  // head.next 是原来的下一个节点，让它指向 head
  head.next.next = head
  // 断开 head 原来的 next 指针
  head.next = null

  // 返回新的头节点（递归过程中始终是末尾节点）
  return newHead
}
```

**考点：** 链表操作、迭代/递归

---

### 8. 环形链表 (Easy) ⭐⭐⭐⭐

**题目：** 判断链表是否有环。

**示例：**
```
输入: 1 → 2 → 3 → 4 → 2 (指向节点2，形成环)
输出: true
解释: 链表中有一个环，尾部连接到第二个节点

输入: 1 → 2 → 3 → null
输出: false
解释: 链表中没有环

输入: 1 → 1 (单节点自环)
输出: true

输入: null (空链表)
输出: false
```

**反例（无环）：**
```
输入: 1 → 2 → 3 → 4 → 5 → null
输出: false
```

```javascript
/**
 * 环形链表 - 快慢指针 (Floyd 判圈算法)
 * 时间复杂度: O(n)
 * 空间复杂度: O(1)
 * 
 * 核心思路:
 * 1. 慢指针每次走 1 步，快指针每次走 2 步
 * 2. 如果有环，快指针最终会追上慢指针（相遇）
 * 3. 如果无环，快指针会先到达终点
 * 
 * 为什么一定会相遇？
 * - 设环长为 L，慢指针进环后，快慢指针距离每次减少 1
 * - 最终距离变为 0，即相遇
 * 
 * 类比：操场跑步，快的每秒2米，慢的每秒1米，迟早会套圈相遇
 */
function hasCycle(head) {
  // 空链表或单节点无环
  if (!head || !head.next) return false

  let slow = head   // 慢指针，每次走 1 步
  let fast = head   // 快指针，每次走 2 步

  while (fast && fast.next) {
    slow = slow.next         // 慢指针走 1 步
    fast = fast.next.next    // 快指针走 2 步

    // 如果相遇，说明有环
    if (slow === fast) return true
  }

  // 快指针到达终点，无环
  return false
}

/**
 * 方法2: 哈希表
 * 时间复杂度: O(n)
 * 空间复杂度: O(n)
 */
function hasCycleHashSet(head) {
  const visited = new Set()
  let curr = head

  while (curr) {
    // 如果节点已访问过，说明有环
    if (visited.has(curr)) return true
    
    visited.add(curr)
    curr = curr.next
  }

  return false
}
```

**考点：** 快慢指针、Floyd 判圈算法

---

### 9. 合并两个有序链表 (Easy) ⭐⭐⭐⭐

**题目：** 合并两个有序链表为一个新的有序链表。

**示例：**
```
输入: l1 = 1 → 2 → 4, l2 = 1 → 3 → 4
输出: 1 → 1 → 2 → 3 → 4 → 4

输入: l1 = null, l2 = null
输出: null

输入: l1 = null, l2 = 0 → 1 → 2
输出: 0 → 1 → 2

输入: l1 = 5 → 6 → 7, l2 = 1 → 2 → 3
输出: 1 → 2 → 3 → 5 → 6 → 7
```

```javascript
/**
 * 合并两个有序链表 - 迭代法
 * 时间复杂度: O(n + m)
 * 空间复杂度: O(1)
 * 
 * 核心思路:
 * 1. 使用虚拟头节点 (dummy) 简化边界处理
 * 2. 比较两个链表的当前节点，较小的接入结果链表
 * 3. 处理剩余节点
 * 
 * 过程演示:
 * l1: 1 → 2 → 4
 * l2: 1 → 3 → 4
 * 
 * 步骤: dummy → 1(l1) → 1(l2) → 2(l1) → 3(l2) → 4(l1) → 4(l2)
 */
function mergeTwoLists(l1, l2) {
  // 虚拟头节点：避免处理头节点的特殊情况
  const dummy = { next: null }
  let curr = dummy  // 当前指针

  // 当两个链表都不为空时
  while (l1 && l2) {
    // 比较当前节点值，较小的接入结果链表
    if (l1.val <= l2.val) {
      curr.next = l1
      l1 = l1.next
    } else {
      curr.next = l2
      l2 = l2.next
    }
    curr = curr.next
  }

  // 处理剩余节点（最多只有一个链表还有剩余）
  curr.next = l1 || l2

  return dummy.next
}

/**
 * 合并两个有序链表 - 递归法
 * 时间复杂度: O(n + m)
 * 空间复杂度: O(n + m) - 递归调用栈
 * 
 * 核心思路:
 * 每次递归选择较小的头节点，然后递归处理剩余部分
 */
function mergeTwoListsRecursive(l1, l2) {
  // 终止条件：任一链表为空
  if (!l1) return l2
  if (!l2) return l1

  // 选择较小的头节点
  if (l1.val <= l2.val) {
    // l1 较小，l1.next 指向合并后的剩余部分
    l1.next = mergeTwoListsRecursive(l1.next, l2)
    return l1
  } else {
    // l2 较小，l2.next 指向合并后的剩余部分
    l2.next = mergeTwoListsRecursive(l1, l2.next)
    return l2
  }
}
```

**考点：** 链表操作、递归

---

## 二叉树

### 10. 二叉树的最大深度 (Easy) ⭐⭐⭐⭐

**题目：** 求二叉树的最大深度。

**示例：**
```
输入:
        3
       / \
      9  20
        /  \
       15   7

输出: 3
解释: 深度为 3

输入: null (空树)
输出: 0

输入:
    1
     \
      2
       \
        3

输出: 3
解释: 只有右子树，深度为 3
```

```javascript
/**
 * 二叉树最大深度 - DFS 递归
 * 时间复杂度: O(n)
 * 空间复杂度: O(h) h 为树的高度，最坏 O(n)
 * 
 * 核心思路:
 * 树的深度 = max(左子树深度, 右子树深度) + 1
 * 
 * 过程演示:
 *         3
 *        / \
 *       9  20
 *         /  \
 *        15   7
 * 
 * maxDepth(3) = max(maxDepth(9), maxDepth(20)) + 1
 * maxDepth(9) = max(0, 0) + 1 = 1
 * maxDepth(20) = max(maxDepth(15), maxDepth(7)) + 1 = 2
 * maxDepth(15) = max(0, 0) + 1 = 1
 * maxDepth(7) = max(0, 0) + 1 = 1
 * 所以 maxDepth(3) = max(1, 2) + 1 = 3
 */
function maxDepth(root) {
  // 终止条件：空节点深度为 0
  if (!root) return 0

  // 递归计算左右子树深度
  const leftDepth = maxDepth(root.left)
  const rightDepth = maxDepth(root.right)

  // 当前节点深度 = max(左, 右) + 1
  return Math.max(leftDepth, rightDepth) + 1
}

/**
 * 二叉树最大深度 - BFS 层序遍历
 * 时间复杂度: O(n)
 * 空间复杂度: O(w) w 为树的最大宽度
 * 
 * 核心思路:
 * 一层一层遍历，层数即为深度
 */
function maxDepthBFS(root) {
  if (!root) return 0

  const queue = [root]
  let depth = 0

  while (queue.length) {
    const size = queue.length  // 当前层的节点数
    depth++                    // 进入新的一层

    // 遍历当前层的所有节点
    for (let i = 0; i < size; i++) {
      const node = queue.shift()
      
      // 将下一层的节点加入队列
      if (node.left) queue.push(node.left)
      if (node.right) queue.push(node.right)
    }
  }

  return depth
}
```

**考点：** DFS/BFS、递归

---

### 11. 翻转二叉树 (Easy) ⭐⭐⭐

**题目：** 翻转二叉树（每个节点的左右子树交换）。

**示例：**
```
输入:
        4
       / \
      2   7
     / \ / \
    1  3 6  9

输出:
        4
       / \
      7   2
     / \ / \
    9  6 3  1

输入: null
输出: null

输入:
    1
   /
  2

输出:
    1
     \
      2
```

```javascript
/**
 * 翻转二叉树 - 递归
 * 时间复杂度: O(n)
 * 空间复杂度: O(h) h 为树的高度
 * 
 * 核心思路:
 * 1. 交换当前节点的左右子树
 * 2. 递归处理左右子树
 * 
 * 名言: "Google: 90% of our engineers use the software you wrote (Homebrew), 
 *        but you can't invert a binary tree on a whiteboard so f*** off."
 *        —— Max Howell (Homebrew 作者)
 */
function invertTree(root) {
  // 终止条件：空节点无需翻转
  if (!root) return null

  // 交换左右子树（使用解构赋值）
  [root.left, root.right] = [root.right, root.left]

  // 递归翻转左右子树
  invertTree(root.left)
  invertTree(root.right)

  return root
}

/**
 * 翻转二叉树 - BFS 迭代
 * 时间复杂度: O(n)
 * 空间复杂度: O(w) w 为树的最大宽度
 */
function invertTreeBFS(root) {
  if (!root) return null

  const queue = [root]

  while (queue.length) {
    const node = queue.shift()

    // 交换左右子树
    [node.left, node.right] = [node.right, node.left]

    // 将子节点加入队列
    if (node.left) queue.push(node.left)
    if (node.right) queue.push(node.right)
  }

  return root
}
```

**考点：** 递归、树操作

---

### 12. 验证二叉搜索树 (Medium) ⭐⭐⭐⭐

**题目：** 判断是否为有效的二叉搜索树。

**BST 定义：** 左子树所有节点 < 根节点 < 右子树所有节点

**示例：**
```
输入:
    2
   / \
  1   3

输出: true
解释: 1 < 2 < 3，满足 BST 条件

输入:
    5
   / \
  1   4
     / \
    3   6

输出: false
解释: 根节点值为5，但右子树中有节点3 < 5，不满足 BST 条件
      虽然 3 < 4，但 3 < 5，违反了 BST 规则
```

**反例（常见错误理解）：**
```
输入:
    10
   /  \
  5   15
      / \
     6   20

输出: false
解释: 虽然局部看 6 < 15 < 20
      但 6 在 10 的右子树中，应该 > 10
      实际 6 < 10，所以不是有效 BST
```

```javascript
/**
 * 验证二叉搜索树 - 方法1：中序遍历
 * 时间复杂度: O(n)
 * 空间复杂度: O(h)
 * 
 * 核心思路:
 * BST 的中序遍历是递增序列
 * 如果中序遍历出现非递增情况，则不是 BST
 */
function isValidBST(root) {
  let prev = -Infinity  // 记录前一个节点的值

  function inorder(node) {
    if (!node) return true

    // 1. 递归左子树
    if (!inorder(node.left)) return false

    // 2. 检查当前节点是否大于前一个节点
    if (node.val <= prev) return false
    prev = node.val

    // 3. 递归右子树
    return inorder(node.right)
  }

  return inorder(root)
}

/**
 * 验证二叉搜索树 - 方法2：递归传递范围
 * 时间复杂度: O(n)
 * 空间复杂度: O(h)
 * 
 * 核心思路:
 * 每个节点都有一个允许的取值范围 (min, max)
 * - 根节点范围: (-∞, +∞)
 * - 左子节点范围: (父节点的min, 父节点的值)
 * - 右子节点范围: (父节点的值, 父节点的max)
 * 
 * 过程演示:
 *         5
 *        / \
 *       3   7
 *      / \
 *     1   4
 * 
 * isValidBST(5, -∞, +∞)
 *   isValidBST(3, -∞, 5)   ✓  -∞ < 3 < 5
 *     isValidBST(1, -∞, 3)   ✓  -∞ < 1 < 3
 *     isValidBST(4, 3, 5)    ✓  3 < 4 < 5
 *   isValidBST(7, 5, +∞)  ✓  5 < 7 < +∞
 */
function isValidBSTRange(root, min = -Infinity, max = Infinity) {
  // 空节点是有效的
  if (!root) return true

  // 检查当前节点是否在有效范围内
  if (root.val <= min || root.val >= max) return false

  // 递归检查左右子树
  // 左子树: 所有值必须 < root.val，所以 max = root.val
  // 右子树: 所有值必须 > root.val，所以 min = root.val
  return isValidBSTRange(root.left, min, root.val) &&
         isValidBSTRange(root.right, root.val, max)
}
```

**考点：** BST 特性、中序遍历

---

## 动态规划

### 13. 爬楼梯 (Easy) ⭐⭐⭐⭐⭐

**题目：** 每次 1 或 2 步，爬到 n 阶有多少种方法。

**示例：**
```
输入: n = 2
输出: 2
解释: 有两种方法爬到楼顶
      1. 1 阶 + 1 阶
      2. 2 阶

输入: n = 3
输出: 3
解释: 有三种方法爬到楼顶
      1. 1 阶 + 1 阶 + 1 阶
      2. 1 阶 + 2 阶
      3. 2 阶 + 1 阶

输入: n = 4
输出: 5
解释: 有五种方法
      1+1+1+1, 1+1+2, 1+2+1, 2+1+1, 2+2

输入: n = 1
输出: 1
```

```javascript
/**
 * 爬楼梯 - 动态规划（空间优化版）
 * 时间复杂度: O(n)
 * 空间复杂度: O(1)
 * 
 * 核心思路:
 * 到达第 i 阶的方法数 = 从第 i-1 阶跨 1 步 + 从第 i-2 阶跨 2 步
 * dp[i] = dp[i-1] + dp[i-2]
 * 
 * 本质就是斐波那契数列！
 * 
 * 过程演示: n = 5
 * dp[1] = 1 (只有一种: 1)
 * dp[2] = 2 (两种: 1+1 或 2)
 * dp[3] = dp[2] + dp[1] = 2 + 1 = 3
 * dp[4] = dp[3] + dp[2] = 3 + 2 = 5
 * dp[5] = dp[4] + dp[3] = 5 + 3 = 8
 */
function climbStairs(n) {
  // 边界情况
  if (n <= 2) return n

  let prev1 = 1  // dp[i-2]，初始为 dp[1]
  let prev2 = 2  // dp[i-1]，初始为 dp[2]

  for (let i = 3; i <= n; i++) {
    const curr = prev1 + prev2  // dp[i] = dp[i-1] + dp[i-2]
    prev1 = prev2               // 滚动更新
    prev2 = curr
  }

  return prev2
}

/**
 * 爬楼梯 - 完整动态规划版
 * 时间复杂度: O(n)
 * 空间复杂度: O(n)
 */
function climbStairsDP(n) {
  if (n <= 2) return n

  const dp = new Array(n + 1)
  dp[1] = 1  // 1 阶只有 1 种方法
  dp[2] = 2  // 2 阶有 2 种方法

  for (let i = 3; i <= n; i++) {
    dp[i] = dp[i - 1] + dp[i - 2]
  }

  return dp[n]
}

/**
 * 进阶：如果每次可以爬 1、2 或 3 阶呢？
 * dp[i] = dp[i-1] + dp[i-2] + dp[i-3]
 */
function climbStairs3Steps(n) {
  if (n <= 2) return n
  if (n === 3) return 4

  let prev1 = 1   // dp[i-3]
  let prev2 = 2   // dp[i-2]
  let prev3 = 4   // dp[i-1]

  for (let i = 4; i <= n; i++) {
    const curr = prev1 + prev2 + prev3
    prev1 = prev2
    prev2 = prev3
    prev3 = curr
  }

  return prev3
}
```

**考点：** 动态规划基础、斐波那契

---

### 14. 最大子数组和 (Medium) ⭐⭐⭐⭐⭐

**题目：** 找出连续子数组的最大和。

**示例：**
```
输入: nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
输出: 6
解释: 最大子数组是 [4, -1, 2, 1]，和为 6

输入: nums = [1]
输出: 1
解释: 最大子数组就是 [1]

输入: nums = [5, 4, -1, 7, 8]
输出: 23
解释: 最大子数组是 [5, 4, -1, 7, 8]，和为 23
```

**反例（全负数）：**
```
输入: nums = [-2, -3, -1, -5]
输出: -1
解释: 最大子数组是 [-1]，和为 -1
      即使所有数都是负数，也要选一个最大的
```

```javascript
/**
 * 最大子数组和 - Kadane 算法（动态规划）
 * 时间复杂度: O(n)
 * 空间复杂度: O(1)
 * 
 * 核心思路:
 * dp[i] 表示以 nums[i] 结尾的最大子数组和
 * dp[i] = max(nums[i], dp[i-1] + nums[i])
 * 
 * 决策: 要么加入前面的子数组，要么从当前重新开始
 * - 如果前面的和 < 0，则拖累当前，不如重新开始
 * - 如果前面的和 >= 0，则加入前面
 * 
 * 过程演示: nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
 * i=0: current=-2, max=-2
 * i=1: current=max(1, -2+1)=1, max=max(-2,1)=1     ← 重新开始
 * i=2: current=max(-3, 1-3)=-2, max=1              ← 加入前面
 * i=3: current=max(4, -2+4)=4, max=4              ← 重新开始
 * i=4: current=max(-1, 4-1)=3, max=4              ← 加入前面
 * i=5: current=max(2, 3+2)=5, max=5               ← 加入前面
 * i=6: current=max(1, 5+1)=6, max=6               ← 加入前面 ✓ 最大
 * i=7: current=max(-5, 6-5)=1, max=6              ← 加入前面
 * i=8: current=max(4, 1+4)=5, max=6               ← 加入前面
 */
function maxSubArray(nums) {
  let maxSum = nums[0]      // 记录全局最大和
  let currentSum = nums[0]  // 记录以当前元素结尾的最大和

  for (let i = 1; i < nums.length; i++) {
    // 核心决策：加入前面 or 重新开始
    currentSum = Math.max(nums[i], currentSum + nums[i])
    
    // 更新全局最大值
    maxSum = Math.max(maxSum, currentSum)
  }

  return maxSum
}

/**
 * 进阶：返回最大子数组的起始和结束索引
 */
function maxSubArrayWithIndex(nums) {
  let maxSum = nums[0]
  let currentSum = nums[0]
  let start = 0, end = 0, tempStart = 0

  for (let i = 1; i < nums.length; i++) {
    if (nums[i] > currentSum + nums[i]) {
      // 重新开始
      currentSum = nums[i]
      tempStart = i
    } else {
      // 加入前面
      currentSum += nums[i]
    }

    if (currentSum > maxSum) {
      maxSum = currentSum
      start = tempStart
      end = i
    }
  }

  return { maxSum, start, end }
}
```

**考点：** 动态规划、Kadane 算法

---

### 15. 买卖股票的最佳时机 (Easy) ⭐⭐⭐⭐

**题目：** 只能买卖一次，求最大利润。

**示例：**
```
输入: prices = [7, 1, 5, 3, 6, 4]
输出: 5
解释: 在第 2 天买入（价格=1），第 5 天卖出（价格=6），利润=6-1=5
      注意：不能在第一天买入后第二天卖出（利润-6），要找最大利润

输入: prices = [7, 6, 4, 3, 1]
输出: 0
解释: 价格持续下跌，无法获利，返回 0

输入: prices = [1, 2]
输出: 1
解释: 第一天买入，第二天卖出
```

**反例（价格持续下跌）：**
```
输入: prices = [5, 4, 3, 2, 1]
输出: 0
解释: 任何买卖都会亏损，所以不交易，利润为 0
```

```javascript
/**
 * 买卖股票的最佳时机 - 一次遍历
 * 时间复杂度: O(n)
 * 空间复杂度: O(1)
 * 
 * 核心思路:
 * 1. 记录到目前为止的最低价格
 * 2. 计算当前价格 - 最低价格，得到当前利润
 * 3. 更新最大利润
 * 
 * 过程演示: prices = [7, 1, 5, 3, 6, 4]
 * i=0: price=7, minPrice=7, profit=0, maxProfit=0
 * i=1: price=1, minPrice=1, profit=0, maxProfit=0
 * i=2: price=5, minPrice=1, profit=4, maxProfit=4
 * i=3: price=3, minPrice=1, profit=2, maxProfit=4
 * i=4: price=6, minPrice=1, profit=5, maxProfit=5 ✓
 * i=5: price=4, minPrice=1, profit=3, maxProfit=5
 */
function maxProfit(prices) {
  let minPrice = Infinity  // 记录到目前为止的最低价格
  let maxProfit = 0        // 记录最大利润

  for (const price of prices) {
    // 更新最低价格
    minPrice = Math.min(minPrice, price)
    
    // 计算如果在当前价格卖出的利润，并更新最大利润
    maxProfit = Math.max(maxProfit, price - minPrice)
  }

  return maxProfit
}

/**
 * 进阶：买卖股票系列问题
 * 
 * 1. 只能买卖一次 → 本题
 * 2. 可以买卖多次（无限次）→ 只要涨就卖
 * 3. 最多买卖两次 → 分成两部分分别求最大利润
 * 4. 最多买卖 k 次 → 动态规划
 * 5. 有冷冻期 → 状态机
 */

// 可以买卖多次的情况
function maxProfitMultiple(prices) {
  let profit = 0
  for (let i = 1; i < prices.length; i++) {
    // 只要今天比昨天高，就卖出获利
    if (prices[i] > prices[i - 1]) {
      profit += prices[i] - prices[i - 1]
    }
  }
  return profit
}
```

**考点：** 贪心、一次遍历

---

## 回溯算法

### 16. 全排列 (Medium) ⭐⭐⭐⭐

**题目：** 返回数组的所有排列。

**示例：**
```
输入: nums = [1, 2, 3]
输出: [[1,2,3], [1,3,2], [2,1,3], [2,3,1], [3,1,2], [3,2,1]]
解释: 3个不同的数，排列数 = 3! = 6 种

输入: nums = [0, 1]
输出: [[0,1], [1,0]]

输入: nums = [1]
输出: [[1]]
```

**注意：** 如果数组有重复元素，需要去重

```javascript
/**
 * 全排列 - 回溯法
 * 时间复杂度: O(n * n!)
 * 空间复杂度: O(n)
 * 
 * 核心思路:
 * 1. 用 used 数组标记已使用的元素
 * 2. 递归构建排列
 * 3. 回溯时撤销选择
 * 
 * 回溯树（决策树）:
 *                      []
 *         /           |           \
 *       [1]          [2]          [3]
 *      /   \        /   \        /   \
 *   [1,2] [1,3]  [2,1] [2,3]  [3,1] [3,2]
 *    |     |      |     |      |     |
 * [1,2,3][1,3,2][2,1,3][2,3,1][3,1,2][3,2,1]
 */
function permute(nums) {
  const result = []
  const used = new Array(nums.length).fill(false)  // 标记元素是否已使用

  function backtrack(path) {
    // 终止条件：路径长度等于数组长度
    if (path.length === nums.length) {
      result.push([...path])  // 注意：要拷贝一份
      return
    }

    // 遍历所有选择
    for (let i = 0; i < nums.length; i++) {
      // 跳过已使用的元素
      if (used[i]) continue

      // 做选择
      used[i] = true
      path.push(nums[i])

      // 递归
      backtrack(path)

      // 撤销选择（回溯）
      path.pop()
      used[i] = false
    }
  }

  backtrack([])
  return result
}

/**
 * 进阶：有重复元素的全排列（需要去重）
 * 
 * 示例:
 * 输入: nums = [1, 1, 2]
 * 输出: [[1,1,2], [1,2,1], [2,1,1]]
 * 注意：只有 3 种，而不是 3! = 6 种
 */
function permuteUnique(nums) {
  const result = []
  const used = new Array(nums.length).fill(false)
  
  // 排序：方便去重
  nums.sort((a, b) => a - b)

  function backtrack(path) {
    if (path.length === nums.length) {
      result.push([...path])
      return
    }

    for (let i = 0; i < nums.length; i++) {
      if (used[i]) continue
      
      // 去重：当前元素与前一个相同，且前一个未使用
      // 说明这是同一层的选择，跳过
      if (i > 0 && nums[i] === nums[i - 1] && !used[i - 1]) continue

      used[i] = true
      path.push(nums[i])

      backtrack(path)

      path.pop()
      used[i] = false
    }
  }

  backtrack([])
  return result
}
```

**考点：** 回溯模板、排列组合

---

### 17. 子集 (Medium) ⭐⭐⭐⭐

**题目：** 返回数组所有可能的子集。

**示例：**
```
输入: nums = [1, 2, 3]
输出: [[], [1], [2], [1,2], [3], [1,3], [2,3], [1,2,3]]
解释: 子集数 = 2^3 = 8 种

输入: nums = [0]
输出: [[], [0]]

输入: nums = [1, 2]
输出: [[], [1], [2], [1,2]]
```

```javascript
/**
 * 子集 - 回溯法
 * 时间复杂度: O(n * 2^n)
 * 空间复杂度: O(n)
 * 
 * 核心思路:
 * 1. 每个节点都是一个子集，都要加入结果
 * 2. 用 start 避免重复（只选后面的元素）
 * 
 * 回溯树:
 *           []
 *      /    |    \
 *    [1]   [2]   [3]
 *   /  \     |
 * [1,2][1,3] [2,3]
 *   |
 * [1,2,3]
 */
function subsets(nums) {
  const result = []

  function backtrack(start, path) {
    // 每个节点都是一个子集，都要加入结果
    result.push([...path])

    // 从 start 开始，避免重复选择
    for (let i = start; i < nums.length; i++) {
      // 做选择
      path.push(nums[i])

      // 递归：从 i+1 开始，不选前面的元素
      backtrack(i + 1, path)

      // 撤销选择
      path.pop()
    }
  }

  backtrack(0, [])
  return result
}

/**
 * 方法2: 位运算法
 * 时间复杂度: O(n * 2^n)
 * 空间复杂度: O(n)
 * 
 * 核心思路:
 * n 个元素，每个元素选或不选，共 2^n 种情况
 * 用二进制表示每种情况
 * 
 * 例如 nums = [1, 2, 3]
 * 000 → []
 * 001 → [1]
 * 010 → [2]
 * 011 → [1, 2]
 * 100 → [3]
 * 101 → [1, 3]
 * 110 → [2, 3]
 * 111 → [1, 2, 3]
 */
function subsetsBit(nums) {
  const result = []
  const n = nums.length
  const total = 1 << n  // 2^n

  for (let mask = 0; mask < total; mask++) {
    const subset = []
    
    // 检查每一位
    for (let i = 0; i < n; i++) {
      if (mask & (1 << i)) {  // 第 i 位是 1
        subset.push(nums[i])
      }
    }
    
    result.push(subset)
  }

  return result
}

/**
 * 进阶：有重复元素的子集（需要去重）
 * 
 * 输入: nums = [1, 2, 2]
 * 输出: [[], [1], [2], [1,2], [2,2], [1,2,2]]
 */
function subsetsWithDup(nums) {
  const result = []
  
  // 排序：方便去重
  nums.sort((a, b) => a - b)

  function backtrack(start, path) {
    result.push([...path])

    for (let i = start; i < nums.length; i++) {
      // 去重：跳过同一层重复的元素
      if (i > start && nums[i] === nums[i - 1]) continue

      path.push(nums[i])
      backtrack(i + 1, path)
      path.pop()
    }
  }

  backtrack(0, [])
  return result
}
```

**考点：** 回溯、组合问题

---

## 其他高频题

### 18. 有效的括号 (Easy) ⭐⭐⭐⭐⭐

**题目：** 判断括号是否有效匹配。

**示例：**
```
输入: s = "()"
输出: true

输入: s = "()[]{}"
输出: true

输入: s = "(]"
输出: false
解释: 小括号不能和大括号匹配

输入: s = "([)]"
输出: false
解释: 括号必须正确嵌套

输入: s = "{[]}"
输出: true
解释: 正确嵌套
```

**反例（常见错误）：**
```
输入: s = "([)]"
输出: false
解释: 虽然 ( 和 ) 匹配，[ 和 ] 匹配
      但它们交错出现，不是有效的嵌套

输入: s = "((("
输出: false
解释: 只有左括号，没有右括号匹配

输入: s = ")))"
输出: false
解释: 只有右括号，没有左括号匹配
```

```javascript
/**
 * 有效的括号 - 栈
 * 时间复杂度: O(n)
 * 空间复杂度: O(n)
 * 
 * 核心思路:
 * 1. 遇到左括号入栈
 * 2. 遇到右括号，检查栈顶是否匹配
 * 3. 最后栈应该为空
 * 
 * 过程演示: s = "{[()]}"
 * '{' → 入栈 → ['{']
 * '[' → 入栈 → ['{', '[']
 * '(' → 入栈 → ['{', '[', '(']
 * ')' → 出栈 '(' 匹配 ✓ → ['{', '[']
 * ']' → 出栈 '[' 匹配 ✓ → ['{']
 * '}' → 出栈 '{' 匹配 ✓ → []
 * 栈空，返回 true
 */
function isValid(s) {
  const stack = []
  
  // 右括号 → 对应的左括号
  const map = {
    ')': '(',
    ']': '[',
    '}': '{'
  }

  for (const char of s) {
    if (char in map) {
      // 是右括号，检查栈顶
      const top = stack.pop()
      
      // 栈顶必须是对应的左括号
      if (top !== map[char]) {
        return false
      }
    } else {
      // 是左括号，入栈
      stack.push(char)
    }
  }

  // 栈必须为空（所有左括号都匹配了）
  return stack.length === 0
}

/**
 * 进阶：最长有效括号（Hard）
 * 
 * 输入: s = "(()"
 * 输出: 2  → "()"
 * 
 * 输入: s = ")()())"
 * 输出: 4  → "()()"
 */
function longestValidParentheses(s) {
  let maxLen = 0
  const stack = [-1]  // 栈底存 -1，方便计算长度

  for (let i = 0; i < s.length; i++) {
    if (s[i] === '(') {
      stack.push(i)
    } else {
      stack.pop()
      
      if (stack.length === 0) {
        stack.push(i)  // 更新基准位置
      } else {
        maxLen = Math.max(maxLen, i - stack[stack.length - 1])
      }
    }
  }

  return maxLen
}
```

**考点：** 栈的应用

---

### 19. 合并区间 (Medium) ⭐⭐⭐⭐

**题目：** 合并重叠区间。

**示例：**
```
输入: intervals = [[1,3], [2,6], [8,10], [15,18]]
输出: [[1,6], [8,10], [15,18]]
解释: [1,3] 和 [2,6] 重叠，合并为 [1,6]

输入: intervals = [[1,4], [4,5]]
输出: [[1,5]]
解释: [1,4] 和 [4,5] 在端点重叠，合并为 [1,5]

输入: intervals = [[1,4], [2,3]]
输出: [[1,4]]
解释: [2,3] 完全在 [1,4] 内部
```

**反例（不重叠的情况）：**
```
输入: intervals = [[1,2], [3,4], [5,6]]
输出: [[1,2], [3,4], [5,6]]
解释: 没有重叠，保持原样
```

```javascript
/**
 * 合并区间 - 排序 + 遍历
 * 时间复杂度: O(n logn)
 * 空间复杂度: O(n)
 * 
 * 核心思路:
 * 1. 按起点排序
 * 2. 遍历，如果当前区间与上一个重叠则合并
 * 
 * 判断重叠: current[0] <= last[1]
 * 合并: last[1] = max(last[1], current[1])
 * 
 * 过程演示: [[1,3], [2,6], [8,10], [15,18]]
 * 
 * 排序后: [[1,3], [2,6], [8,10], [15,18]] (已排序)
 * 
 * result = [[1,3]]
 * 
 * [2,6]: 2 <= 3，重叠
 *        合并 → result = [[1,6]]
 * 
 * [8,10]: 8 > 6，不重叠
 *         添加 → result = [[1,6], [8,10]]
 * 
 * [15,18]: 15 > 10，不重叠
 *          添加 → result = [[1,6], [8,10], [15,18]]
 */
function merge(intervals) {
  if (!intervals.length) return []

  // 按起点排序
  intervals.sort((a, b) => a[0] - b[0])

  const result = [intervals[0]]

  for (let i = 1; i < intervals.length; i++) {
    const current = intervals[i]
    const last = result[result.length - 1]

    // 判断是否重叠
    if (current[0] <= last[1]) {
      // 重叠：合并，更新右边界
      last[1] = Math.max(last[1], current[1])
    } else {
      // 不重叠：添加新区间
      result.push(current)
    }
  }

  return result
}

/**
 * 进阶：插入新区间
 * 
 * 输入: intervals = [[1,3], [6,9]], newInterval = [2,5]
 * 输出: [[1,5], [6,9]]
 */
function insert(intervals, newInterval) {
  const result = []
  let i = 0

  // 添加所有在 newInterval 之前的区间
  while (i < intervals.length && intervals[i][1] < newInterval[0]) {
    result.push(intervals[i])
    i++
  }

  // 合并所有与 newInterval 重叠的区间
  while (i < intervals.length && intervals[i][0] <= newInterval[1]) {
    newInterval[0] = Math.min(newInterval[0], intervals[i][0])
    newInterval[1] = Math.max(newInterval[1], intervals[i][1])
    i++
  }
  result.push(newInterval)

  // 添加剩余区间
  while (i < intervals.length) {
    result.push(intervals[i])
    i++
  }

  return result
}
```

**考点：** 排序、区间问题

---

### 20. LRU 缓存 (Medium) ⭐⭐⭐⭐⭐

**题目：** 实现 LRU 缓存机制。

**LRU 定义：** Least Recently Used，最近最少使用
- get(key): 返回值，并将该 key 标记为最近使用
- put(key, value): 插入/更新，超出容量时删除最久未使用的

**示例：**
```
capacity = 2

put(1, 1)     // 缓存: {1=1}
put(2, 2)     // 缓存: {1=1, 2=2}
get(1)        // 返回 1，缓存: {2=2, 1=1} (1 变成最近使用)
put(3, 3)     // 容量满，删除最久未使用的 2，缓存: {1=1, 3=3}
get(2)        // 返回 -1 (未找到)
put(4, 4)     // 容量满，删除最久未使用的 1，缓存: {3=3, 4=4}
get(1)        // 返回 -1 (未找到)
get(3)        // 返回 3
get(4)        // 返回 4
```

**反例（容量为 1）：**
```
capacity = 1

put(1, 1)     // 缓存: {1=1}
put(2, 2)     // 容量满，删除 1，缓存: {2=2}
get(1)        // 返回 -1
get(2)        // 返回 2
```

```javascript
/**
 * LRU 缓存 - 利用 JavaScript Map 的有序性
 * 
 * JavaScript 的 Map 是按插入顺序迭代的
 * - 最近使用的放在最后
 * - 最久未使用的在最前面
 * 
 * 时间复杂度: get O(1), put O(1)
 * 空间复杂度: O(capacity)
 */
class LRUCache {
  constructor(capacity) {
    this.capacity = capacity
    this.cache = new Map()  // key -> value，有序
  }

  /**
   * 获取值，并标记为最近使用
   */
  get(key) {
    if (!this.cache.has(key)) return -1

    // 标记为最近使用：删除后重新插入（会移到末尾）
    const value = this.cache.get(key)
    this.cache.delete(key)
    this.cache.set(key, value)

    return value
  }

  /**
   * 插入/更新值
   */
  put(key, value) {
    // 如果已存在，先删除
    if (this.cache.has(key)) {
      this.cache.delete(key)
    }

    // 插入到末尾（最近使用）
    this.cache.set(key, value)

    // 超出容量，删除最久未使用的（第一个）
    if (this.cache.size > this.capacity) {
      // keys().next().value 获取第一个 key
      const firstKey = this.cache.keys().next().value
      this.cache.delete(firstKey)
    }
  }
}

/**
 * 进阶：手动实现双向链表 + 哈希表
 * 这是面试中更常见的实现方式
 */
class LRUCacheAdvanced {
  constructor(capacity) {
    this.capacity = capacity
    this.map = new Map()  // key -> Node

    // 虚拟头尾节点，方便操作
    this.head = { key: 0, val: 0, prev: null, next: null }
    this.tail = { key: 0, val: 0, prev: null, next: null }
    this.head.next = this.tail
    this.tail.prev = this.head
  }

  // 删除节点
  removeNode(node) {
    node.prev.next = node.next
    node.next.prev = node.prev
  }

  // 添加到头部（最近使用）
  addToHead(node) {
    node.next = this.head.next
    node.prev = this.head
    this.head.next.prev = node
    this.head.next = node
  }

  // 移动到头部
  moveToHead(node) {
    this.removeNode(node)
    this.addToHead(node)
  }

  // 删除尾部节点（最久未使用）
  removeTail() {
    const node = this.tail.prev
    this.removeNode(node)
    return node.key
  }

  get(key) {
    if (!this.map.has(key)) return -1

    const node = this.map.get(key)
    this.moveToHead(node)
    return node.val
  }

  put(key, value) {
    if (this.map.has(key)) {
      const node = this.map.get(key)
      node.val = value
      this.moveToHead(node)
    } else {
      const node = { key, val: value, prev: null, next: null }
      this.map.set(key, node)
      this.addToHead(node)

      if (this.map.size > this.capacity) {
        const removedKey = this.removeTail()
        this.map.delete(removedKey)
      }
    }
  }
}
```

**考点：** 数据结构设计、Map/双向链表

---

## 算法模板总结

### 双指针模板

```javascript
/**
 * 双指针 - 左右指针
 * 适用场景: 有序数组、从两端向中间遍历
 * 
 * 典型题目:
 * - 两数之和 II（有序数组）
 * - 三数之和
 * - 盛最多水的容器
 * - 反转字符串
 */
function twoPointersLeftRight(arr) {
  let left = 0                // 左指针
  let right = arr.length - 1  // 右指针

  while (left < right) {
    // 处理当前区间
    const result = handle(arr[left], arr[right])

    // 根据条件移动指针
    if (shouldMoveLeft) {
      left++   // 左指针右移
    } else {
      right--  // 右指针左移
    }
  }
}

/**
 * 双指针 - 快慢指针
 * 适用场景: 链表问题、数组原地去重/移除
 * 
 * 典型题目:
 * - 环形链表
 * - 链表中点
 * - 移除元素
 * - 移动零
 */
function twoPointersFastSlow(arr) {
  let slow = 0  // 慢指针：指向下一个有效位置

  for (let fast = 0; fast < arr.length; fast++) {
    // 快指针遍历所有元素
    // 慢指针只记录有效元素

    if (isValid(arr[fast])) {
      arr[slow] = arr[fast]  // 或交换
      slow++
    }
  }

  return slow  // 返回有效元素个数
}
```

### 滑动窗口模板

```javascript
/**
 * 滑动窗口
 * 适用场景: 子串/子数组问题
 * 
 * 典型题目:
 * - 无重复字符的最长子串
 * - 最小覆盖子串
 * - 长度最小的子数组
 * - 找到字符串中所有字母异位词
 */
function slidingWindow(s) {
  const window = new Map()  // 窗口内字符计数
  let left = 0              // 窗口左边界
  let result = 0            // 结果

  for (let right = 0; right < s.length; right++) {
    // 1. 扩大窗口：加入右边界字符
    const charRight = s[right]
    window.set(charRight, (window.get(charRight) || 0) + 1)

    // 2. 判断是否需要缩小窗口
    while (needShrink(window)) {
      // 3. 缩小窗口：移除左边界字符
      const charLeft = s[left]
      window.set(charLeft, window.get(charLeft) - 1)
      if (window.get(charLeft) === 0) {
        window.delete(charLeft)
      }
      left++
    }

    // 4. 更新结果
    result = Math.max(result, right - left + 1)
  }

  return result
}
```

### 回溯模板

```javascript
/**
 * 回溯法
 * 适用场景: 排列、组合、子集、棋盘问题
 * 
 * 典型题目:
 * - 全排列
 * - 子集
 * - 组合总和
 * - N皇后
 * - 电话号码的字母组合
 */
function backtrackTemplate(nums) {
  const result = []

  /**
   * 回溯函数
   * @param {Array} path - 当前路径
   * @param {number} start - 起始位置（组合问题用）
   * @param {Array} used - 已使用标记（排列问题用）
   */
  function backtrack(path, start, used) {
    // 终止条件：路径满足要求
    if (path.length === target) {
      result.push([...path])  // 注意拷贝
      return
    }

    // 遍历选择
    for (let i = start; i < nums.length; i++) {
      // 剪枝：跳过无效选择
      if (used && used[i]) continue
      if (needsPruning(i)) continue

      // 做选择
      path.push(nums[i])
      if (used) used[i] = true

      // 递归
      // 排列问题：从 0 开始（有 used 数组）
      // 组合问题：从 i+1 开始（避免重复）
      backtrack(path, used ? 0 : i + 1, used)

      // 撤销选择
      path.pop()
      if (used) used[i] = false
    }
  }

  backtrack([], 0, new Array(nums.length).fill(false))
  return result
}
```

### BFS 模板

```javascript
/**
 * BFS 广度优先搜索
 * 适用场景: 层序遍历、最短路径、图的最短距离
 * 
 * 典型题目:
 * - 二叉树层序遍历
 * - 二叉树的最大深度
 * - 最短路径
 * - 岛屿数量
 */
function bfsTemplate(root) {
  if (!root) return []

  const queue = [root]       // 队列
  const visited = new Set()  // 已访问集合（图问题需要）
  const result = []

  while (queue.length) {
    const levelSize = queue.length  // 当前层的节点数
    const level = []

    // 遍历当前层
    for (let i = 0; i < levelSize; i++) {
      const node = queue.shift()

      // 图问题：检查是否已访问
      if (visited.has(node)) continue
      visited.add(node)

      // 处理当前节点
      level.push(node.val)

      // 添加下一层的节点
      if (node.left) queue.push(node.left)
      if (node.right) queue.push(node.right)
    }

    result.push(level)
  }

  return result
}

/**
 * BFS 最短路径模板
 */
function bfsShortestPath(start, end) {
  const queue = [start]
  const visited = new Set([start])
  let distance = 0

  while (queue.length) {
    const size = queue.length

    for (let i = 0; i < size; i++) {
      const current = queue.shift()

      // 找到目标
      if (current === end) return distance

      // 遍历邻居
      for (const neighbor of getNeighbors(current)) {
        if (!visited.has(neighbor)) {
          visited.add(neighbor)
          queue.push(neighbor)
        }
      }
    }

    distance++
  }

  return -1  // 未找到
}
```

### DFS 模板

```javascript
/**
 * DFS 深度优先搜索
 * 适用场景: 树的遍历、图的遍历、路径问题
 * 
 * 典型题目:
 * - 二叉树的所有路径
 * - 岛屿数量
 * - 全排列
 */
function dfsTemplate(root) {
  const result = []

  function dfs(node, path) {
    // 终止条件
    if (!node) return

    // 到达叶子节点
    if (!node.left && !node.right) {
      result.push([...path, node.val])
      return
    }

    // 递归左右子树
    dfs(node.left, [...path, node.val])
    dfs(node.right, [...path, node.val])
  }

  dfs(root, [])
  return result
}
```

---

## 题目分类统计

| 类别 | 题目数量 | 题号 |
|------|---------|------|
| 数组/双指针 | 4 | 两数之和、移动零、三数之和、盛水 |
| 哈希表 | 2 | 无重复子串、字母异位词 |
| 链表 | 3 | 反转、环形、合并 |
| 二叉树 | 3 | 最大深度、翻转、验证BST |
| 动态规划 | 3 | 爬楼梯、最大子数组、买卖股票 |
| 回溯 | 2 | 全排列、子集 |
| 其他 | 3 | 有效括号、合并区间、LRU缓存 |

**建议刷题顺序：**
1. 先刷 Easy 热身（两数之和、反转链表、有效括号）
2. 重点突破 Medium 高频（三数之和、无重复子串、LRU缓存）
3. 分类练习，掌握每类题的模板和套路
