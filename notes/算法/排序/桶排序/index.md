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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/79b2a317-63ab-42bd-9194-d90f4e5fccd4/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663LI2LGWG%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T084942Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGMaCXVzLXdlc3QtMiJHMEUCIGN8OV2SYCpqVTPA8HCQemGzK8jyaO2Vk%2BMOSW6AEH%2BoAiEA2en75B8mkMJqBBE7C%2BdJ7Z%2BeHmdS9GaTG%2BBTv0Ae9MkqjgQILBAAGgw2Mzc0MjMxODM4MDUiDAnPEZANXlAKHvMEiCrrA9%2FGp9b2u7Db43%2FzYpAJN6NZTMKCrZhSaabKcvwL5gPuyWCu81hHjaiJZkpCCHlU0Wn5bRryTZNF7bJm5twesgWPqMOdxPDZDCwVLxo%2BtXTTHIVoohiJRbX%2BBv4ACVfIIjI5HJ4OSvWEjyvwVH37a89Xhd14fTReGoqYHimisoETcpL%2Fc0ntf3cHR0ouofkbntlPJjtjb62aZxdSePlXf%2BY4S5QKQWL4TmbgSVxcHxKTaCJbbWWOk%2FUOcZHk3YOgSPmFlLNkBnKY85h9p0HjOU80cJ5DaKZkYwhqdxcbU1m4VIweLdQ%2FbzLi%2FULNhzijaysqBbkog%2BRdh0lZrEnMVe4OQb0F5B7066ZrMp3MBsw4OMeigeayx3grpVc1wTk5CcA0py3DKD6kuOVIs6ZSFJlwgmmwkF2W9v4Wi8zs9kRfaXreryUvvtkTAzzMbVvTQDFLNPlpXIzkp9oChRG0sSG9uv9uKsp%2F3qn41c5mOYnsOkyxIwtp%2B81YKSNNdjO%2BjQkVeFsNHRMfcB2ZM7HiV6hJAGi73TtGR1dePzYEgP4t9%2FO06Wvck%2FG%2FTObHmTwg5b%2FH6XGmkXSf5MY%2BJH1pc%2BzH2wGgxxvereqXiiRigGvkuFcFdRhhVUB1BdgR%2BBBs%2FxakJBQmO3%2FVlvw6MPbX4dkGOpYBjk6urywnDtC%2BJHGNK8SfteoNVH06iFxn5rs23Rc9Zf5PoygtQRmS5Cg75bc8FNKXT9YCaWGReyNtRTe0Y6fh%2BGpKVv9eyX9FGweh2wOW9pw%2BBUO1UOleWc1EP%2FR%2B%2F9WvyVJbWAeAwuRrMRswUgp3yKet36Z1w0SHSrrnqHQxcrDpyXLyoXpuchJMDJK43CbF35Rm3Aoq&X-Amz-Signature=fb2b30cdddf386b831001bbfb1318c3147429c24c12ea4de74243a8984d47ac5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9f55d34dac30ae84&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/9acfca21-6bff-444a-8975-bc5bd6bab6dc/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663LI2LGWG%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T084942Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGMaCXVzLXdlc3QtMiJHMEUCIGN8OV2SYCpqVTPA8HCQemGzK8jyaO2Vk%2BMOSW6AEH%2BoAiEA2en75B8mkMJqBBE7C%2BdJ7Z%2BeHmdS9GaTG%2BBTv0Ae9MkqjgQILBAAGgw2Mzc0MjMxODM4MDUiDAnPEZANXlAKHvMEiCrrA9%2FGp9b2u7Db43%2FzYpAJN6NZTMKCrZhSaabKcvwL5gPuyWCu81hHjaiJZkpCCHlU0Wn5bRryTZNF7bJm5twesgWPqMOdxPDZDCwVLxo%2BtXTTHIVoohiJRbX%2BBv4ACVfIIjI5HJ4OSvWEjyvwVH37a89Xhd14fTReGoqYHimisoETcpL%2Fc0ntf3cHR0ouofkbntlPJjtjb62aZxdSePlXf%2BY4S5QKQWL4TmbgSVxcHxKTaCJbbWWOk%2FUOcZHk3YOgSPmFlLNkBnKY85h9p0HjOU80cJ5DaKZkYwhqdxcbU1m4VIweLdQ%2FbzLi%2FULNhzijaysqBbkog%2BRdh0lZrEnMVe4OQb0F5B7066ZrMp3MBsw4OMeigeayx3grpVc1wTk5CcA0py3DKD6kuOVIs6ZSFJlwgmmwkF2W9v4Wi8zs9kRfaXreryUvvtkTAzzMbVvTQDFLNPlpXIzkp9oChRG0sSG9uv9uKsp%2F3qn41c5mOYnsOkyxIwtp%2B81YKSNNdjO%2BjQkVeFsNHRMfcB2ZM7HiV6hJAGi73TtGR1dePzYEgP4t9%2FO06Wvck%2FG%2FTObHmTwg5b%2FH6XGmkXSf5MY%2BJH1pc%2BzH2wGgxxvereqXiiRigGvkuFcFdRhhVUB1BdgR%2BBBs%2FxakJBQmO3%2FVlvw6MPbX4dkGOpYBjk6urywnDtC%2BJHGNK8SfteoNVH06iFxn5rs23Rc9Zf5PoygtQRmS5Cg75bc8FNKXT9YCaWGReyNtRTe0Y6fh%2BGpKVv9eyX9FGweh2wOW9pw%2BBUO1UOleWc1EP%2FR%2B%2F9WvyVJbWAeAwuRrMRswUgp3yKet36Z1w0SHSrrnqHQxcrDpyXLyoXpuchJMDJK43CbF35Rm3Aoq&X-Amz-Signature=c85d2eeb25c7cac1140fbd03f91c5cf0df0d8823d092f307fe05f03b96cf30d8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c94e27b5178ac4b5&x-notion-source=api)



