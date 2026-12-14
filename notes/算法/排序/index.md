# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666TLORN7Z%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T165609Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCfGq7qhX0lsUOtaUhXTRGisGdr3m6xhdIFRRmQetSSHgIhANQ6S0BiODRzf1tUyuYTE%2BYRDoLRY87efbszM8%2BsqHyGKv8DCHEQABoMNjM3NDIzMTgzODA1IgxeW%2F3FYKMua7swF8Qq3APfzhcHMWathv0Xu%2BEU271a9tIUm3Ek6gQn4QS%2BHFWyO7CUUnznNXzQv%2Blhr2UVBil73wdVEe8Z%2FWP6sIbOBeBOKweYa5TVLm9cZpyf5HSGXoeGU27Lyjs4LsmhXuBEKw80xWGXs4Ln4dSvq9UVPSCYcIGTvXYsXWUyDrviHfrKAfWCn2aeQjW9dsKfZRfuG9A%2BTzJqNcVPZ7AHNqLsTk2ZI%2FU%2BxnLpAXUUgQyRqtZkHk67Jfd%2Be3FZmSi8pcBUUBaFD9yRNRKpYbM0ZfyEb1svq4Ts7SIGZ0a0Cd9yavMFXC7dYVhm201rKivW2gHQ3UlCSjN%2Fg7DrQ5sOJ21QylGC9XIpfZK7o7sA3JxaVYdOVmgHETHTb4BAGjerKzxlnk7ZtnnHwpSiT7kFqUQSVCHFuelAOiJMQI5THiMBkOpEo1%2B8iTIeB1CKviGnKhzfmQ904QvHRmYogIfDuDWG38F7jwPhaUi%2FLcRJVSLetB%2B2li1UBDIYHJFuz5Vtua7qofECS5%2BUxzBjjNsSzeB7c2%2FCaYCHsIR1KEcvnU4h1Ag2cxvCKooXq6tdNSq%2FSvWQw6CCHIUbRD9aQ39I5CwWK0KqkaOb1WBqi9kcBMsVknESJE%2BNwGnzHojAOVJZHzCdtYDZBjqkAZH%2B00Y2EvWbcj3AI530O9oy8JQ7MJhvuKM33ez0NAhJpsisk%2BBf%2FMS1ncMVbx2QNpK23wg0yrXakRq5njkg1u%2FA2P%2Bc6%2BZTRuvxvVDWIQ8WnvRFyTiBYrkKNdrci%2F0G3BqwgExo%2FLdDaLlbKHD1Y%2FKMzd%2FXviIluN8TFpTCe2maYKQ8tBPX0Uu60TwS%2BlvtN48TVxsQkemNK6%2F04UlOzBhaDTlx&X-Amz-Signature=fe524d0c18224057b4171bd534cbfc971b05b8fa3a3158b03771d88e158cf269&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9b4b960e18c3e26b&x-notion-source=api)

说明：

- `n`：元素个数。
- `k`：计数排序中的数值范围，或桶排序中的桶数量。
- `d`：基数排序中的位数。
- 稳定性：排序后相同关键字的元素相对顺序是否保持不变。稳定：保持；不稳定：可能改变。
- 快速排序的空间复杂度主要是递归调用栈，平均 O(log n)，最坏 O(n)。
- 希尔排序的时间复杂度与增量序列选择有关，因此不同实现会有差异。
- 计数排序、桶排序、基数排序属于非比较排序，通常对数据范围或数据类型有要求。

综合排序：在选择某种算法的时候，除了直接考虑时间复杂度和空间复杂度之外，还可以根据**数据量情况**来分层进行排序，在样本量较少的时候使用插入排序较快，在其他情况情况下使用其他排序；也可以根据**稳定性**进行区分：基础性数据使用快速排序，非基础性数据使用归并排序。

两大不可能：基于比较的排序不可能时间复杂度小于 `O(N*logN)` ；时间复杂度 `O(N*logN)` ，空间复杂度小于 `O(N)` ，具有稳定性的排序算法不存在

一、基于比较的排序：

二、不基于比较的排序：

三、算法稳定性：

1. 定义：对于一个待排数组arr，如果使用算法A对其进行排序之后，其中相等的元素的相对次序还能保证跟排序前一样，那么这种算法A就是稳定的。（对于基础类型数组没有应用价值，对非基础类型数组有应用价值）例如如下情景：
1. 符合算法稳定性的算法（直接进行较远位置的交换一般都不稳定）： 







