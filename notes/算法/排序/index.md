# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664UQX6DSR%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T235600Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEI7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCfnNCW3iIC1SSrPO0jWr9qGmhJvm3dee5u4fxqb4VBAgIgCNJnV0ySlqMpDihpGEvPomLUdHxiVALKapKlHfbaZfYq%2FwMIVhAAGgw2Mzc0MjMxODM4MDUiDD7ihj4BG9QK8rqaoSrcA%2F8ttVO%2B%2BnH477%2BYZUFVGqUnZ81jenVvzVJLenZWatOqU2G4pYP7g65DoxVK5sdEOEoLtTeDQshgpXdqYM0YHdgbs%2FGG7lbTmtxY98jS0C1%2F85yqCQc9hcbUAfjtIjrieQGO5%2BaTEa%2FSojcFi8JnKNfwAlm%2FopJRz%2BMlJkhj6Z8BWKsIgHA%2FhJ7lHhBTMmMiXW%2BzQcNKqoGVmDRLcDC%2BGnq0Hyk9w2jglu93Z0acbJ3xRG5bzloS83uDQ%2BbM37ILi1jpSxguXQm43CpAaUwIKI3Gw%2B14HCvb3ARf3SWSryyKrDjnEd0mw%2BIExTzixVk%2BjCoq4qK%2Bi205uZvdmtcSS265iybbqfP%2Fvo0X80v%2FcA3xGou93MOlCrO7XGmYyvndL2JbZN4PCeNjg0ywcEXyZPdj6WqhmiU5yFFWCzNGT0oCE6MztDVUzrxUUYFzWzEVyfYkw0%2Bt3BWjV17nUkonY%2BLer1%2BfLUwohuwkYgxEmxmq5Hh8W9L2UL6Ww7El2J8N1eOkhTvBb9YXEE8zwtf3%2B9nfmwTwP4OfA5Ny8auxkbHdqavuYExYahULisAqrq4GokdFYm6mEVgsdePBkuuNPdzfTA5skwTMO9bf%2FBlPtKD1Vt2Ka6iLGQ2BlZYvMMSvwtgGOqUBuN8U3dbfwciUVYD1AAJj2P5%2B6lakMF9CZ%2FiXZKmGml0JAHtEb2ZqoZT4Ua7q6lXd%2BQMHZ%2FRXAjn%2F14B9IFks6XclwmtQvb4IxnxxBmk5GZWRth3ycMianDVhmOtIV0BL7webs0BPDTgYqNTDwq4lRjG9As5BsoxP68DulDoCQDZCEPqZMEgdyJj%2FP%2BPmv2qBDdGw6I4MLoMEsb%2B6lz5sXHrAo%2Fe5&X-Amz-Signature=11dc5866855b240021d1ca9fedaf76abde9e463de0fd85e48f6ba4dae198f006&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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







