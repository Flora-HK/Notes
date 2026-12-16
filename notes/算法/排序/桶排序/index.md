# 桶排序

一般情况下都需要根据数据状况来定制 

例：

一、记数排序：

使用一个词频数组进行统计，统计“1”出现的次数，“2”出现的次数等等，到最后n位置上的数为 i 就代表有 i 个 n ，按index顺序依次输出若干个index，致使数组有序。时间复杂度为O(N)，但是当待排数组元素量很大时，实现起来很费时。（借助数组index本身的有序性实现排序）

二、桶排序

桶：一种排序时用到的队列结构容器，元素先进先出

桶排序：

1. 准备若干个桶容器，按顺序记为 0号桶，1号桶，2号桶…，n号桶
1. 针对待排序元素的个位数字，分别将元素放入对应的桶内（个位为n就放入n号桶）：然后，再依次将0-n号桶内元素依次输出到原数组中（对某一桶内元素而言，输出遵循先进先出；对各个桶之间而言，输出顺序遵循桶的序号顺序）
1. 针对上面输出后的数组元素的十位数字，分别将其让入各桶内并依次输出
1. 针对数组元素的百位数字，再分别将其放入各桶内并依次输出
1. 完成以上四步后，即可得到排好序的数组

优于记数排序，n进制就对应n个桶即可，但是也要求待排元素必须要有进制。

三、桶排序代码实现方式：

1. 先通过分析待排元素中的最大值，来确定需要进行几次出入桶。
1. 然后通过循环依次对数组进行若干次出入桶
1. 出入桶实现方法：

a. 设定两个数组 `count[]` 和 `help[]` ，针对 `arr[]` 元素的某一位数字，将某位数字 i 出现的次数依次记录在 `count[i]` 上，然后对 `count[]` 数组进行一定的操作：将0~i 位置上的值累加，并将其存在 `count[i]` 位置上，这样我们可以得到 i 位置上的值就是当前待排序数组中 `<=i` 的元素数量；

b. 我们对待排序数组 `arr[]`从右往左（可以保证让元素先进先出）依次遍历元素，其个位数字为 i ，则将 `count[i] - 1 `，得到当前数 i 完成该次入出桶后的位置，将其放在 `help[count[i] - 1]` 上；

c. 更新词频 `count[i] = count[i] - 1` 。

