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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/79b2a317-63ab-42bd-9194-d90f4e5fccd4/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664CYJ6ETC%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T162616Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEgaCXVzLXdlc3QtMiJHMEUCIQDh25ylUKy6bkR5YyLhpRyw2660m6GqJkCwfByhyy9CVwIgVmKDBsCIWTMrzm374AamOSDeyFvqItKPCjurROCftIsq%2FwMIERAAGgw2Mzc0MjMxODM4MDUiDKW%2BALLv%2FlGKUIpTZSrcA0s2UwqUYdWPo7gv%2Bxas73%2BkGT7%2BRz2ab1wVq%2FiTRdxnkd7eBEk1zs%2BrPvlMzGnlK5OUDGAR2IZzg2JhL3F5jPY2IVDWgczNsnzSo%2Fxe7TY78w6oOmCVyrtyc4PoxfKa5ZHmPazI4jMy5B3Fe01%2FKKVDZwOKQ4GEU1x%2FBtEu8rtD9SzNG2jC3wpAxUJa9aL%2BMa56v53uZjlhPve7QfxBVHjZZv%2BLutFg63fxL9k5GwOJOlHMD%2FvV2EcDjU%2BmH5JH6zVM604sH1oTZ5e5GV12wq%2BMWxFel1dxyvzA%2Bf7vmiirMsRm8nMjsilhH5v5zABpsKEUNePNKpdF9Hd%2F%2B0OaoABq80zTUVA6k%2FQf4djAOaUkU9PhSAkQnU3ik%2FGIBLSiN3mIMgG3sWVoUevQc3%2Bw4giozvFajT3aqWIPfBOJBlOwaP5oFw672BGIKjmo3B5Fn8xcgDV2UKhMRmTmoIYI7qC7SUQF2dIZmHrh5JNIVFe9bRrZjcsGJ6ycllRTLpmL%2BPK%2B8C%2Fnxd6TMoHSntG0UxunxPHDKlMTxOcCbcTOyYT2VfW20lyKrUvsEUA0b%2FnpdrIR1E1grNw9KViRr06m%2FkRCELAWYntXalFzKqMVGroHAr5BYZdjtfo7ctUJMOOT69gGOqUBa2Kv4tUBn8c%2BXTukYuS3IDbH9K1AlN23Tnq8ix2QdIaZqQZv2YtcFEc8XQZXdlQCQqCGaFnBZWYNGDC2DD1FVyE2nQtjoLsJkdq0oIxJzn95t2rEUj38qwS7%2BeXYdsdcrBDm48dfFs1gZQLQgyHh4BrbFYRz8r3cn52KtsgUXbKlPeqG8z%2FpRW2NaI9TfUgZNpL9MuIaiUj0fDcwENyesHG%2B3gCn&X-Amz-Signature=5cd32262bb85d905d9e4d6034a95038a7f12ea4789f318096a08ea31d445bfd9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/9acfca21-6bff-444a-8975-bc5bd6bab6dc/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664CYJ6ETC%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T162616Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEgaCXVzLXdlc3QtMiJHMEUCIQDh25ylUKy6bkR5YyLhpRyw2660m6GqJkCwfByhyy9CVwIgVmKDBsCIWTMrzm374AamOSDeyFvqItKPCjurROCftIsq%2FwMIERAAGgw2Mzc0MjMxODM4MDUiDKW%2BALLv%2FlGKUIpTZSrcA0s2UwqUYdWPo7gv%2Bxas73%2BkGT7%2BRz2ab1wVq%2FiTRdxnkd7eBEk1zs%2BrPvlMzGnlK5OUDGAR2IZzg2JhL3F5jPY2IVDWgczNsnzSo%2Fxe7TY78w6oOmCVyrtyc4PoxfKa5ZHmPazI4jMy5B3Fe01%2FKKVDZwOKQ4GEU1x%2FBtEu8rtD9SzNG2jC3wpAxUJa9aL%2BMa56v53uZjlhPve7QfxBVHjZZv%2BLutFg63fxL9k5GwOJOlHMD%2FvV2EcDjU%2BmH5JH6zVM604sH1oTZ5e5GV12wq%2BMWxFel1dxyvzA%2Bf7vmiirMsRm8nMjsilhH5v5zABpsKEUNePNKpdF9Hd%2F%2B0OaoABq80zTUVA6k%2FQf4djAOaUkU9PhSAkQnU3ik%2FGIBLSiN3mIMgG3sWVoUevQc3%2Bw4giozvFajT3aqWIPfBOJBlOwaP5oFw672BGIKjmo3B5Fn8xcgDV2UKhMRmTmoIYI7qC7SUQF2dIZmHrh5JNIVFe9bRrZjcsGJ6ycllRTLpmL%2BPK%2B8C%2Fnxd6TMoHSntG0UxunxPHDKlMTxOcCbcTOyYT2VfW20lyKrUvsEUA0b%2FnpdrIR1E1grNw9KViRr06m%2FkRCELAWYntXalFzKqMVGroHAr5BYZdjtfo7ctUJMOOT69gGOqUBa2Kv4tUBn8c%2BXTukYuS3IDbH9K1AlN23Tnq8ix2QdIaZqQZv2YtcFEc8XQZXdlQCQqCGaFnBZWYNGDC2DD1FVyE2nQtjoLsJkdq0oIxJzn95t2rEUj38qwS7%2BeXYdsdcrBDm48dfFs1gZQLQgyHh4BrbFYRz8r3cn52KtsgUXbKlPeqG8z%2FpRW2NaI9TfUgZNpL9MuIaiUj0fDcwENyesHG%2B3gCn&X-Amz-Signature=a9e9a00a89d9b4bfa3fdaa0ce2bc01010425c8f15a7ed848b82b40aa7ee2daa4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



