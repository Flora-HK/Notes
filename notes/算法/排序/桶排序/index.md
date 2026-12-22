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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/79b2a317-63ab-42bd-9194-d90f4e5fccd4/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Y46RMVPC%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T083116Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEF8aCXVzLXdlc3QtMiJIMEYCIQD4t1jegpo%2Fhdc%2FqmFbkYdlQNUlhMH697OVyObod05s7gIhAI5GgV86a30pka9XNXhesaK9YBJD0aGrW%2FYO1ZXLiQCXKo4ECCcQABoMNjM3NDIzMTgzODA1IgxKAiQiD9%2BpOgCfNYAq6wNy%2FTaAay5iDwOVvOvl9lxfFcilh6A6PBLR8hQOj3Z42U6pClPw1pjO3%2F4i9jC0widkSjZFwgfO7i18Os6qiSzyukg0VG0SYemZ6qN%2BBweudgrv8bNMeWqafTu%2BRgRO%2Fx7I2ftpQ6coQavoCJgwCDT9NGBeH%2F%2Bpincy8aky4yJPMVSADaLVzEfOEU%2BrVqK2biptBhvavz7mlY6Gryla8IA5LHNaOGxIcKEhRhbtwvvcAkFmd2pISH9rjnALpHb%2B4TBe07zL2O0zAk9jFs6u%2BYgFt4PratCYBjWQ36U7I%2BlSsFdyWThTtOFWLa8Uy0HlOwf5%2FfnB%2Fub9zcv8QIWwRerWySN9Um0%2BnJSyn91dL7N%2BNhGr31ptYDZtaCexAVFRk7BzRfl4fNliF1KyTg1KeIB6jJXtSGmOSHDhzAbGYNUzC227O45FBPOLIYM6wIjIrn9D8Zk3lLfhB0tdNW%2B0ZeGQwgW4uI3FiYbsguyMiOhMhk1xJ%2BE2Ra1bWq4v2Aa72vUBv9b7Q1SFCNSiFWpPz2scaCO2LmEtu1ZytTV1cY5eW7twGxo33oDTX%2B4AkZUnuKwgyGK76E%2B7nuOYbCSSdFXeJwN%2BqPP8Cwjy8%2BqNnTh795FbCYL7MclkWAnCIFXoKO64pO4pvAcwuMVsjDDBrajZBjqVAR%2Fu6djOPY0V8DxLOHx3NupTR2fqJer6EckZwegqIRc1ysh7iEpqDXyM4%2F9%2FVb6Lboedxnn5Vk1ZiU091oLgHl92fYcLKDy9p1Kl4J8pWfgIZ1fk1%2BThzOADvJgVeFaaxNHRU6Uk1p0JAepYL9cDNw83cqQ2lKb3ASCSbH51vGApm%2Fp0fb1a2rUOyrjCt%2Fa%2F5o4DBO%2BS&X-Amz-Signature=5181f7ff4432aa16771fd8a5083c757b6fe01685b62d2f4b34898945236a17e1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=65187b09ada05d2c&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/9acfca21-6bff-444a-8975-bc5bd6bab6dc/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Y46RMVPC%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T083116Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEF8aCXVzLXdlc3QtMiJIMEYCIQD4t1jegpo%2Fhdc%2FqmFbkYdlQNUlhMH697OVyObod05s7gIhAI5GgV86a30pka9XNXhesaK9YBJD0aGrW%2FYO1ZXLiQCXKo4ECCcQABoMNjM3NDIzMTgzODA1IgxKAiQiD9%2BpOgCfNYAq6wNy%2FTaAay5iDwOVvOvl9lxfFcilh6A6PBLR8hQOj3Z42U6pClPw1pjO3%2F4i9jC0widkSjZFwgfO7i18Os6qiSzyukg0VG0SYemZ6qN%2BBweudgrv8bNMeWqafTu%2BRgRO%2Fx7I2ftpQ6coQavoCJgwCDT9NGBeH%2F%2Bpincy8aky4yJPMVSADaLVzEfOEU%2BrVqK2biptBhvavz7mlY6Gryla8IA5LHNaOGxIcKEhRhbtwvvcAkFmd2pISH9rjnALpHb%2B4TBe07zL2O0zAk9jFs6u%2BYgFt4PratCYBjWQ36U7I%2BlSsFdyWThTtOFWLa8Uy0HlOwf5%2FfnB%2Fub9zcv8QIWwRerWySN9Um0%2BnJSyn91dL7N%2BNhGr31ptYDZtaCexAVFRk7BzRfl4fNliF1KyTg1KeIB6jJXtSGmOSHDhzAbGYNUzC227O45FBPOLIYM6wIjIrn9D8Zk3lLfhB0tdNW%2B0ZeGQwgW4uI3FiYbsguyMiOhMhk1xJ%2BE2Ra1bWq4v2Aa72vUBv9b7Q1SFCNSiFWpPz2scaCO2LmEtu1ZytTV1cY5eW7twGxo33oDTX%2B4AkZUnuKwgyGK76E%2B7nuOYbCSSdFXeJwN%2BqPP8Cwjy8%2BqNnTh795FbCYL7MclkWAnCIFXoKO64pO4pvAcwuMVsjDDBrajZBjqVAR%2Fu6djOPY0V8DxLOHx3NupTR2fqJer6EckZwegqIRc1ysh7iEpqDXyM4%2F9%2FVb6Lboedxnn5Vk1ZiU091oLgHl92fYcLKDy9p1Kl4J8pWfgIZ1fk1%2BThzOADvJgVeFaaxNHRU6Uk1p0JAepYL9cDNw83cqQ2lKb3ASCSbH51vGApm%2Fp0fb1a2rUOyrjCt%2Fa%2F5o4DBO%2BS&X-Amz-Signature=3c10ce1c92a4657c3d4e946858e49c1945692e1ca4b7470900853bd6e05340db&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=89c6fc0db0ef19bf&x-notion-source=api)



