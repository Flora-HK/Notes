# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RSGD7UHF%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T073027Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBUaCXVzLXdlc3QtMiJHMEUCICj4wUOpdxsJicIdYv6j2dK3JZ4FAZhq2CbWOws5FnQ0AiEA5cmcqieH7pRu6llbsB4ivHgmv6rGbX8v9A8NQqIbx0cqlwQI3v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEowwrxsbV7DvWyOJirrAy%2FimQxI7BCaHZvan5hdjWFPZI%2BHgCTOtghHcWafRwEGnH6ZqYhVI1wEPKmWglWftYsjrA%2FrRq8mqYHcm5nUOBw8eqlUlvwfcUD1ZumdwaUCFEFo8PzjMqNOjQHqSdtMh56VUFgMR6arXpjZlvfgd6BtM7XAvTgiU98IhsfgDEXzVX8N0ALtrFIe%2BhBChyXS%2FRBqT4Nb4Hu3egqr0Yc1UHXesN%2BDqvLy%2BmMVBHprnmKMWRkPH6QPhojiV0xvIHgCwaEem5mxxMjnnGdjiuK%2BkuORKBQPHoF%2BE34TL79zrGIjxngo%2BbvyD%2BFCZG%2BdHAc8nBAMFgI%2BKvcQezHNbWsF2vigh0I6IHZsG8QWXIPtMFmmG%2BjEStaif2rx10DwaRpEkd3l55ig5FHv56nMYc%2FpZHN9mmiDHzP7o6yyvJG6Mx1m999I3FOrp5qjg8ZzsTOXv6ZWKRGsZxhzskY0EmpKffHpG7OZvdeK%2BK96e%2BjjnIN6QO%2Fo2olueovbuh42%2B1ScoYAHXv1TOezJz4xoXHowIW2XAt36YCwCD0kGAVME6ZFUGPhQOCnlNKYKapwVsHlxsvNP%2Fm7ip9sXeGBrAmZzpTKislaQUM0O4FmFbpAK46Ho0dGejYv%2FieKZT9jGGbuxwdYt47lcyEAMayrEMImimNkGOpYBs66WAytDrY7JLpVqqwT5xRmb3s3KEg2zVnSYpIyBz9fy4ErymBJh2ONsnsdT29o0NBgRUtnp9zfoWvK%2FZ3ZgcZubTeL2gOrkGiyLup118xZv6yD4qzcen4EIsvlcrqRjfADscXfXBgU1fdgTqwdr%2BGQy6MBDt9H9yrS9TXEvwipoYKlFCdmDRO1KAaEH1BakVdXz%2B66l&X-Amz-Signature=b91a707fffcf6b32769903a01e7eb6a506724be8eff3de14782864909c8750f5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ed94d4ca16d9d3d7&x-notion-source=api)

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