d. 在依次对每一个元素都进行了如上操作，保证已经遍历了 `arr[]` 之后，将 `help[]` 倒回 `arr[]` 中，进行下一位的出入桶排序

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/79b2a317-63ab-42bd-9194-d90f4e5fccd4/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X3P2L7Z4%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T131259Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCE8JOsyo7yT9agzF%2FxIi0s4y3%2FdsTSUFrY7e7pUJd%2BuAIgCXWWIQoy1rJb2AmZ3Ez9aClghHy2yohUEP7pnzx3zD0qiAQIm%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDF6%2Fg68CjHZSEZLrLCrcA3GXHZovAbMxwzvVr8UlEI%2FfFD9DvDh1gNKB%2Bd1i5R%2BhYsMYT1VwrJi4U%2Fr4pcM%2FGChiMFjA3%2BG2jOPH3SFo%2FLfDh9iF1TSlFjWuxyF2%2BPi3ZQLVWobMVkq0NkieGxmA7SNLHOjP3APPDEP%2B%2Bp02%2F6lvVQYNiuZDOIT9lCA4inU97nXVTf4L5Tex34P2kWQUvjs1lhaY%2BchknFR82iEiCIOEztXWxyDTkXzELfN9wHrIVggrTuL2ZClNRLLoyJQ%2B0pgz4QneRkNnRkjNHaNZ67dhmWkQ%2FV2xwALPp3Ip2hOQyVAWxp4I9npiWoMDWGx9%2BFgdt0jATGvZ5zd4XrOL1FQZiJ4OC4dK5hLXLYaKeaLWqDpSiAO574Mf1ihHR5Q9w1sAyBUaaiLxRiWWJxqjFw50TbyS%2Bua7NmEAnOmVBdsTTJ3FiC0M4MOPn7RUlr2IKwJX73YPwHpWH2K8A9tPmokrjpmxoTReL0b9wHkTOB%2F4fbYtghSW3Ah07%2F9fcVdw1T%2BjlIu66ANfx7vtDRdWd%2FF3NRyquGc6rottRqRRWxzKGtr5bHco5CioG5vNgDUGeCMU42b7FrrY5g7S3vI8H4qMOVrTRGLklnCBZyLJeppkrqxZYswuQV8wKjHoMO%2FeidkGOqUBdJ7ZPmZk95gu49vU3Ec9R%2BAm1C0R4GhRGXeeEjZqEM8Lp2Zns4Sq4vK7o7Zroi7cT2z3HTW%2FzBK7F139RqX44Do42n55eYMbrZ13xRHe5PX%2BEdcn0YyEpjpxvP%2FeTuLeuNl9PMIVhPXhzo%2FtTJj62MbyhyWqhTXddGRpO%2BBjWfAdNOcDgOOLfohaBWY7E7bxDolH64OdIHRAw4nQnDNnp%2FbGb70g&X-Amz-Signature=9a66c6cfbe065db21765f2c66425afb5210a5134ca9b56adb2c0ab8e56b7bcbb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e3994766d30554b6&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/9acfca21-6bff-444a-8975-bc5bd6bab6dc/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X3P2L7Z4%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T131259Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCE8JOsyo7yT9agzF%2FxIi0s4y3%2FdsTSUFrY7e7pUJd%2BuAIgCXWWIQoy1rJb2AmZ3Ez9aClghHy2yohUEP7pnzx3zD0qiAQIm%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDF6%2Fg68CjHZSEZLrLCrcA3GXHZovAbMxwzvVr8UlEI%2FfFD9DvDh1gNKB%2Bd1i5R%2BhYsMYT1VwrJi4U%2Fr4pcM%2FGChiMFjA3%2BG2jOPH3SFo%2FLfDh9iF1TSlFjWuxyF2%2BPi3ZQLVWobMVkq0NkieGxmA7SNLHOjP3APPDEP%2B%2Bp02%2F6lvVQYNiuZDOIT9lCA4inU97nXVTf4L5Tex34P2kWQUvjs1lhaY%2BchknFR82iEiCIOEztXWxyDTkXzELfN9wHrIVggrTuL2ZClNRLLoyJQ%2B0pgz4QneRkNnRkjNHaNZ67dhmWkQ%2FV2xwALPp3Ip2hOQyVAWxp4I9npiWoMDWGx9%2BFgdt0jATGvZ5zd4XrOL1FQZiJ4OC4dK5hLXLYaKeaLWqDpSiAO574Mf1ihHR5Q9w1sAyBUaaiLxRiWWJxqjFw50TbyS%2Bua7NmEAnOmVBdsTTJ3FiC0M4MOPn7RUlr2IKwJX73YPwHpWH2K8A9tPmokrjpmxoTReL0b9wHkTOB%2F4fbYtghSW3Ah07%2F9fcVdw1T%2BjlIu66ANfx7vtDRdWd%2FF3NRyquGc6rottRqRRWxzKGtr5bHco5CioG5vNgDUGeCMU42b7FrrY5g7S3vI8H4qMOVrTRGLklnCBZyLJeppkrqxZYswuQV8wKjHoMO%2FeidkGOqUBdJ7ZPmZk95gu49vU3Ec9R%2BAm1C0R4GhRGXeeEjZqEM8Lp2Zns4Sq4vK7o7Zroi7cT2z3HTW%2FzBK7F139RqX44Do42n55eYMbrZ13xRHe5PX%2BEdcn0YyEpjpxvP%2FeTuLeuNl9PMIVhPXhzo%2FtTJj62MbyhyWqhTXddGRpO%2BBjWfAdNOcDgOOLfohaBWY7E7bxDolH64OdIHRAw4nQnDNnp%2FbGb70g&X-Amz-Signature=fe79ef3129fc2c014be510c8201561bdbff5f44e27302fbb7495149100ba2306&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=646de34a51fc8ab0&x-notion-source=api)



