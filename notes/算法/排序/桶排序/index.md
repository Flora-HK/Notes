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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/79b2a317-63ab-42bd-9194-d90f4e5fccd4/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466T34OHRNO%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T092457Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIHQIRkwq%2FRElbBpfrH8giV8JhmDaWgF8V42O3sektArXAiEAqotu8mjOhwutVAg54K64IL%2B%2B3RQ3TDyv6gAgBu9sHZwqlwQIuP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDKB5Wv8BXJrgAAeixyrrA9u96W4%2Bx67kPcFdHdTNvvaxmHQeih0%2Ba6AlUabSKnp7WILYWWuwqDJ40hITpFX1QykeB0FEFT3rdVkBTJecFwL%2BA%2FgHms%2F3Um81qKnpCw4ZD3heP1M8ADGKZ%2FhPS6yBwZEkABqEgDVQ4DJPQb59hmCc%2BSjo%2Fr8R%2Fng6YlZrcPovt9b7HcDqoRiKDwhiQErm8KwKC4Fm3xAOP4lWs%2FWuabQkZLF2xBDSWsWd6RGg1lEc7UQ4QGNzrRlPN0aYZi2S3DKbxDK%2F9ddbSiH9KxrAEbi879lgEUKkiDC7kkLQkLig%2F532YBAhp2P04DrPtBMzeoSi5CBp7PiCWgSB0WshgraG8Qb57fnbD3pCpsSFeoCLuzBNz8%2FhX4EvuHpcum6A2hkotKAWVKoR96nZor4ccH2l7Jr32YPHhlAvi1bMenj7BIfioJ3fiwDG%2BiG23041ageXSLg3B1AKa9ImuQgvgcoxUGyGC2g1U4K3tWWSdKum4XjDtt%2BPA8knhzGqrPEAYSmGMn7pRTmxWJfmLYJfEFf6SSTNuS%2BxQ2%2BmmAPp5OczAm8Yl%2Bm71CrjISWdh9WvKDHeWG7zalVffaeQd%2FAi9hPX5Eocs1TpD9JJFQPIlAtfL18daO8zGDPWr96rDf2P8CfMDc%2Fce55jMqcQMLuWyNkGOpYBHEGhtqgriASUTL8tqAWx%2FrQCgS1%2BufJY93XSmsv8YAB%2FXcfOFqAZwhOJ5BQfW3gbqa%2BGWc%2FPH%2FgiTRWe8ydRr815qmz7UfCkTi4f%2B8W5MKIb4NyXqq%2FLzV3UDtz5LWtiFeneWKV9cw7BeJwIv87q117cT2aT7BX0qI0DwbREWZl00l8%2BzXpBbuuUv0nCxF07C%2B353K%2BT&X-Amz-Signature=0f4db251f6e3143a3ebb401090383c57d1f3ff99fbca4003f85ae3d9573ff0e9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1e4f5e6ae8ce5df9&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/9acfca21-6bff-444a-8975-bc5bd6bab6dc/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466T34OHRNO%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T092457Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIHQIRkwq%2FRElbBpfrH8giV8JhmDaWgF8V42O3sektArXAiEAqotu8mjOhwutVAg54K64IL%2B%2B3RQ3TDyv6gAgBu9sHZwqlwQIuP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDKB5Wv8BXJrgAAeixyrrA9u96W4%2Bx67kPcFdHdTNvvaxmHQeih0%2Ba6AlUabSKnp7WILYWWuwqDJ40hITpFX1QykeB0FEFT3rdVkBTJecFwL%2BA%2FgHms%2F3Um81qKnpCw4ZD3heP1M8ADGKZ%2FhPS6yBwZEkABqEgDVQ4DJPQb59hmCc%2BSjo%2Fr8R%2Fng6YlZrcPovt9b7HcDqoRiKDwhiQErm8KwKC4Fm3xAOP4lWs%2FWuabQkZLF2xBDSWsWd6RGg1lEc7UQ4QGNzrRlPN0aYZi2S3DKbxDK%2F9ddbSiH9KxrAEbi879lgEUKkiDC7kkLQkLig%2F532YBAhp2P04DrPtBMzeoSi5CBp7PiCWgSB0WshgraG8Qb57fnbD3pCpsSFeoCLuzBNz8%2FhX4EvuHpcum6A2hkotKAWVKoR96nZor4ccH2l7Jr32YPHhlAvi1bMenj7BIfioJ3fiwDG%2BiG23041ageXSLg3B1AKa9ImuQgvgcoxUGyGC2g1U4K3tWWSdKum4XjDtt%2BPA8knhzGqrPEAYSmGMn7pRTmxWJfmLYJfEFf6SSTNuS%2BxQ2%2BmmAPp5OczAm8Yl%2Bm71CrjISWdh9WvKDHeWG7zalVffaeQd%2FAi9hPX5Eocs1TpD9JJFQPIlAtfL18daO8zGDPWr96rDf2P8CfMDc%2Fce55jMqcQMLuWyNkGOpYBHEGhtqgriASUTL8tqAWx%2FrQCgS1%2BufJY93XSmsv8YAB%2FXcfOFqAZwhOJ5BQfW3gbqa%2BGWc%2FPH%2FgiTRWe8ydRr815qmz7UfCkTi4f%2B8W5MKIb4NyXqq%2FLzV3UDtz5LWtiFeneWKV9cw7BeJwIv87q117cT2aT7BX0qI0DwbREWZl00l8%2BzXpBbuuUv0nCxF07C%2B353K%2BT&X-Amz-Signature=569492f170c1b0709666848526d92a95cac6d73a3c18196ff4ac6823e305f5f5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4627f56a913418b6&x-notion-source=api)



