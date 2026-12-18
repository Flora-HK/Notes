# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XTB4PXZK%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T074832Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEP7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIAVRUL1FXeiCIV8LMEJ3yW0EQvYnl5EfXunn315fk7lyAiEAzaMVIcNKohWGrZN1VG5C0PlWooy1LmNYjfDw2CEEOGsqiAQIx%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDOOwDruPz7%2FcZ3v7YircAwfDWqO%2BaLLFw2p4FIwDSaDN1yWb9WHyMI6j6n03iQOj5j9w8WoLDV%2FvThjKHIlL7Gsl1ZNDmtl6%2B91ufcDhmQJ%2BkCOuaN7IS0TYTqSjj%2FpIkUt8RM0WWgtZzc2NLMBjQvPvIJlwPQkRxS9YRG3I5eOVx2oPikfnHQcEWlORqe4IyYEbifdH0IkkPzowRJgpqxN0LvVkR0d62ByQhxDp6bXfAlAUjVh6k8YZlbxDG1qtfnEbYhjqRt6mtIXsWvdYRawDnbCP6SXaYGih%2FqNFvnlZxrqoGHqwAUvbh9zOFfWj4D8EmXNsu5eVKnQgpEYDi5%2B8egZCid9CHQwtA8eAA2MwNlLdT7Ur4OvhcPDWWX95SFvHokQIfB%2BX1O%2FJNoRbsva4X2ytrpUYNgsZSy%2BmH3%2FCIX9n%2BG8%2FehVmzgPoRdMrD336jxrxPAyy9yDswXmpgZEsvSiTa5944XhP2wQ6oLio4nHT8IxlL3hJMQnfJyom8XEAgVC8pzszxmwOYwGwf6mQLjiNzixAcIlBQtt6Uc9855HqcPy8EphPi3yZWLbL10PUgvKtPyIdBI8kwGoqPDlGBqSOWZgcvVCIEcxWCjPbUcA5DJvhhYyvZlv%2BfNA63WAASn6mHw6n1U9FMNyWk9kGOqUB22fxJVbPKHOoB4ZBz1lWqjhg%2BftTh8nyfAXR1YJiNg53VuYzJdkz76YyQtrn1b7DQHYzagIoqFTHzqvMRXWq7HnaDIKOtQB8cz8aev0uZoG2N%2BOWUFOpFE9TAteHgbZj0Z05UB88T7UFEoQoC0wfX7LiSclKg7JKqJEPGCMFj5L4kiSymwMPVgPnDC%2BIbH0TMtuafv1jTuVF9YxByqdQ6yqAUJcJ&X-Amz-Signature=826e108d89c3f09a64162894f316c952eb7d83d22c71cf034205f4dc47003c27&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6495cba1cd128884&x-notion-source=api)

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







