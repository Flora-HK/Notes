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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/79b2a317-63ab-42bd-9194-d90f4e5fccd4/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WAGEI2LT%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T074834Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEP7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBKHBAxlvk7eGIpLlpSWSQc4TU97Y%2BuEbRzlI3JhKGsYAiEA1pbnk9cbP9%2Fzupwkax7cDuZMpAcgvm81snu75q5%2BWX8qiAQIx%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJ%2Fp1mFdO%2B4URcaRcCrcAzsTm5PNtjesxDL5BcqviLwdVMc%2FFaMnOt1d1KqPp2AkYRBnr0K1MyADvKQJJorgsmbHTKhgtOlcU3%2BqTas6O30CCVpivkzLASn%2FDlvgnEHZjLOZCxZV3nMJHcR0SIezpMAgS7p4MWCRjHXnL4Nhxu6%2Bi7qeiMb%2FQlX758sgTWmgV%2FdPam%2FlOtKSp287gw1SRU95HQwEKGSVJGOkjZOqWVaN7gjXantZ6f53v1VQrs6nxOX26DSrAtvPnJD%2FO1qmbE6LQg0hzBIYvx7%2BUfDX6EqsSmMGnjoXVNaQ72JBQVhls2nubPpNOWxrKtqVNhVFzR6AKlZByMqUZwN6PDrGjbUWMw9ZwX2r4YmqabKCiB4BFEQx1k3pV9041z5OaszYfensJBQcfeGhYfYhNU9GWRqyfGDEfJLNmMQ8dcxb9wPyEtBXqewmtAaKWcUyUG%2FjmXUhsdPb9wWLZ20hgkF3oasfNqQKifxed0q6%2BdJmgkGlROJOGpsGRMrbU7BZdD1pvm4omKkKHESaXj%2BC6%2FF%2FCdgozFXNVAgXm1cOtejuGVuxBXhj6MYiRwWKoveBs1322SKsQAGctOrp4PTNLKtcISP8Sc9DSNoAHwvkSNKvdZSgaw0rhLZnMFaEgxx0MICVk9kGOqUBEQNsoKFvnkLb7P%2F%2BSsuW8fjNsDJAR81DoIqZlYbka9AJ%2FJyTS3IJAx38Tzea%2BCdNqhRRaHxQWvf6ULMOyhqN%2BBP63rMxFHKFD8EMDZOVPa2RaVSfD5WzBLJh4LfiwtpNN6VVDsnIqo84ox5pvopg06dA9ya9Ed2gXkRqOvCL59bCfr8euYEUwalOAedBEOxQJlhnHTl4EoYV%2Fh5bRkTT%2Bnk%2FPri5&X-Amz-Signature=2eaf30f30bff98a6ca22a94067d1027a31110243ca72f149af0397de2199b0f3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ec2f96f7924e4517&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/9acfca21-6bff-444a-8975-bc5bd6bab6dc/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WAGEI2LT%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T074834Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEP7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBKHBAxlvk7eGIpLlpSWSQc4TU97Y%2BuEbRzlI3JhKGsYAiEA1pbnk9cbP9%2Fzupwkax7cDuZMpAcgvm81snu75q5%2BWX8qiAQIx%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJ%2Fp1mFdO%2B4URcaRcCrcAzsTm5PNtjesxDL5BcqviLwdVMc%2FFaMnOt1d1KqPp2AkYRBnr0K1MyADvKQJJorgsmbHTKhgtOlcU3%2BqTas6O30CCVpivkzLASn%2FDlvgnEHZjLOZCxZV3nMJHcR0SIezpMAgS7p4MWCRjHXnL4Nhxu6%2Bi7qeiMb%2FQlX758sgTWmgV%2FdPam%2FlOtKSp287gw1SRU95HQwEKGSVJGOkjZOqWVaN7gjXantZ6f53v1VQrs6nxOX26DSrAtvPnJD%2FO1qmbE6LQg0hzBIYvx7%2BUfDX6EqsSmMGnjoXVNaQ72JBQVhls2nubPpNOWxrKtqVNhVFzR6AKlZByMqUZwN6PDrGjbUWMw9ZwX2r4YmqabKCiB4BFEQx1k3pV9041z5OaszYfensJBQcfeGhYfYhNU9GWRqyfGDEfJLNmMQ8dcxb9wPyEtBXqewmtAaKWcUyUG%2FjmXUhsdPb9wWLZ20hgkF3oasfNqQKifxed0q6%2BdJmgkGlROJOGpsGRMrbU7BZdD1pvm4omKkKHESaXj%2BC6%2FF%2FCdgozFXNVAgXm1cOtejuGVuxBXhj6MYiRwWKoveBs1322SKsQAGctOrp4PTNLKtcISP8Sc9DSNoAHwvkSNKvdZSgaw0rhLZnMFaEgxx0MICVk9kGOqUBEQNsoKFvnkLb7P%2F%2BSsuW8fjNsDJAR81DoIqZlYbka9AJ%2FJyTS3IJAx38Tzea%2BCdNqhRRaHxQWvf6ULMOyhqN%2BBP63rMxFHKFD8EMDZOVPa2RaVSfD5WzBLJh4LfiwtpNN6VVDsnIqo84ox5pvopg06dA9ya9Ed2gXkRqOvCL59bCfr8euYEUwalOAedBEOxQJlhnHTl4EoYV%2Fh5bRkTT%2Bnk%2FPri5&X-Amz-Signature=1ec6bb5b89ee1ae53a015b6153769f423e17ffe6fa7c99dc4572f6f4e9cd6ecc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=75b1e4f3ddbfb7a9&x-notion-source=api)



