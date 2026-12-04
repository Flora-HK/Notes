# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Y6ID65ID%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T025334Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDnjUtPKYX18v0qOXCGWzHPAcYZ6WxPPjFX4z9oOB%2FN%2BQIgWzxzOs3DR2TcR8uqQvckc%2BPZo6eCPomBmKK0%2FpgSZtMq%2FwMIcxAAGgw2Mzc0MjMxODM4MDUiDGw8NZ2fEDv10eZUqSrcA%2Bubb4FRJd8uJtFSm7RfGUNI8X9PGd%2BzbR21eBfMB4EU93PMfYYTLrsU7vExtnNIAyzb%2Bkg5EHrxvleuPU01H0DOk2M3fgg%2FRfKr%2BKSgFVXPU2Q6hvibufj%2B3JVMcCczi5ytjpOP7z6wbtWfSCrtuIy0RNYynkD6G0bluErWkZ%2FLifwWT8HcHBFl9%2BYUNEoCj%2FMd%2FyvVffOZPUJjz1RWnHwwdSBbOOO4SJN4wF03BgAoRv%2BOGx6%2FWpURe3XfCgi05efTU%2Fk8dbMkoaGz0dI3oee%2BFvlq9Ip3wrTZwVnDFO8rPrZHgQq0EbBvzK5Wdz78NrQ1ZZnLWSFWktwFiIO74qIdFC4eYbxEZzktOHY65FqrVfkNc7zQbD2bNN5epYqZ8WDlStVkJPetnxwkqP7ZT9FVWE6kcrmL0S4k7uW0aZ%2FROSbDts%2BRf97%2FJu%2FH%2BQCnkCD8QAvtes7A2reJXW7HhkPotnMTKN5pj3z%2BTHWw%2FbxrGGeFBvMoC2YvYaJrTmXfe02EppBJfjkstpXDMF%2Bk5Ach2q8HcHQ69%2F%2F8a1F4PRIklfadRZDxkaiD8z0bcxLEXcOfDhWkLA8xXMz%2FbhlodrILLNzAfHJSMpuACpoJWejg6Zs3%2BbFT1ZwEX4E1MIi5yNgGOqUB8PFhnXBJUk06j28c6mY9nMzzVV9Dy5uId%2Fz46DaMsJQ4ODAANZyRkRjNeHtFO1YJyuaZtv7vBYkv0eBk8MTDIQ0q%2BzOySSmUcJD0ckc6YE75rBpuCL9GPJ%2BtGje%2F%2Bxo6vVksZ4XtrLniP%2BJ63q1RBTJm85PmbMhTkdyn6TxvStgdQEMF1vVQXLNU%2FsebNa66R4RnzFkMgrLpuJl7WsMCL0AdG6fx&X-Amz-Signature=4a85ce0f9c09203b3c73670cf497e54ec5fc46f0db9ef3c52b4b000a20ba6aa5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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







