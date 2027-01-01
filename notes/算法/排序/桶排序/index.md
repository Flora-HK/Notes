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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/79b2a317-63ab-42bd-9194-d90f4e5fccd4/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SPEVDJ2P%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T092152Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJHMEUCIQDNJHymICo4v2gl3%2BhyovN6tK8WkhYPRBs8DR7e18GvBQIgK9j%2BwSOoDspbjGHaXG7zuwZaAK6FAXvFCxBzM%2FTdvaIqjgQIFBAAGgw2Mzc0MjMxODM4MDUiDHlwbSAGckOwQAB2vCrrA4X%2FnH9lHLUVtb5BNC8jxhAyBGOd3X5yh2t1u8USm7Icjt3XlBYGx9m81P%2BrZ4ID57jGR2hZRp8pF9MZQGym5PfnTKEAR6WWObOZuw1r21YONIIzm0E4kC7J5dB2kmVe6XoZ9dD6Pxl7F6JRC%2BfD5%2FbYAFkxmKb7vtmbg3ZmPdHkcC9yuO7375aIIVZTVAResWTB6EyYzc4AqUoalh93CBLCJB3LuMMUwQB5ya5OdvRNk9AIqrJzkc9RkFlaWjkCmcJ0wkwPfxfRqATFuGeFaOjjc2R5TfSiF71dbzilihGPrSG540oTKdj6nfNk%2BN1Qy0MFW%2BZBYm6sPMbL3pCeX0B6YK0rh8u4nkjMJ8ghrEAOgRy0%2B9QiEDmVjpgiz1sDGH2WktFga7haOAiALLnWhQl4naQBPPIhU2ej0OZi9Rt7AWYaexKPbEMjiRHfW3DOdGoaAy3mfwhdB9vCD32wComLgBCj5bKg1chHPYMHgMueZNoegv%2FpZbWyoMB7VX9l0LZZ%2Byl17pP%2FtYWCV1DhVgrHVHhfdnzxoWKg1ITYuOOZxRCMMQ3jwaIzkKEZDohdNdgEVL%2FyHluhD50F9rNlObGHT08RtQrdU2JlfyiuvjkVLeYHrDkw4XNipCGjq8m5LfflzC4wi4ur%2FcBrMMjE3NkGOpYBg0zNFNB6QIowt2BE2lg2TZzZEaoehHh%2B9T0vJAl6AqGlBoOr5pJLp8FzL5LsdAMvhUOHlbrtjPtVoQ9O8EkqjRbDa7weo6FbCeuBWljlgsKEWmZ4bIIZdJRVbXLcWAZdLDNXVCHM7vpqzI9quBljMOY%2BFzcOKUWOGCufFrNxSkkr1iS115DMNeZy2SA1%2F3wtGQC6050e&X-Amz-Signature=ef5603a46e55419f9b80fa5550555600395d24a0054398a24a12eede2bc0e1f0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=373d82056317ca6b&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/9acfca21-6bff-444a-8975-bc5bd6bab6dc/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SPEVDJ2P%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T092152Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJHMEUCIQDNJHymICo4v2gl3%2BhyovN6tK8WkhYPRBs8DR7e18GvBQIgK9j%2BwSOoDspbjGHaXG7zuwZaAK6FAXvFCxBzM%2FTdvaIqjgQIFBAAGgw2Mzc0MjMxODM4MDUiDHlwbSAGckOwQAB2vCrrA4X%2FnH9lHLUVtb5BNC8jxhAyBGOd3X5yh2t1u8USm7Icjt3XlBYGx9m81P%2BrZ4ID57jGR2hZRp8pF9MZQGym5PfnTKEAR6WWObOZuw1r21YONIIzm0E4kC7J5dB2kmVe6XoZ9dD6Pxl7F6JRC%2BfD5%2FbYAFkxmKb7vtmbg3ZmPdHkcC9yuO7375aIIVZTVAResWTB6EyYzc4AqUoalh93CBLCJB3LuMMUwQB5ya5OdvRNk9AIqrJzkc9RkFlaWjkCmcJ0wkwPfxfRqATFuGeFaOjjc2R5TfSiF71dbzilihGPrSG540oTKdj6nfNk%2BN1Qy0MFW%2BZBYm6sPMbL3pCeX0B6YK0rh8u4nkjMJ8ghrEAOgRy0%2B9QiEDmVjpgiz1sDGH2WktFga7haOAiALLnWhQl4naQBPPIhU2ej0OZi9Rt7AWYaexKPbEMjiRHfW3DOdGoaAy3mfwhdB9vCD32wComLgBCj5bKg1chHPYMHgMueZNoegv%2FpZbWyoMB7VX9l0LZZ%2Byl17pP%2FtYWCV1DhVgrHVHhfdnzxoWKg1ITYuOOZxRCMMQ3jwaIzkKEZDohdNdgEVL%2FyHluhD50F9rNlObGHT08RtQrdU2JlfyiuvjkVLeYHrDkw4XNipCGjq8m5LfflzC4wi4ur%2FcBrMMjE3NkGOpYBg0zNFNB6QIowt2BE2lg2TZzZEaoehHh%2B9T0vJAl6AqGlBoOr5pJLp8FzL5LsdAMvhUOHlbrtjPtVoQ9O8EkqjRbDa7weo6FbCeuBWljlgsKEWmZ4bIIZdJRVbXLcWAZdLDNXVCHM7vpqzI9quBljMOY%2BFzcOKUWOGCufFrNxSkkr1iS115DMNeZy2SA1%2F3wtGQC6050e&X-Amz-Signature=7b39d419247f7096891d27f0fb915306e49650681a18cec4871b29a7eea3fe5a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4b7829edc340993b&x-notion-source=api)



