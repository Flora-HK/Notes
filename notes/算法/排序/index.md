# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663BLQBTY7%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T095704Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEN%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQC0rKLg7WqBMRRVBLbeIHR9TgR%2BSO1X5k3YXRfhSzkSgwIgJV7WD4Yg3XK7D4%2FIwU8ZnObhNUpWErlPI3uU%2FFkntTMqiAQIp%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDBHCL2Tg3AnifsXxDCrcA4g%2Fx3dOhYSe9RNhSa%2FM7UraDM75elNF76TDt4GfGY4GXjl7r4Zq4fNI1i8w5JKHadkScoNIMhsiNnTN4xeNXfSRgKLRyWXcvd0wY%2B4KAJMsI9LlBhkf644KJPUXBo%2FETNMrO5LaplaAjF6XTRfjIcql0ir551%2FMhy0ms%2FqhUGbC19QNlvs7ThyGatV0E0JJ5SQJ1Hifns8Elzt5JM6B8%2FxQaH%2FuAki7K6flADKEnJWQoTVfn7XIUum%2F2DifNDF%2BHM1SVum7ZTQ2F31gFjNW5L%2B1VvOlAxkXaYuvBPVgHm6ZBTRwB4t%2BDhCK8Y%2Bracs99rwDeTgxsYS4cfiP0PRa2kZTaL9Q%2BV8pulGvL7moArz7m3mYxMkzf4az7bolDg%2BlYwA6yodNffDotOb8X4P%2Ffgwhn0H%2FofThMhHHbeezTRWUQdFwCMB9Eg8jH0eooMUnFhl6XkJgwjLH7C%2F2iUxs4iR6YBPtM1bmocAyu%2F6l%2FWpHc2aETp5MYMJU6MrPe1qVcdHuLpxuRscW6CTChPU5k4Hj5tt%2B6xew7JW3F8ytUbedWS02p5wE1Jp674MklKzTp%2F%2BgxHcg1OAGhAzf7ASEZi%2BGr8XLT5mPJFhMAf1n3SESjn7DGgYQx%2B6fA37CMNKA1NgGOqUBZjRIyzumBtD8Z5mxJQ3JoAvUFyWoYl1C%2BcAH2HT1NXVk9JovD7Rv82jjqlgV773lORlkIxS4zS%2FgAmqAUD7CYEe%2BE0AW4h2efRVEfh0RJpwi00H%2F79Hoc6gqlmv8iNtOMMXcScwbzCnOCbf3AsQgz4sCBdJDIK%2Bzbv0sXizPLk1fsoFf6CFHZOjpvm94FH9Drp6GBXZUxxaR4tvD45xBAM06%2FyiP&X-Amz-Signature=acc8eca62083f05c6295d2fefb5fbde4fd00728ff3bcee5eb01a18ae3d757ec4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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







