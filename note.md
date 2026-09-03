## Page-1
## 3.无重复字符的最长子串【滑动窗口、哈希】
+ 类型：滑动窗口、哈希
+ 题目链接：[https://leetcode.cn/problems/longest-substring-without-repeating-characters/description/](https://leetcode.cn/problems/longest-substring-without-repeating-characters/description/)
+ 思路：左指针直接定义，右指针用循环向右滑动，如果有重复，从左边去掉重复的元素，直到没有
+ 时间复杂度：O(n) 
+ 空间复杂度： O(min(n, k))  

```javascript
var lengthOfLongestSubstring = function (s) {
  let left=0;
  let max = 0;
  let set = new Set();
  for (let right = 0; right < s.length; right++) {
    while (set.has(s[right])) {
      set.delete(s[left]);
      left++;
    }
    set.add(s[right]);
    max = Math.max(right - left + 1, max);
  }
  return max;
};
```

## 165.比较版本号【双指针】
+ 类型：双指针
+ 题目链接：[https://leetcode.cn/problems/compare-version-numbers/](https://leetcode.cn/problems/compare-version-numbers/)
+ 思路记忆：把version1和version2的每个修订号切割出来比较，为什么是i < len1 || j< len2，因为版本号可能有不同数量的修订号
+ 时间复杂度：O(m+n）
+ 空间复杂度： O(1)  

```javascript
var compareVersion = function (version1, version2) {
    let len1 = version1.length;
    let len2 = version2.length;
    let i = 0; // 指针1，指向version1下一个要处理的元素
    let j = 0; // 指针2，指向version2下一个要处理的元素
    while (i < len1 || j < len2) {
        let x = 0; // version1中一个完整的修订号
        let y = 0; // version2中一个完整的修订号
        for (; i < len1 && version1[i] !== '.'; i++) {
            x = x * 10 + Number(version1[i]); // 字符累加，前导0自动忽略
        }
        i++; // 跳过"."
        for (; j < len2 && version2[j] !== '.'; j++) {
            y = y * 10 + Number(version2[j]);
        }
        j++; // 跳过"."
        if (x < y) return -1;
        if (x > y) return 1;
    }
    return 0;
};
```

## 88.合并两个有序数组【双指针】
+ 类型：双指针
+ 题目链接：https://leetcode.cn/problems/merge-sorted-array/description/
+ 思路：谁小谁上去，看最后还有谁还有，记得要拷贝回nums1
+ 时间复杂度：O(m+n)
+ 空间复杂度： O(m+n)  

```javascript
var merge = function (nums1, m, nums2, n) {
    let res = [];
    let i = 0, j = 0;
    while (i < m || j < n) { // 谁还没结束就继续
        if (i < m && j < n) {
            if (nums1[i] <= nums2[j]) {
                res.push(nums1[i]);
                i++;
            } else {
                res.push(nums2[j]);
                j++;
            }
        } else if (i < m) {
            res.push(nums1[i]);
            i++;
        } else if (j < n) {
            res.push(nums2[j]);
            j++;
        }
    }
    for (let k = 0; k < m + n; k++) {
        nums1[k] = res[k];
    }
};
```

## 20.有效的括号【栈】
+ 类型：栈
+ 题目链接：https://leetcode.cn/problems/valid-parentheses/description/
+ 思路：如果是左括号，就入栈push，如果是右括号，就出栈pop，看是否与它对应的右边匹配，如果不匹配return false，最后如果栈里还有元素也可以return false。记api：判断一个对象自身是否包含某个属性，Object.hasOwn（obj，prop）
+ 时间复杂度：O(n)
+ 空间复杂度： O(n)  

```javascript
var isValid = function (s) {
    let stack = [];
    let map = {
        "(": ")",
        "{": "}",
        "[": "]"
    }

    // 遍历字符串的每个位置
    for (let x of s) {
        // 如果是左括号（入栈）
        if (Object.hasOwn(map, x)) {
            stack.push(x);
        } else {
        // 如果是右括号（出栈一个左括号）
            if (map[stack.pop()] != x) {
                return false;
            }
        }
    }

    if (stack.length) return false; // 如果还有左括号没有被匹配（这个容易漏）
    return true;
};
```

## 415.字符串相加【双指针】
+ 类型：双指针
+ 题目链接：https://leetcode.cn/problems/add-strings/description/
+ 思路：从最右边开始相加，如果没有，补为0。最后还有进位不要漏加上去。每次循环i--，j--，进位需要Math.floor转换，最后reverse().join("")
+ 时间复杂度：O(max(m,n))
+ 空间复杂度： O(max(m,n))  

```javascript
var addStrings = function (num1, num2) {
    let i = num1.length - 1;
    let j = num2.length - 1;
    let res = [];
    let add = 0;
    while (i >= 0 || j >= 0 || add != 0) {
        let n1 = i >= 0 ? Number(num1[i]) : 0;
        let n2 = j >= 0 ? Number(num2[j]) : 0;
        let sum = n1 + n2 + add;
        res.push(sum % 10);
        add = Math.floor(sum / 10);
        i--;
        j--;
    }
    return res.reverse().join("");
};
```

## 1.两数之和【哈希】
+ 类型：哈希map
+ 题目链接：https://leetcode.cn/problems/two-sum/description/
+ 思路：存 let n = target - nums[i]和下标
为什么不能像三数之和用sort？因为这个要返回下标，sort之后会乱
+ 时间复杂度：O(n)
+ 空间复杂度： O(n)  

```javascript
var twoSum = function (nums, target) {
    let map = new Map();
    for (let i = 0; i < nums.length; i++) {
        let a = nums[i];
        let b = target - a;
        if (map.has(b)) {
            return [i, map.get(b)]
        }
        map.set(a, i);
    }
};
```

## 46.全排列【回溯】
+ 类型：回溯算法
+ 题目链接：https://leetcode.cn/problems/permutations/
+ 思路：回溯算法：使用递归来实现，思想是尝试--回退--再尝试，该题回溯使用dfs的思想，到最后一层，再回头

> 🟡 **回溯模板（直接背）** 回溯是带撤回的递归！
>
> **① 写 dfs 函数：**
>
> ```javascript
> function dfs(...) {
>     if (终止条件) return;          // 1.终止条件
>     for (选择 of 可选列表) {        // 枚举每一种选择
>         做选择;                     // 2.此次处理操作
>         dfs(...);                  // 3.继续调用函数
>         撤销选择;                   // 4.回退操作
>     }
> }
> ```
>
> **② 第一次调用：** `dfs(初始路径)`

+ 时间复杂度：O(n*n!)
+ 空间复杂度： O(n)  

```javascript
var permute = function (nums) {
    let res = [];
    // used数组记录某个数是否被使用，pre数组是正在构造的路径
    let used = new Array(nums.length).fill(false);
    function dfs(pre, used) {
        // 终止条件
        if (pre.length == nums.length) {
            res.push([...pre]);
            return;
        }
        // 此次处理
        for (let i = 0; i < nums.length; i++) {
            if (!used[i]) {
                pre.push(nums[i]);
                used[i] = true;
                // 回溯
                dfs(pre, used);
                // 回退
                pre.pop();
                used[i] = false;
            }
        }
    }

    dfs([], used); // 第一次调用
    return res;
};
```

## 206.反转链表【链表】
+ 类型：链表
+ 题目链接：https://leetcode.cn/problems/reverse-linked-list/
+ 思路：每次只改一个箭头，两个节点（pre、cur）参与，但依然要记录cur.next，如果不记录的话它会丢失
+ 时间复杂度：O(n)
+ 空间复杂度： O(1)  

```javascript
var reverseList = function (head) {
    let pre = null;
    let cur = head;
    // 将cur的next，改成pre
    while (cur) {
        let next = cur.next; // 记录next，因为接下来要移动
        cur.next = pre; // 修改指向
        // 移动
        pre = cur;
        cur = next;
    }
    return pre; // 因为最后cur为null的时候，pre就是链表的最后一个节点
};
```

## 102.二叉树的层序遍历【二叉树层序】
+ 类型：二叉树层序
+ 题目链接：https://leetcode.cn/problems/binary-tree-level-order-traversal/description/
+ 思路：用队列存，循环队列，记录每一层的size，然后shift出来；记得一开始要判断空值，不如不判断，list.push(node.val)会报错
+ 时间复杂度：O(n)
+ 空间复杂度： O(n)  

```javascript
var levelOrder = function (root) {
    let res = []
    if (!root) return res; // 一定要进行空值处理
    let queue = [root];
    while (queue.length) {
        let size = queue.length; // 该层的数量大小
        let list = [];
        while (size) {
            let node = queue.shift();
            list.push(node.val);
            if (node.left) queue.push(node.left);
            if (node.right) queue.push(node.right);
            size--;
        }
        res.push(list);
    }
    return res;
};
```

## 53.最大子数组和【一维dp】
+ 类型：一维dp
+ 题目链接：https://leetcode.cn/problems/maximum-subarray/description/
+ 思路：dp[i]代表以第 i 个数结尾的「连续子数组的最大和」，如何求 dp[i] 呢？我们可以考虑 nums[i] 单独成为一段还是加入 dp[i−1] 对应的那一段，这取决于 nums[i] 和 dp[i−1]+nums[i] 的大小。

因为状态转移方程只用到dp[i-1]，所以可以进行空间压缩，可以用常量代替数组，该题解没有进行空间压缩。
+ 时间复杂度：O(n)
+ 空间复杂度： O(n)  

```javascript
var maxSubArray = function (nums) {
    let dp = new Array(nums.length);
    dp[0] = nums[0];
    let max = nums[0];
    for (let i = 1; i < nums.length; i++) {
        dp[i] = Math.max(dp[i - 1] + nums[i], nums[i]);
        max = Math.max(dp[i], max);
    }
    return max;
};
```

## 146.LRU缓存机制
+ 类型：纯背
+ 题目链接：https://leetcode.cn/problems/lru-cache/description/
+ 思路：构造函数的写法，想清楚为什么要用哈希表+双向链表（看笨猪爆破组的题解 https://leetcode.cn/problems/lru-cache/solutions/260362/bu-yong-yu-yan-nei-jian-de-map-gua-dang-feng-zhuan/）
哈希表的key是key，值是结点(数据结构是ListNode)
+ 时间复杂度：O(1)
+ 空间复杂度： O(capacity)  

```javascript
function ListNode(key, value) {
    this.key = key;
    this.value = value;
    this.prev = null;
    this.next = null;
}
/**
 * @param {number} capacity
 */
var LRUCache = function (capacity) {
    this.capacity = capacity;
    this.hash = {};
    this.count = 0;
    this.dummyHead = new ListNode();
    this.dummyTail = new ListNode();
    this.dummyHead.next = this.dummyTail;
    this.dummyTail.prev = this.dummyHead;

};

/** 
 * @param {number} key
 * @return {number}
 */
LRUCache.prototype.get = function (key) {
    let node = this.hash[key];
    if (node) {
        this.moveToHead(node);
        return node.value;
    }
    return -1;
};

/** 
 * @param {number} key 
 * @param {number} value
 * @return {void}
 */
LRUCache.prototype.put = function (key, value) {
    let node = this.hash[key];
    // 原本没有这个node
    if (node == null) {
        // 如果容量满了，要清除
        if (this.count == this.capacity) {
            this.removeLRUItem();
        }
        let newNode = new ListNode(key, value);
        this.addToHead(newNode);
        this.hash[key] = newNode;
        this.count++;
    } else {
        // 原本有这个node，修改值
        node.value = value;
        this.moveToHead(node);
    }

};

LRUCache.prototype.moveToHead = function (node) {
    this.removeFromList(node);
    this.addToHead(node);
};

LRUCache.prototype.removeFromList = function (node) {
    let temp1 = node.prev;
    let temp2 = node.next;
    temp1.next = temp2;
    temp2.prev = temp1;
};

LRUCache.prototype.addToHead = function (node) {
    let head = this.dummyHead.next;
    node.prev = this.dummyHead;
    node.next = head;
    head.prev = node;
    this.dummyHead.next = node;
};

LRUCache.prototype.removeLRUItem = function () {
    let node = this.dummyTail.prev;
    let prevNode = node.prev;
    prevNode.next = this.dummyTail;
    this.dummyTail.prev = prevNode;
    delete this.hash[node.key];
    this.count--;
};
/** 
 * Your LRUCache object will be instantiated and called as such:
 * var obj = new LRUCache(capacity)
 * var param_1 = obj.get(key)
 * obj.put(key,value)
 */
```

## 121.买卖股票的最佳时机【贪心】
+ 类型：贪心
+ 题目链接：https://leetcode.cn/problems/best-time-to-buy-and-sell-stock
+ 思路：记录一个历史最低价，假设就在这一天卖出，买入的价格是历史最低价
这个做法也可以理解为一维的dp（已空间压缩）
+ 时间复杂度：O(n)
+ 空间复杂度： O(1)  

```javascript
var maxProfit = function(prices) {
    let minPrice=prices[0]; // 记录历史最低点
    let maxProfit=0;
    for(let i=1;i<prices.length;i++){  
        maxProfit=Math.max(maxProfit,prices[i]-minPrice);// 第i天就卖出，看最多能赚多少钱
        minPrice=Math.min(minPrice,prices[i]); // 更新历史最低点
    }
    return maxProfit;
};
```

## 15.三数之和【双指针】
+ 类型：双指针
+ 题目链接：https://leetcode.cn/problems/3sum
+ 思路：先sort，一个for循环，三去重；先sort是为了更好地比较大小，而且这题返回的不是下标，所以可以大胆sort

for循环遍历第一个元素，左右指针遍历第二个和第三个元素

注意要去重：
为什么要对i去重，避免[-2,-2,0,2]这个情况下会重复
为什么要对j、k去重，避免[-3,1,1,2,2]这个情况下会重复
+ 时间复杂度：O(n²)
+ 空间复杂度： O(log n)  

```javascript
/**
 * @param {number[]} nums
 * @return {number[][]}
 */
var threeSum = function (nums) {
    let res = [];
    nums.sort((a, b) => a - b); // 升序排序
    for (let i = 0; i < nums.length - 2; i++) {
        if (i > 0 && nums[i] == nums[i - 1]) continue; // i去重
        let j = i + 1;
        let k = nums.length - 1;
        while (j < k) {
            if (nums[i] + nums[j] + nums[k] == 0) {
                res.push([nums[i], nums[j], nums[k]]);
                while (j < k && nums[j] == nums[j + 1]) j++; // j去重
                while (j < k && nums[k] == nums[k - 1]) k--; // k去重
                j++;
                k--;
            } else if (nums[i] + nums[j] + nums[k] > 0) {
                k--;
            } else {
                j++;
            }
        }
    }
    return res;
};
```

## 141.环形链表【哈希】
+ 类型：哈希
+ 题目链接：https://leetcode.cn/problems/linked-list-cycle/
+ 思路：用哈希set来存，不是存cur.val，而是存cur！！！
+ 时间复杂度：O(n)
+ 空间复杂度： O(n)  

```javascript
/**
 * Definition for singly-linked list.
 * function ListNode(val) {
 *     this.val = val;
 *     this.next = null;
 * }
 */

/**
 * @param {ListNode} head
 * @return {boolean}
 */
var hasCycle = function (head) {
    let set = new Set();
    let cur = head;
    while (cur) {
        if (set.has(cur)) return true;
        set.add(cur);
        cur = cur.next;
    }
    return false;
};
```

## 112.路径总和【二叉树递归】
+ 类型：二叉树递归
+ 题目链接：https://leetcode.cn/problems/path-sum/
+ 思路：把路径上的node的值一一加入currentSum，如果已经到达了叶子节点，就直接进行判断
拓展题：路径总和III是hot100里的（https://leetcode.cn/problems/6eUYwP/），是任意节点到任意节点的路径满足targetSum
+ 时间复杂度：O(n)
+ 空间复杂度： O(h)  

```javascript
/**
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/**
 * @param {TreeNode} root
 * @param {number} targetSum
 * @return {boolean}
 */
var hasPathSum = function (root, targetSum) {
    // node是当前遍历的节点，currentSum是当前和
    function dfs(node, currentSum) {
        if (!node) return false;
        currentSum += node.val;
        // 如果已经到达了根节点，就直接返回
        if (node.left == null && node.right == null) {
            return currentSum == targetSum;
        }
        // 查左右子树有没有符合条件的
        return dfs(node.left, currentSum) || dfs(node.right, currentSum);
    }
    return dfs(root, 0);
};
```

## 21.合并两个有序链表【链表】
+ 类型：链表
+ 题目链接：https://leetcode.cn/problems/merge-two-sorted-lists/description/
+ 思路：创建一个结点 --> new ListNode(0)
看哪个小，拼哪个上去，最后看看两个链表哪个还有元素
+ 时间复杂度：O(m+n)
+ 空间复杂度： O(1)  

```javascript
/**
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */
/**
 * @param {ListNode} list1
 * @param {ListNode} list2
 * @return {ListNode}
 */
var mergeTwoLists = function (list1, list2) {
    let p1 = list1;
    let p2 = list2;
    let dummy = new ListNode(0);
    let cur = dummy;
    // 谁小谁拼上去
    while (p1 && p2) {
        if (p1.val < p2.val) {
            cur.next = p1;
            p1 = p1.next;
        } else {
            cur.next = p2;
            p2 = p2.next;
        }
        cur = cur.next;
    }
    if (p1) {
        cur.next = p1; // 直接把剩下的拼上去，而不用再p1=p1.next了
    }
    if (p2) {
        cur.next = p2;
    }

    return dummy.next;
}
```

## 215.数组中的第K个最大元素【快速排序】
+ 类型：快速排序
+ 题目链接：https://leetcode.cn/problems/kth-largest-element-in-an-array/
+ 思路：随机选择pivot，每次可以确定pivot的位置，再选择在pivot的左边继续还是右边继续，注意：
1.为什么要随机选一个数?如果数组本来就是升序的，而每次选第一个数，那就没办法分成两个子数组，时间复杂度会退化
2.为什么最后是j与pivot交换，而不是i?因为nums[j]<=pivot，nums[i]>=pivot
+ 时间复杂度：O(n)
+ 空间复杂度： O(log n)  

```javascript
/**
 * @param {number[]} nums
 * @param {number} k
 * @return {number}
 */
var findKthLargest = function(nums, k) {
    let target = nums.length - k; // 第k个最大元素在升序数组中的下标
    return quickSelect(nums, 0, nums.length - 1, target);
};

function quickSelect(nums, left, right, target) {
    // 终止条件A:当区间只有一个元素，那这个元素就是答案
    if (left === right) return nums[left];

    const pivotIndex = partition(nums, left, right);

    if (pivotIndex === target) {
        return nums[pivotIndex]; // 终止条件B:下标相等，那这个元素就是答案
    } else if (pivotIndex < target) { // 只递归一边！跟快排不一样，所以是O(n)
        return quickSelect(nums, pivotIndex + 1, right, target); 
    } else {
        return quickSelect(nums, left, pivotIndex - 1, target);
    }
}

function partition(nums, left, right) {
    let idx = left + Math.floor(Math.random() * (right - left + 1));
    let pivot = nums[idx];

    // 换到最左边
    [nums[left], nums[idx]] = [nums[idx], nums[left]];

    let i = left + 1;
    let j = right;

    while (true) {
        while (i <= j && nums[i] < pivot) i++;
        while (i <= j && nums[j] > pivot) j--;
        if (i >= j) break;

        [nums[i], nums[j]] = [nums[j], nums[i]];
        i++;
        j--;
    }

    [nums[left], nums[j]] = [nums[j], nums[left]];
    return j;
}
```

## 912. 排序数组【堆排/快排】
+ 类型：堆排/快排
+ 题目链接：
+ 时间复杂度：O(n log n)
+ 空间复杂度： O(log n)  

### 方法一：快排
思路：每次选一个基准元素pivot，令左边小于等于pivot，右边大于等于pivot
```javascript
/**
 * @param {number[]} nums
 * @return {number[]}
 */
var sortArray = function (nums) {
    quickSort(nums, 0, nums.length - 1);
    return nums;
};

function quickSort(nums, left, right) {
    if (left >= right) return; // 终止

    // 优化：如果子数组已是升序，直接返回(可不写的)
    let ordered = true;
    for (let i = left; i < right; i++) {
        if (nums[i + 1] < nums[i]) {
            ordered = false;
            break;
        }
    }
    if (ordered) return;

    const i = partition(nums, left, right);
    quickSort(nums, left, i - 1);
    quickSort(nums, i + 1, right);
}

function partition(nums, left, right) {
    let idx = left + Math.floor(Math.random() * (right - left + 1));
    let pivot = nums[idx];
    [nums[left], nums[idx]] = [nums[idx], nums[left]];
    let i = left + 1;
    let j = right;
    while (true) {
        while (i <= j && nums[i] < pivot) {
            i++;
        }
        while (i <= j && nums[j] > pivot) {
            j--;
        }
        if (i >= j) break;
        [nums[i], nums[j]] = [nums[j], nums[i]];
        i++;
        j--;
    }
    [nums[left], nums[j]] = [nums[j], nums[left]];
    return j;
}
```

### 方法二：堆排
思路：先建大根堆，然后将根节点交换到最后，过程中一直要堆化根节点
```javascript
/**
 * @param {number[]} nums
 * @return {number[]}
 */
var sortArray = function (nums) {
    buildMaxHeap(nums); // 1.建大根堆
    for (let i = nums.length - 1; i > 0; i--) {
        // 2.把堆顶（最大值）交换到最后
        [nums[i], nums[0]] = [nums[0], nums[i]];
        // 3.对新的堆进行堆化（从根节点开始）
        maxHeapify(nums, 0, i);
    }
    return nums;
};

// 建堆函数
function buildMaxHeap(nums) {
    const n = nums.length;
    for (let i = Math.floor(n / 2) - 1; i >= 0; i--) { // 从最后一个非叶子节点开始向前，每一个都要堆化
        maxHeapify(nums, i, n);
    }
}

// 堆化函数
function maxHeapify(nums, index, heapSize) {
    let largest = index; // 假设当前节点是最大的
    let l = index * 2 + 1; // 左节点
    let r = l + 1; // 右节点
    if (l < heapSize && nums[l] > nums[largest]) {
        largest = l;
    }
    if (r < heapSize && nums[r] > nums[largest]) {
        largest = r;
    }
    // 如果最大值不是当前的节点，需要交换并继续向下堆化
    if (largest !== index) {
        [nums[largest], nums[index]] = [nums[index], nums[largest]];
        maxHeapify(nums, largest, heapSize); // 递归堆化受影响的子树（往下面继续调整回来）
    }
}
```

## 5.最长回文子串【双指针/二维dp】
+ 类型：双指针/二维dp
+ 题目链接：https://leetcode.cn/problems/longest-palindromic-substring/description/

### 方法一：双指针
思路：该方法时间复杂度较高，因为使用双重for循环，就已经O(n²)了，因为检查是否为回文最坏的时间复杂度也是O(n)，所以时间复杂度是O(n³)。 每一个子串都要检查，因此可以考虑动态规划，用之前结果递推是否是回文。
+ 时间复杂度：O(n³) 
+ 空间复杂度： O(1)  
```javascript
/**
 * @param {string} s
 * @return {string}
 */
var longestPalindrome = function (s) {
    if (s.length <= 1) return s;

    let maxLen = 1;
    let start = 0; // 记录最长回文子串的起始位置

    for (let left = 0; left < s.length - 1; left++) {
        for (let right = left + 1; right < s.length; right++) {
            if (isHuiwen(s, left, right)) {
                let currentLen = right - left + 1;
                if (currentLen > maxLen) {
                    maxLen = currentLen;
                    start = left;
                }
            }
        }
    }

    return s.substring(start, start + maxLen);
};

function isHuiwen(s, left, right) {
    while (left < right) {
        if (s[left] !== s[right]) {
            return false;
        }
        left++;
        right--;
    }
    return true;
}
```

### 方法二：二维dp
思路：dp[i][j] 表示字符串 s 中从索引 i 到索引 j 的子串是否是回文串；状态转移方程：如果nums[i]==nums[j]，那么dp[i][j]=dp[i+1][j-1]
初始化dp[i][i]为1；该题要特别注意遍历的顺序，为什么先遍历结束的索引位置。
+ 时间复杂度：O(n²)
+ 空间复杂度： O(n²)  

```javascript
/**
 * @param {string} s
 * @return {string}
 */
var longestPalindrome = function (s) {
    let dp = Array.from({ length: s.length }, () => Array(s.length).fill(false));
    let begin = 0;
    let maxLen = 1;
    if (s.length <= 1) return s;

    // 初始化：所有长度为1的子串都是回文串
    for (let i = 0; i < s.length; i++) {
        dp[i][i] = true;
    }

    // 重点：为什么是这个顺序？
    // 因为：要用到dp[i+1][j-1],需要i+1要么i倒着遍历，要么先遍历j，那么dp[x][j-1]都已经处理过
    for (let j = 1; j < s.length; j++) { // 记录子串的结束位置（后一个指针）
        for (let i = 0; i < j; i++) { // 记录子串的开始位置（前一个指针）
            if (s.charAt(i) == s.charAt(j)) {
                if (j - i + 1 <= 3) { // 长度小于等于3，一定是回文数
                    dp[i][j] = true;
                } else {
                    dp[i][j] = dp[i + 1][j - 1];
                }
            } else {
                dp[i][j] = false;
            }

            // 更新 maxLen
            if (dp[i][j] && j - i + 1 > maxLen) {
                maxLen = j - i + 1;
                begin = i;
            }
        }
    }
    return s.substring(begin, begin + maxLen);
};
```

## 70.爬楼梯【一维dp】
+ 类型：一维dp
+ 题目链接：https://leetcode.cn/problems/climbing-stairs/description/
+ 思路：很简单的，一维dp
+ 时间复杂度：O(n)
+ 空间复杂度： O(n)  

```javascript
/**
 * @param {number} n
 * @return {number}
 */
var climbStairs = function (n) {
    // dp[i]表示走到i阶有多少种方法
    let dp = new Array(n + 1);
    dp[1] = 1;
    dp[2] = 2;
    for (let i = 3; i <= n; i++) {
        dp[i] = dp[i - 1] + dp[i - 2];
    }
    return dp[n]
};
```

## Page-2
### 54.螺旋矩阵【矩阵】
+ 类型：矩阵
+ 题目链接：[https://leetcode.cn/problems/spiral-matrix/description/](https://leetcode.cn/problems/spiral-matrix/description/)
+ 思路：这题纯记做法，四个变量，先走顺时针走一圈，然后四个边界同时缩
注意，每一次走的时候，最后一个元素不走
跳出循环后，如果还剩一行或者一列还有，要继续加入(记得要加else判断，不加else的话，只剩一个元素的时候，会重复加入res）
+ 时间复杂度：O(m*n)
+ 空间复杂度： O(1)

```javascript
/**
 * @param {number[][]} matrix
 * @return {number[]}
 */
var spiralOrder = function (matrix) {
    let res = [];
    let left = 0;
    let top = 0;
    let bottom = matrix.length - 1;
    let right = matrix[0].length - 1;

    while (left < right && top < bottom) {
        for (let i = left; i < right; i++) res.push(matrix[top][i]);
        for (let i = top; i < bottom; i++) res.push(matrix[i][right]);
        for (let i = right; i > left; i--) res.push(matrix[bottom][i]);
        for (let i = bottom; i > top; i--)res.push(matrix[i][left]);
        left++;
        right--;
        top++;
        bottom--;
    }

    if (left == right) {
        for (let i = top; i <= bottom; i++) res.push(matrix[i][left]);
    }
    else if (top == bottom) {
        for (let i = left; i <= right; i++) res.push(matrix[bottom][i]);
    }
    return res;
};
```

### 200.岛屿数量【图】
+ 类型：图
+ 题目链接：[https://leetcode.cn/problems/number-of-islands/](https://leetcode.cn/problems/number-of-islands/)
+ 思路：遇到陆地，count就+1，但是要沉没与它是同一块岛屿的陆地，避免重复计算
turnToZero是递归函数，终止条件：当i和j不符合标准时 和 grid[i][j]="0"
+ 时间复杂度：O(m*n)
+ 空间复杂度： O(m*n)

```javascript
/**
 * @param {character[][]} grid
 * @return {number}
 */
var numIslands = function (grid) {
    let row = grid.length;
    let col = grid[0].length;
    let res = 0;
    for (let i = 0; i < row; i++) {
        for (let j = 0; j < col; j++) {
            if (grid[i][j] == "1") {
                turnToZero(i, j, grid);
                res++;
            }
        }
    }
    return res;

};

function turnToZero(i, j, grid) {
    if (i < 0 || i >= grid.length || j < 0 || j >= grid[0].length) return;
    if (grid[i][j] == "0") return;
    grid[i][j] = "0";
    turnToZero(i, j + 1, grid);
    turnToZero(i, j - 1, grid);
    turnToZero(i + 1, j, grid);
    turnToZero(i - 1, j, grid);
}
```

### 300.最长上升子序列【一维dp】
+ 类型：一维dp
+ 题目链接：[https://leetcode.cn/problems/longest-increasing-subsequence/](https://leetcode.cn/problems/longest-increasing-subsequence/)
+ 思路：dp[i]是这个元素结尾的最长递增子序列
如果nums[j]<nums[i]，说明可以把nums[i]接在以nums[j]结尾的递增子序列后面
注意为什么还要dp[i]参与Math.max？因为在内层循环中，dp[i] 可能在之前的 j 中已经被更新过了，我们需要保留到目前为止的最大值。
+ 时间复杂度：O(n²)
+ 空间复杂度： O(n)

```javascript
/**
 * @param {number[]} nums
 * @return {number}
 */
var lengthOfLIS = function (nums) {
    // 以dp[i]这个元素结尾的最长递增子序列
    // 初始化为1，因为只有自己的时候，就是1
    let dp = new Array(nums.length).fill(1); 
    for (let i = 1; i < nums.length + 1; i++) {
        for (let j = 0; j < i; j++) {
            // 说明可以把nums[i]接在以nums[j]结尾的递增子序列后面
            if (nums[j] < nums[i]) { 
                dp[i] = Math.max(dp[i], dp[j] + 1);
            }
        }
    }
    return Math.max(...dp);
};
```

### 56.合并区间【数组】
+ 类型：数组
+ 题目链接：[https://leetcode.cn/problems/merge-intervals/description/](https://leetcode.cn/problems/merge-intervals/description/)
+ 思路：按照左端点排序，判断是否需要合并：
当前区间的左端点 <= 正在合并区间的右端点
如果有交集，要合并，修改正在合并区间的右端点
+ 时间复杂度：O(n log n)
+ 空间复杂度： O(n)

```javascript
/**
 * @param {number[][]} intervals
 * @return {number[][]}
 */
var merge = function (intervals) {
    intervals.sort((a, b) => a[0] - b[0]);
    const res = [];
    for (const i of intervals) {
        const len = res.length;
        // 当前区别的左端点 <= 正在合并区间的右端点（res里的最后一个空间）
        if (len && i[0] <= res[len - 1][1]) {
            // 更新正在合并区间的右端点
            res[len - 1][1] = Math.max(res[len - 1][1], i[1]);
        } else {
            res.push(i);
        }
    }
    return res;
};
```

### 704.二分查找【双指针】
+ 类型：双指针
+ 题目链接：[https://leetcode.cn/problems/binary-search/description/](https://leetcode.cn/problems/binary-search/description/)
+ 思路：left<=right（闭区间），mid=Math.floor((left+right)/2)
+ 时间复杂度：O(log n)
+ 空间复杂度： O(1)

```javascript
/**
 * @param {number[]} nums
 * @param {number} target
 * @return {number}
 */
var search = function (nums, target) {
    let left = 0;
    let right = nums.length - 1;
    while (left <= right) {
        let mid = left + Math.floor((right - left) / 2);
        if (nums[mid] == target) {
            return mid;
        } else if (nums[mid] > target) {
            right = mid - 1;
        } else {
            left = mid + 1;
        }
    }
    return -1;
};
```

### 129.求根到叶子节点数字之和【二叉树】
+ 类型：二叉树
+ 题目链接：[https://leetcode.cn/problems/sum-root-to-leaf-numbers/](https://leetcode.cn/problems/sum-root-to-leaf-numbers/)
+ 思路：二叉树递归
+ 时间复杂度：O(n)
+ 空间复杂度： O(h)

```javascript
/**
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/**
 * @param {TreeNode} root
 * @return {number}
 */
var sumNumbers = function (root) {
    let res = 0;
    function dfs(node, sum) {
        if (!node) {
            return;
        }
        sum = +sum * 10 + node.val;
        if (!node.left && !node.right) res += sum; //如果是叶子节点，可以加进res里
        if (node.left) dfs(node.left, sum);
        if (node.right) dfs(node.right, sum);
    }
    dfs(root, 0);
    return res;
};
```

### 22.括号生成【回溯算法】
+ 类型：回溯算法dfs
+ 题目链接：[https://leetcode.cn/problems/generate-parentheses/](https://leetcode.cn/problems/generate-parentheses/)
+ 思路：回溯算法 --> dfs
处理操作：每一次放的时候，可以放左括号、可以放右括号（右括号要比左括号多的时候才可以去）
+ 时间复杂度：O(4^n / √n)
+ 空间复杂度： O(n)

```javascript
/**
 * @param {number} n
 * @return {string[]}
 */
var generateParenthesis = function (n) {
    let res = [];
    function dfs(left, right, str) {
        // 终止条件
        if (str.length == n * 2) {
            res.push(str);
            return;
        }
        // 如果最括号有剩，可以选择左括号
        if (left > 0) {
            dfs(left - 1, right, str + "(");
        }
        // 如果右括号剩的比左括号多，才可以选择右括号，
        // 因为在构建过程中，任何时候：已用的右括号数量 ≤ 已用的左括号数量
        if (right > left) {
            dfs(left, right - 1, str + ")");
        }
        // 为什么不用回退？因为str没有改变
    }
    dfs(n, n, "");
    return res;
};
```

### 93.复原IP地址【回溯算法】
+ 类型：回溯算法dfs
+ 题目链接：[https://leetcode.cn/problems/restore-ip-addresses/](https://leetcode.cn/problems/restore-ip-addresses/)
+ 思路：每次可以选的长度为1、2、3，根据三个条件进行剪枝
+ 时间复杂度：O(3^n)
+ 空间复杂度： O(n)

```javascript
/**
 * @param {string} s
 * @return {string[]}
 */
var restoreIpAddresses = function (s) {
    let res = [];
    function dfs(subRes, startIdx) {
        // 终止1：片段满4段，且耗尽所有字符
        if (subRes.length == 4 && startIdx == s.length) {
            res.push(subRes.join("."));
            return;
        }
        // 终止2：片段满4段，字符未耗尽，这条路肯定不对，返回
        if (subRes.length == 4 && startIdx < s.length) {
            return;
        }

        // 循环：每一段可能是长度是1、2、3
        for (let len = 1; len <= 3; len++) {
            // 终止1：越界，不能切这个长度
            if (startIdx + len - 1 >= s.length) return;
            // 终止2：不能切出'0x'、'0xx'
            if (len != 1 && s[startIdx] == "0") return;
            let str = s.substring(startIdx, startIdx + len);
            // 终止3：大于255
            if (len == 3 && str > 255) return;
            subRes.push(str);
            // 回溯
            dfs(subRes, startIdx + len);
            // 回退
            subRes.pop();
        }
    }
    dfs([], 0);
    return res;
};
```

### 322.零钱兑换【动态规划】
+ 类型：动态规划
+ 题目链接：[https://leetcode.cn/problems/coin-change/description/](https://leetcode.cn/problems/coin-change/description/)
+ 思路：完全背包问题（每种物品可以无限次选取） --> 当前的硬币选还是不选？选几个？
dp[i][j]表示 --> 从前 i 种硬币，凑出金额j的最少硬币数
细节很多：
1.dp数组的行和列的长度（背包问题：物品和背包容量都需要从 0 开始）
2.遍历时i和j从什么开始，为什么i从1，j从0？
3.初始值 dp[0][0]=true，dp[0][j]=Infinity（新建数组的时候初始化的）
+ 时间复杂度：O(n*amount)
+ 空间复杂度： O(n*amount)

```javascript
/**
 * @param {number[]} coins
 * @param {number} amount
 * @return {number}
 */
var coinChange = function (coins, amount) {
    // dp[i][j]表示使用前i枚[0,...,i-1]硬币凑成j的最少硬币数
    let dp = Array.from({ length: coins.length + 1 }, () => Array(amount + 1).fill(Infinity));
    // 初始化
    dp[0][0] = 0; // 使用0枚硬币，凑出0元需要0个硬币
    for (let i = 1; i <= coins.length; i++) {
        let x = coins[i - 1];
        for (let j = 0; j <= amount; j++) {
            // 可以用第i枚硬币（但不是一定要用）
            if (j - x >= 0) {
                // dp[i][j]=min(不用，用) 用的话可能用1、2、3枚...
                dp[i][j] = Math.min(dp[i - 1][j], dp[i][j - x] + 1);
            } else {
                // 不可以用第i枚硬币
                dp[i][j] = dp[i - 1][j]
            }
        }
    }
    if (dp[coins.length][amount] == Infinity) return -1;
    return dp[coins.length][amount];
};
```

### 104.二叉树的最大深度【二叉树】
+ 类型：二叉树
+ 题目链接：[https://leetcode.cn/problems/maximum-depth-of-binary-tree/](https://leetcode.cn/problems/maximum-depth-of-binary-tree/)
+ 思路：dfs，计算左右子树的高度，再取Max加1
+ 时间复杂度：O(n)
+ 空间复杂度： O(h)

```javascript
/**
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/**
 * @param {TreeNode} root
 * @return {number}
 */
var maxDepth = function (root) {
    function dfs(node) {
        // 终止条件（记得是返回0，空节点的高度是0）
        if (!node) return 0;
        // 递归
        let leftDepth = dfs(node.left);
        let rightDepth = dfs(node.right);
        return Math.max(leftDepth, rightDepth) + 1;
    }
    return dfs(root);
};
```

### 126.斐波那契数【一维dp】
+ 类型：一维dp
+ 题目链接：[https://leetcode.cn/problems/fei-bo-na-qi-shu-lie-lcof/](https://leetcode.cn/problems/fei-bo-na-qi-shu-lie-lcof/)
+ 思路：一维dp：dp[n]=dp[n-1]+dp[n-2]，此方法可用于空间压缩
+ 时间复杂度：O(n)
+ 空间复杂度： O(1)

```javascript
/**
 * @param {number} n
 * @return {number}
 */
var fib = function (n) {
    if(n===0) return 0;
    if(n===1) return 1;
    
    let prev1 = 0;
    let prev2 = 1;
    for (let i = 2; i <= n; i++) {
        let sum = (prev1 + prev2) % 1000000007;
        prev1 = prev2;
        prev2 = sum;
    }
    return prev2;
};
```

### 695.岛屿的最大面积【图】
+ 类型：图
+ 题目链接：[https://leetcode.cn/problems/max-area-of-island/description/](https://leetcode.cn/problems/max-area-of-island/description/)
+ 思路：跟岛屿数量模板差不多，岛屿数量的dfs函数不需要return值
+ 时间复杂度：O(m*n)
+ 空间复杂度： O(m*n)

```javascript
/**
 * @param {number[][]} grid
 * @return {number}
 */
var maxAreaOfIsland = function (grid) {
    let maxArea = 0;
    let row = grid.length;
    let col = grid[0].length;
    for (let i = 0; i < row; i++) {
        for (let j = 0; j < col; j++) {
            if (grid[i][j] == 1) {
                let area = dfs(i, j, grid);
                maxArea = Math.max(area, maxArea);
            }
        }
    }
    return maxArea;
}

function dfs(i, j, grid){
    // 越界返回0
    if (i < 0 || i >= grid.length || j < 0 || j >= grid[0].length) return 0;
    // 如果是水或者已访问，返回0
    if (grid[i][j] == 0) return 0;
    // 将当前格子沉没
    grid[i][j] = 0;
    let area = 1;
    area += dfs(i + 1, j, grid);
    area += dfs(i - 1, j, grid);
    area += dfs(i, j + 1, grid);
    area += dfs(i, j - 1, grid);
    return area;
}
```

### 140.训练计划II【指针】
+ 类型：指针
+ 题目链接：[https://leetcode.cn/problems/lian-biao-zhong-dao-shu-di-kge-jie-dian-lcof/description/](https://leetcode.cn/problems/lian-biao-zhong-dao-shu-di-kge-jie-dian-lcof/description/)
+ 思路：指针，循环两次，一次算总长度，一次算目标的node是正数的第几个
方法二：快慢指针
+ 时间复杂度：O(n)
+ 空间复杂度： O(1)

```javascript
/**
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */
/**
 * @param {ListNode} head
 * @param {number} cnt
 * @return {ListNode}
 */
var trainingPlan = function (head, cnt) {  
    // 第一遍：求长度
    let len = 0;
    let cur = head;
    while (cur) {
        len++;
        cur = cur.next;
    }
    
    // 计算正数位置
    let target = len - cnt;
    
    // 第二遍：走到目标
    let node = head;
    for (let i = 0; i < target; i++) {
        node = node.next;
    }
    return node;
};
```

### 94.二叉树的中序遍历【二叉树】
+ 类型：二叉树
+ 题目链接：[https://leetcode.cn/problems/binary-tree-inorder-traversal/description/](https://leetcode.cn/problems/binary-tree-inorder-traversal/description/)
+ 思路：递归法dfs，注意中序遍历是左根右
+ 时间复杂度：O(n)
+ 空间复杂度： O(h)

```javascript
/**
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/**
 * @param {TreeNode} root
 * @return {number[]}
 */
var inorderTraversal = function (root) {
    let res = [];
    function dfs(node) {
        if (!node) return;
        dfs(node.left);
        res.push(node.val);
        dfs(node.right);
    }
    dfs(root);
    return res;
};
```

### 42.接雨水【双指针】
+ 类型：双指针
+ 题目链接：[https://leetcode.cn/problems/trapping-rain-water/description/](https://leetcode.cn/problems/trapping-rain-water/description/)
+ 思路：leftMax 是 从最左侧到当前 left 位置 这个区间内的 最大值。
rightMax 是 从当前 right 位置到最右侧 这个区间内的 最大值。
当前位置的盛水量=min(leftMax,rightMax)-当前位置的高度（这个是思想，这个公式并没有体现在代码中）

重点理解为什么比较height[left]和height[right]：
当height[left] < height[right]（左边当前的墙比右边当前的墙矮）。
它的左边最高墙一定 ≤ leftMax。
它的右边最高墙一定 ≥ height[right]（虽然不知道 left 的右边具体有多高，但我们知道右边至少有一个 height[right]）。
+ 时间复杂度：O(n)
+ 空间复杂度： O(1)

```javascript
/**
 * @param {number[]} height
 * @return {number}
 */
var trap = function (height) {
    let left = 0;
    let right = height.length - 1;
    let leftMax = 0;
    let rightMax = 0;
    let ans = 0;
    while (left < right) {
        // 更新左边最大高度和右边最大高度
        leftMax = Math.max(leftMax, height[left]); // [0...left] 范围内的最高墙
        rightMax = Math.max(rightMax, height[right]);   // [right...n-1] 范围内的最高墙
        // 看看left可以算还是right可以算
        // 哪边当前的墙更矮，哪些就能算
        if (height[left] < height[right]) {
            ans += leftMax - height[left];
            left++;
        } else {
            ans += rightMax - height[right];
            right--;
        }
    }
    return ans;
};
```

### 1143.最长公共子序列【二维dp】
+ 类型：二维dp
+ 题目链接：[https://leetcode.cn/problems/longest-common-subsequence/](https://leetcode.cn/problems/longest-common-subsequence/)
+ 思路：dp[i][j] 表示：text1 的前 i 个字符 和 text2 的前 j 个字符 的最长公共子序列的长度。
如果c1字符与c2字符相同时 --> 最长公共子序列长度+1
如果c1与c2字符不同时 --> 返回c1或c2向前减少一位之后的最长公共子序列中的较大者
+ 时间复杂度：O(m*n)
+ 空间复杂度： O(m*n)

```javascript
/**
 * @param {string} text1
 * @param {string} text2
 * @return {number}
 */
var longestCommonSubsequence = function (text1, text2) {
    let m = text1.length;
    let n = text2.length;
    // dp[i][j] 表示：text1 的前 i 个字符 和 text2 的前 j 个字符 的最长公共子序列的长度。
    let dp = Array.from({ length: m + 1 }, () => Array(n + 1).fill(0));
    for (let i = 1; i <= m; i++) {
        for (let j = 1; j <= n; j++) { 
            // 因为text1和text2是0-based
            const c1 = text1[i - 1];
            const c2 = text2[j - 1];
            if (c1 == c2) { 
                dp[i][j] = dp[i - 1][j - 1] + 1; //c1字符与c2字符相同时 最长公共子序列长度+1
            } else 
            //c1与c2字符不同时，返回c1或c2向前减少一位之后的最长公共子序列中的较大者
                dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    return dp[m][n];
};
```

### 14.最长公共前缀【字符串】
+ 类型：字符串
+ 题目链接：[https://leetcode.cn/problems/longest-common-prefix/](https://leetcode.cn/problems/longest-common-prefix/)
+ 思路：以第1个字符串的第i位置，跟每一个字符串的第i个位置比
+ 时间复杂度：O(n*m)
+ 空间复杂度： O(1)

```javascript
/**
 * @param {string[]} strs
 * @return {string}
 */
var longestCommonPrefix = function (strs) {
    if (strs.length === 0) return "";
    let res = "";
    let len = strs[0].length;
    for (let i = 0; i < len; i++) { // 第i位
        for (let j = 1; j < strs.length; j++) { // 第j个字符串
            // 如果第j个字符串的第i位 ！== 第0个的字符串的第i位
            if (strs[j][i] != strs[0][i]) return res; 
        }
        res += strs[0][i];
    }
    return res;
};
```

### 226.翻转二叉树【二叉树】
+ 类型：二叉树
+ 题目链接：[https://leetcode.cn/problems/invert-binary-tree/description/](https://leetcode.cn/problems/invert-binary-tree/description/)
+ 思路：递归法 --> 交换左右子树
+ 时间复杂度：O(n)
+ 空间复杂度： O(h)

```javascript
/**
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/**
 * @param {TreeNode} root
 * @return {TreeNode}
 */
var invertTree = function (root) {
    function dfs(node) {
        // 终止条件
        if (!node) return;
        // 此次处理
        let temp = node.left;
        node.left = node.right;
        node.right = temp;
        // 递归
        dfs(node.left);
        dfs(node.right);
    }
    dfs(root);
    return root;
};
```

### 1556.千位分隔数【数组】
+ 类型：数组
+ 题目链接：[https://leetcode.cn/problems/thousand-separator/description/](https://leetcode.cn/problems/thousand-separator/description/)
+ 思路：倒叙循环，遇到3的倍数，push一个点进数组
+ 时间复杂度：O(n)
+ 空间复杂度： O(n)

```javascript
/**
 * @param {number} n
 * @return {string}
 */
var thousandSeparator = function (n) {
    let str = new String(n);
    let len = str.length;
    let res = [];
    // 倒叙循环，遇到3的倍数，push一个点进数组
    for (let i = len - 1; i >= 0; i--) {
        res.push(str[i]);
        if ((len - i) % 3 === 0) {
            res.push(".");
        }
    }
    if (res[res.length - 1] == ".") res.pop();
    return res.reverse().join("");
};
```

### 62.不同路径【多维dp】
+ 类型：多维dp
+ 题目链接：[https://leetcode.cn/problems/unique-paths/description/](https://leetcode.cn/problems/unique-paths/description/)
+ 思路：第一行第一列初始化为1
+ 时间复杂度：O(m*n)
+ 空间复杂度： O(m*n)

```javascript
/**
 * @param {number} m
 * @param {number} n
 * @return {number}
 */
var uniquePaths = function (m, n) {
    let dp = Array.from({ length: m }, () => Array(n));
    dp[0][0] = 1; // 起点到起点有一条路径
    for (let i = 1; i < m; i++) { // 第一列所有格子都只有一条路径
        dp[i][0] = 1;
    }
    for (let j = 1; j < n; j++) { // 第一行所有格子都只有一条路径
        dp[0][j] = 1;
    }
    for (let i = 1; i < m; i++) {
        for (let j = 1; j < n; j++) {
            dp[i][j] = dp[i - 1][j] + dp[i][j - 1];
        }
    }
    return dp[m - 1][n - 1];
};
```

## Page-3
### 25.K个一组翻转链表【链表】
+ 类型：链表
+ 题目链接：[https://leetcode.cn/problems/reverse-nodes-in-k-group/description/](https://leetcode.cn/problems/reverse-nodes-in-k-group/description/)
+ 思路：思路：分组 + 翻转 + 拼接
想清楚变量都需要哪些，具体怎么指
lastTail：上一组的尾节点
+ 时间复杂度：O(n)
+ 空间复杂度： O(1)

```javascript
/**
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */
/**
 * @param {ListNode} head
 * @param {number} k
 * @return {ListNode}
 */
var reverseKGroup = function (head, k) {
    // 统计链表长度
    let n = 0;
    for (let cur = head; cur; cur = cur.next) {
        n++;
    }
    const dummy = new ListNode(0, head);
    let lastTail = dummy; // 上一组的尾节点

    for (; n >= k; n -= k) { // 剩余节点数量 n 还够 K 个，就继续处理
        let pre = null;
        let cur = lastTail.next;
        // k个一组翻转
        for (let i = 0; i < k; i++) {
            const nxt = cur.next;
            cur.next = pre;
            pre = cur;
            cur = nxt;
        }
        // 翻转好一组，准备开始下一组
        const tail = lastTail.next; // tail是翻转后的尾结点（why：原本顺序是dummy(lastTail)->1->2->3，lastTail.next指向1，翻转后1就是尾结点）
        tail.next = cur; // 当前组的尾节点指向下一组的起始节点
        lastTail.next = pre;
        lastTail = tail;
    }
    return dummy.next;
};
```

### 283.移动零【双指针】
+ 类型：双指针
+ 题目链接：[https://leetcode.cn/problems/move-zeroes/description/](https://leetcode.cn/problems/move-zeroes/description/)
+ 思路：一个指针记录下一个非0的数存储的位置，一个指针遍历整个数组
+ 时间复杂度：O(n)
+ 空间复杂度： O(1)

```javascript
/**
 * @param {number[]} nums
 * @return {void} Do not return anything, modify nums in-place instead.
 */
var moveZeroes = function (nums) {
    let p = 0; // 记录下一个非0的数存储的位置
    for (let i = 0; i < nums.length; i++) {
        if (nums[i] !== 0) {
            nums[p] = nums[i];
            p++;
        }
    }
    while (p < nums.length) { // 后面的数，填充为0
        nums[p] = 0;
        p++;
    }
    return nums;
};
```

### 236.二叉树的最近公共祖先【二叉树】
+ 类型：二叉树
+ 题目链接：[https://leetcode.cn/problems/lowest-common-ancestor-of-a-binary-tree/](https://leetcode.cn/problems/lowest-common-ancestor-of-a-binary-tree/)
+ 思路：当node=p或者node=q，node就是LCA
如果node.left和node.right都找到，则node就是LCA
+ 时间复杂度：O(n)
+ 空间复杂度： O(h)

```javascript
/**
 * Definition for a binary tree node.
 * function TreeNode(val) {
 *     this.val = val;
 *     this.left = this.right = null;
 * }
 */
/**
 * @param {TreeNode} root
 * @param {TreeNode} p
 * @param {TreeNode} q
 * @return {TreeNode}
 */
var lowestCommonAncestor = function (root, p, q) {
    console.log(p)
    function dfs(node) {
        // 终止条件：如果是空节点/目标节点，就返回
        if (!node || node == q || node == p) {
            return node;
        }
        // 此处处理
        // 递归在左右子树中查找
        let left = dfs(node.left);
        let right = dfs(node.right);
        // 如果在左右节点都能找到，当前的节点就是LCA
        if (left && right) return node;
        // 否则就返回找到的那边（都找不到就返回null）
        return left||right;
    }
    return dfs(root);
};
```

### 103.二叉树的锯齿形层序遍历【二叉树】
+ 类型：二叉树
+ 题目链接：[https://leetcode.cn/problems/binary-tree-zigzag-level-order-traversal/](https://leetcode.cn/problems/binary-tree-zigzag-level-order-traversal/)
+ 思路：层次遍历的变形题
+ 时间复杂度：O(n)
+ 空间复杂度： O(n)

```javascript
/**
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/**
 * @param {TreeNode} root
 * @return {number[][]}
 */
var zigzagLevelOrder = function (root) {
    let res = [];
    if (!root) return res;
    let queue = [root];
    let flag = true;
    while (queue.length) {
        let size = queue.length;
        let list = [];
        while (size) {
            let node = queue.shift();
            list.push(node.val);
            if (node.left) queue.push(node.left);
            if (node.right) queue.push(node.right);
            size--;
        }
        if (!flag) list.reverse();
        res.push(list);
        flag = !flag;
    }
    return res;
};
```

### 199.二叉树的右视图【二叉树】
+ 类型：二叉树
+ 题目链接：[https://leetcode.cn/problems/binary-tree-right-side-view/description/](https://leetcode.cn/problems/binary-tree-right-side-view/description/)
+ 思路：层序遍历 --> 每一层push最后一个
+ 时间复杂度：O(n)
+ 空间复杂度： O(n)

```javascript
/**
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/**
 * @param {TreeNode} root
 * @return {number[]}
 */
var rightSideView = function (root) {
    let res = [];
    if (!root) return res;
    let queue = [root];
    while (queue.length) {
        let size = queue.length;
        while (size) {
            let node = queue.shift(); // 记得是shift！不是pop，pop是尾出
            if (node.left) queue.push(node.left);
            if (node.right) queue.push(node.right);
            if (size == 1) res.push(node.val); // 本层的最后一个节点
            size--;
        }
    }
    return res;
};
```

### 2.两数相加【链表】
+ 类型：链表
+ 题目链接：[https://leetcode.cn/problems/add-two-numbers/](https://leetcode.cn/problems/add-two-numbers/)
+ 思路：定义一个dummy头结点，一个cur，用于遍历新链表的当前位置
只要p1或者p2还有，就一直遍历，一位一位加，没有就补0，还要加上add
+ 时间复杂度：O(max(m,n))
+ 空间复杂度： O(max(m,n))

```javascript
/**
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */
/**
 * @param {ListNode} l1
 * @param {ListNode} l2
 * @return {ListNode}
 */
var addTwoNumbers = function (l1, l2) {
    let p1 = l1;
    let p2 = l2;
    let add = 0; // 记录进位
    let dummy = new ListNode(0); // 新链表的虚拟节点
    let cur = dummy;
    while (p1 || p2 || add) {
        let num1 = p1 ? p1.val : 0;
        let num2 = p2 ? p2.val : 0;
        let sum = num1 + num2 + add;
        let val = sum % 10;
        add = Math.floor(sum / 10);
        let node = new ListNode(val);
        cur.next = node;
        cur = cur.next;
        if (p1) p1 = p1.next; //易错：忘记判断p1是否存在
        if (p2) p2 = p2.next;
    }
    return dummy.next;
};
```

### 209.长度最小的子数组【滑动窗口】
+ 类型：滑动窗口
+ 题目链接：[https://leetcode.cn/problems/minimum-size-subarray-sum/](https://leetcode.cn/problems/minimum-size-subarray-sum/)
+ 思路：滑动窗口 --> 遍历右指针，判断左指针要不要往后
最后如果全部加起来都小于target（len=nums.length+1），返回0
+ 时间复杂度：O(n)
+ 空间复杂度： O(1)

```javascript
/**
 * @param {number} target
 * @param {number[]} nums
 * @return {number}
 */
var minSubArrayLen = function (target, nums) {
    let i = 0; // 左指针
    let len = nums.length + 1;
    let sum = 0;
    for (let j = 0; j < nums.length; j++) { // 右指针
        sum += nums[j];
        while (sum >= target) {
            len = Math.min(len, j - i + 1);
            sum -= nums[i]; // 左指针向右移动
            i++;
        }
    }
    return len <= nums.length ? len : 0;
};
```

### 125.验证回文串【双指针】
+ 类型：双指针
+ 题目链接：[https://leetcode.cn/problems/valid-palindrome/description/](https://leetcode.cn/problems/valid-palindrome/description/)
+ 思路：判断是否为回文字符串
先统一变小写，再使用while淘汰非字母数字的位置
+ 时间复杂度：O(n)
+ 空间复杂度： O(n)

```javascript
/**
 * @param {string} s
 * @return {boolean}
 */
var isPalindrome = function (s) {
    s = s.toLowerCase();
    let arr = s.split("");
    let left = 0;
    let right = arr.length - 1;
    while (left < right) {
        while (left < right && !isValid(arr[left])) {
            left++;
        }
        while (left < right && !isValid(arr[right])) {
            right--;
        }
        if (arr[left] != arr[right]) return false;
        left++;
        right--;
    }
    return true;
};
function isValid(n) {
    return (n >= 'a' && n <= 'z') || (n >= "0" && n <= "9");
}
```

### 394.字符串解码【栈】
+ 类型：栈
+ 题目链接：[https://leetcode.cn/problems/decode-string/](https://leetcode.cn/problems/decode-string/)
+ 思路：分成四种判断：数字、[、 ]、 字母
为什么遇到 [ 要清空num和result？因为遇到 [ 意味着进入了一个新的嵌套层级，当前层级的数字和字符串都已经处理完毕，需要保存起来，然后清空变量准备处理内层的内容。
+ 时间复杂度：O(maxK * n)
+ 空间复杂度： O(n)

```javascript
/**
 * @param {string} s
 * @return {string}
 */
var decodeString = function (s) {
    let numStack = []; // 存倍数的栈
    let strStack = []; // 存 待拼接str 的栈
    let num = 0; // 存当前正在解析的数字 --> 数字的“搬运工”
    let str = ""; // 存当前正在构建的数字 --> 字符串的“搬运工”
    for (let char of s) {
        if (!isNaN(char)) { // 如果是数字（倍数）记得*10,因为倍数可能是十位数、百位数...
            num = num * 10 + Number(char);
        } else if (char == "[") { // 进入新的嵌套层级，str和num都要入栈
            numStack.push(num);
            num = 0;
            strStack.push(str);
            str = ""
        } else if (char == "]") { // 开始拼接
            let repeatTime = numStack.pop();
            str = strStack.pop() + str.repeat(repeatTime);
        } else {
            str += char;
        }
    }
    return str;
};
```

### 101.对称二叉树【二叉树】
+ 类型：二叉树
+ 题目链接：[https://leetcode.cn/problems/symmetric-tree/](https://leetcode.cn/problems/symmetric-tree/)
+ 思路：dfs传的是left和right，而不是node
先判断root.left是否等于root.right，然后递归判断left.left==right.right?left.right==right.left?
+ 时间复杂度：O(n)
+ 空间复杂度： O(h)

```javascript
/**
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/**
 * @param {TreeNode} root
 * @return {boolean}
 */
var isSymmetric = function (root) {
    function dfs(left, right) {
        // 终止条件
        if (!left && !right) return true;
        // 此处处理
        // 1.其中一个为空 --> 不对称
        if (!left || !right) return false;
        // 2.值不相等 --> 不对称
        if (left.val !== right.val) return false;
        // 递归（继续判断，左左vs右右，左右vs右左）
        return dfs(left.left, right.right) && dfs(left.right, right.left);
    }
    return dfs(root.left, root.right);
};
```

### 155.最小栈【栈】
+ 类型：栈
+ 题目链接：[https://leetcode.cn/problems/min-stack/](https://leetcode.cn/problems/min-stack/)
+ 思路：如何记录最小值？用另一个栈来实现，push的时候它也要push，pop的时候它也要pop
+ 时间复杂度：O(1)
+ 空间复杂度： O(n)

```javascript
var MinStack = function () {
    this.x_stack = [];
    this.min_stack = [Infinity]; // 这个是辅助栈，栈顶是当前栈的最小值，一定要初始化一个无穷大，因为第一次push的时候需要访问
};

/** 
 * @param {number} val
 * @return {void}
 */
MinStack.prototype.push = function (val) {
    this.x_stack.push(val);
    this.min_stack.push(Math.min(this.min_stack[this.min_stack.length - 1], val));
};

/**
 * @return {void}
 */
MinStack.prototype.pop = function () {
    this.x_stack.pop();
    this.min_stack.pop();
};

/**
 * @return {number}
 */
MinStack.prototype.top = function () {
    return this.x_stack[this.x_stack.length - 1];

};

/**
 * @return {number}
 */
MinStack.prototype.getMin = function () {
    return this.min_stack[this.min_stack.length - 1];
};

/** 
 * Your MinStack object will be instantiated and called as such:
 * var obj = new MinStack()
 * obj.push(val)
 * obj.pop()
 * var param_3 = obj.top()
 * var param_4 = obj.getMin()
 */
```

### 43.字符串相乘【数组】
+ 类型：数组
+ 题目链接：[https://leetcode.cn/problems/multiply-strings/description/](https://leetcode.cn/problems/multiply-strings/description/)
+ 思路：想清楚竖式乘法的过程
注意： +是一元加运算符，它会尝试把这个值转换成数字。
数组索引 i + j + 1 存储个位，i + j 接收进位。
+ 时间复杂度：O(m*n)
+ 空间复杂度： O(m+n)

```javascript
/**
 * @param {string} num1
 * @param {string} num2
 * @return {string}
 */
var multiply = function (num1, num2) {
    let len1 = num1.length;
    let len2 = num2.length;
    // 两个数相乘，结果的位数最多是 len1 + len2
    let pos = new Array(len1 + len2).fill(0);
    for (let i = len1 - 1; i >= 0; i--) {
        let n1 = +num1[i]; // 这是一元加运算符，它会尝试把这个值转换成数字。
        for (let j = len2 - 1; j >= 0; j--) {
            let n2 = +num2[j];
            let multi = n1 * n2;
            let sum = pos[i + j + 1] + multi;
            // 直接记：数组索引 i + j + 1 存储个位，i + j 接收进位。
            pos[i + j + 1] = sum % 10;
            pos[i + j] += Math.floor(sum / 10);
        }
    }
    // 前置0全部删掉
    while (pos[0] == 0) {
        pos.shift();
    }
    return pos.length ? pos.join("") : "0";
};
```

### 198.打家劫舍【一维dp】
+ 类型：一维dp
+ 题目链接：[https://leetcode.cn/problems/house-robber/description/](https://leetcode.cn/problems/house-robber/description/)
+ 思路：状态转移方程：
i不偷：i-1能偷 --> dp[i-1]
i偷：i-1 不能偷 --> dp[i-2] + nums[i]
+ 时间复杂度：O(n)
+ 空间复杂度： O(n)

```javascript
/**
 * @param {number[]} nums
 * @return {number}
 */
var rob = function (nums) {
    let dp = new Array(nums.length);
    dp[0] = nums[0];
    dp[1] = Math.max(nums[0], nums[1]);
    for (let i = 2; i < nums.length; i++) {
        // max(不偷第i家，偷第i家)
        dp[i] = Math.max(dp[i - 1], dp[i - 2] + nums[i]);
    }
    return dp[nums.length - 1];
};
```

### 160.相交链表【链表】
+ 类型：链表
+ 题目链接：[https://leetcode.cn/problems/intersection-of-two-linked-lists/](https://leetcode.cn/problems/intersection-of-two-linked-lists/)
+ 思路：如果有交点，链表A的非公共部分是a，链表B的非公共部分是b，公共部分是c，所以走完自己的，走对方的，a+c+b=b+c+a，一定会一起走到交点
如果没有交点，a+b=b+a，一定会一起走到null
所以记住，走完自己的，走别人的
易错：不可以p1 = p1.next? p1.next : headB;p2 = p2,next ? p2.next : headA; 因为如果本来p1或者p2为null，就会报错，宁愿多走一个节点null
+ 时间复杂度：O(m+n)
+ 空间复杂度： O(1)

```javascript
/**
 * Definition for singly-linked list.
 * function ListNode(val) {
 *     this.val = val;
 *     this.next = null;
 * }
 */

/**
 * @param {ListNode} headA
 * @param {ListNode} headB
 * @return {ListNode}
 */
var getIntersectionNode = function (headA, headB) {
    // 任意一个是null，肯定没有交点(这一步不写也可以)
    if (headA == null || headB == null) {
        return null;
    }
    
    let p1 = headA;
    let p2 = headB;
    while (true) {
        if (p1 == p2) return p1;
        p1 = p1 ? p1.next : headB;
        p2 = p2 ? p2.next : headA;
    }
    return null;
};
```

### 718.最长重复子数组【二维dp】
+ 类型：二维dp
+ 题目链接：[https://leetcode.cn/problems/maximum-length-of-repeated-subarray/description/](https://leetcode.cn/problems/maximum-length-of-repeated-subarray/description/)
+ 思路：dp[i][j]代表：以 nums1[i-1] 和 nums2[j-1] 这两个元素作为结尾时，最长的公共子数组长度。
dp[i][j] = dp[i - 1][j - 1] + 1;所以要从前面的dp[1][1]开始算
+ 时间复杂度：O(m*n)
+ 空间复杂度： O(m*n)

```javascript
/**
 * @param {number[]} nums1
 * @param {number[]} nums2
 * @return {number}
 */
var findLength = function (nums1, nums2) {
    let n1 = nums1.length;
    let n2 = nums2.length;
    // dp[i][j]代表：以 nums1[i-1] 和 nums2[j-1] 这两个元素作为结尾时，最长的公共子数组长度。
    const dp = Array.from({ length: n1 + 1 }, () => new Array(n2 + 1).fill(0));
    let res = 0;
    
    for (let i = 1; i <= n1; i++) {
        for (let j = 1; j <= n2; j++) {
            if (nums1[i - 1] == nums2[j - 1]) {
                dp[i][j] = dp[i - 1][j - 1] + 1;
            }
            res = Math.max(dp[i][j], res);
        }
    }
    return res;
};
```

### 122.买卖股票的最佳时机II【贪心】
+ 类型：贪心
+ 题目链接：[https://leetcode.cn/problems/best-time-to-buy-and-sell-stock-ii/description/](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock-ii/description/)
+ 思路：赚钱就要，不赚钱就不要。
+ 时间复杂度：O(n)
+ 空间复杂度： O(1)

```javascript
/**
 * @param {number[]} prices
 * @return {number}
 */
var maxProfit = function (prices) {
    let profit = 0; // 收益
    for (let i = 1; i < prices.length; i++) {
        const diff = prices[i] - prices[i - 1];
        if (diff > 0) {
            profit += diff;
        }
    }
    return profit;
};
```

### 105.从前序与中序遍历序列构造二叉树【二叉树】
+ 类型：二叉树
+ 题目链接：[https://leetcode.cn/problems/construct-binary-tree-from-preorder-and-inorder-traversal/description/](https://leetcode.cn/problems/construct-binary-tree-from-preorder-and-inorder-traversal/description/)
+ 思路：前序的第一个是根，在中序里找根，就可以知道左子树的长度和右子树的长度。然后在前序和中序中，把左子树和右子树重新分出来，继续迭代。
+ 时间复杂度：O(n²)
+ 空间复杂度： O(n)

```javascript
/**
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/**
 * @param {number[]} preorder
 * @param {number[]} inorder
 * @return {TreeNode}
 */
var buildTree = function (preorder, inorder) {
    function dfs(pre, ino) {
        let n = pre.length;
        if (n == 0) return null;
        // 根节点
        let root = pre[0];
        // 左子树长度
        let leftLen = ino.indexOf(root);

        // 分割左右子树
        let preLeft = pre.slice(1, 1 + leftLen);
        let preRight = pre.slice(1 + leftLen, n);
        let inoLeft = ino.slice(0, leftLen);
        let inoRight = ino.slice(leftLen + 1, n);

        // 递归构造左右子树
        let left = dfs(preLeft, inoLeft);
        let right = dfs(preRight, inoRight);
        return new TreeNode(root, left, right);
    }
    return dfs(preorder,inorder);
};
```

### 19.删除链表的倒数第N个结点【链表】
+ 类型：链表
+ 题目链接：[https://leetcode.cn/problems/remove-nth-node-from-end-of-list/](https://leetcode.cn/problems/remove-nth-node-from-end-of-list/)
+ 思路：链表 --> 快慢指针，找倒数n+1个节点
1、创一个虚拟头结点（因为可能要删第一个节点）
2、定义快指针、满指针，都指向虚拟头结点
3、快指针先走n+1步（至于为什么是n+1，自己模拟一下）
4、快慢指针再一起走，当快指针指向null的时候，慢指针指的就是倒数n+1个节点
+ 时间复杂度：O(n)
+ 空间复杂度： O(1)

```javascript
/**
 * Definition for singly-linked list.
 * function ListNode(val, next) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.next = (next===undefined ? null : next)
 * }
 */
/**
 * @param {ListNode} head
 * @param {number} n
 * @return {ListNode}
 */
var removeNthFromEnd = function (head, n) {
    // 一定创建dummy，因为head有可能被删
    let dummy=new ListNode(0,head);
    let p1 = dummy;
    // 快指针，从dummy开始走n+1步
    for (let i = 0; i <= n; i++) {
        p1 = p1.next;
    }
    // 慢指针从dummy开始，跟快指针一起走，当快指针走到最后时，慢指针的next就是要删的元素
    let p2 = dummy;
    while (p1) {
        p1 = p1.next;
        p2 = p2.next;
    }
    p2.next = p2.next.next;
    return dummy.next;
};
```

### 384.打乱数组【洗牌算法】
+ 类型：数组 洗牌算法
+ 题目链接：[https://leetcode.cn/problems/shuffle-an-array/](https://leetcode.cn/problems/shuffle-an-array/)
+ 思路：洗牌算法，等概率选择每个位置应该填哪个数
位置i的数需要和在[i,n)区间随机取一个数进行交换
+ 时间复杂度：O(n)
+ 空间复杂度： O(n)

```javascript
/**
 * @param {number[]} nums
 */
var Solution = function (nums) {
    this.nums = nums;
    this.original = this.nums.slice();
};

/**
 * @return {number[]}
 */
Solution.prototype.reset = function () {
    this.nums = this.original.slice();
    return this.nums;
};

/**
 * @return {number[]}
 */
Solution.prototype.shuffle = function () {
    for (let i = 0; i < this.nums.length; i++) {
        // 在[i,n)区间随机取一个数
        let idx = Math.floor(Math.random() * (this.nums.length - i)) + i;
        let temp = this.nums[idx];
        this.nums[idx] = this.nums[i];
        this.nums[i] = temp;
    }
    return this.nums;
};

/** 
 * Your Solution object will be instantiated and called as such:
 * var obj = new Solution(nums)
 * var param_1 = obj.reset()
 * var param_2 = obj.shuffle()
 */
```

### 144.二叉树的前序遍历【二叉树】
+ 类型：二叉树
+ 题目链接：[https://leetcode.cn/problems/binary-tree-preorder-traversal/description/](https://leetcode.cn/problems/binary-tree-preorder-traversal/description/)
+ 思路：递归法（同一套路 好记）
+ 时间复杂度：O(n)
+ 空间复杂度： O(h)

```javascript
/**
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */
/**
 * @param {TreeNode} root
 * @return {number[]}
 */
var preorderTraversal = function (root) {
    let res = [];
    function dfs(node) {
        if (!node) return;
        res.push(node.val);
        if (node.left) dfs(node.left);
        if (node.right) dfs(node.right);
    }
    dfs(root);
    return res;
};
```
