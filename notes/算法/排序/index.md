# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666U74H2PV%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T110944Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFMaCXVzLXdlc3QtMiJHMEUCIQCcRK068pjXzfoR8aixTVa8DreWpwe5yzIHrFJz5nGAKwIgWz0wNEMq01ABBQGJF5Q4rGrE0Xv%2BPZaL6ysg9FYci10q%2FwMIHBAAGgw2Mzc0MjMxODM4MDUiDGchmM7iS7jxi13gHircAzZbmuML33JEvdL1BnC3vBqFTPaooV%2BWz4bXN62CXPSnP78LGm%2BZyPDKwIraKRBXpka6mf0ZASTVNRv3X91jIw3%2FGpr6748iEag7U%2BSfE1dGyeYn3UlfKvIIPbsjwMa%2BGfyknuQG8vrpByREtpUBuanj%2B56mfUta4Ts5ZJyUZHlJ1WS5zHcOxsGGThUu8SDnmX1SaY6VZcukXEV4OF30GNTSN2n0bsMl%2FJb7cNdUkI7v%2F%2Bcdk%2B9Cw2ShO%2F0F75My%2F74%2FkPU48q4IwAukG%2Bsa1aOQ4VQ%2BHA0UPrhv0CNkOjkQwIB0r2og8i1NEZy6Bib7VXL2L8h067Nrjcw%2BjxamrtqNsCmV9UqPtPnnjg9NffmlsscIJ5uV6IDqv3n74SLSdQrOyBaKAc0CurKqHE%2BMXH5d7T7YaIHT4ZgqlI02%2BK94NqVBOg4yvoyVm3Q6LkElCEiEeeFuTuLzqjTgE0AgEoaykXOLtsirtSsjULr7fMPjvtBIs2b3oRglW6DkO3OJZ8O2Qfm9sYaWAc9AKnjiROGPWKnYiNJ05ZXrNhJcimxbCSxATWhCUSUe3rmf0%2BT6daPcERfDX1T1kO7nnSULDSFuMsjD2QI1071ZuZpApHJgCpiwGdyQAFAoA5ezMICvtdgGOqUBfA4rXtUJrzmCufw2p6gy6%2Be6cfxnYEZKMyUz%2BO7yGLtKTpbbD4bFRJbD2cQkAvrS0gQksFZOE9DMKE5lxD%2Bpdt%2FmrxCH8WTwX5VzryWqsje7bDfOKC06N2k%2FamK0y6KL6huVXHliCSU%2B%2FiUsOpiTDHEMvx3%2FEnEK068cjXmaO0UzJAd4GBnIs8DFfQ2lAxsUxEA5IFHOafwO9%2FHzolUvMozZ68mS&X-Amz-Signature=75e7c672b5c834ac07b5a95a3a878c74b72f47d75777f10bd42fdbead491476f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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







