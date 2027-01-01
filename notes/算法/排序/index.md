# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QJDD2F7N%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T092151Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFEaCXVzLXdlc3QtMiJHMEUCIQDzJl202UiUyMfSN1wy5pZTxDVfrHNmN9YY9ldjIHc4fwIgIgS7QPciD4%2Fdji0kA6%2BJZYb3zSHo4CBAg03q93fqKAIqjgQIGRAAGgw2Mzc0MjMxODM4MDUiDBFPvS36qijU%2BaxXvirrA%2Bd%2FuhEDQ3ADP9eR4c0YJsjGqWiBtujhcvLyI2TNvZxIexVbmjHsI0B1bM2N0q8LkNSne3JcJ%2BYGm4Uq09J1WE4oNBUNKFT0t3wIG%2FkhR5H%2FiHSu8huLbTDRePcOQbC57EBjDmqmAkQugsg9WOVInTL%2Bl83p5q4PP%2FJYD5cmOgjDbZDUgjB%2FLWYFP8j7JAncEkqClAc4bLE9JWTUl7%2BoPHPTj9t0Hbcbs4JSGjZ6yShrRODDqNL1qGcO%2Fn%2FzA%2BB8d8v%2FoeQRVCQsISDQ78%2FVMsPv%2BvP5Fv%2FnVoRugMr%2Fs4jYmrsqR7OCXLZmNXvXyseXcqPwrlUC0pbqiFCxvmmFOpqVr9QMNwPRA%2B5iWyFFDLVNSboVnkHSMDb2d0zcOGGJbypUsFphD4%2BX3k%2BBJTGWDev2al0aSJxPCcSoZgIUXZ7cdfogbhLoXhJQRZe9Ww8vg7WcDoXB1jJ59VU64L3BMd9sLbNvAmFzZB6K0ZkX1A0SgStq%2FzV1KBC6Gdpde0dHnkI30Ee98yMEKxydbjy5ynZnhRNZd9pSbii%2Fe7O6WpbTm6ImMV37OwJH9V2y0VQQzltM%2Bfx3BuFYvam3O7VLvX56Ver8YuZyRXukkq7lkm34rlwop87kr8wXoR8Wq%2FqRq7X70YkB5bCLHle2MJfc3dkGOpYBVGixP0amEepH3epeI0nu1xjHOAbt5iF%2BW1qiPsR4w0c9vxK16mC1hn3FviFFSqv0%2FucWZsFR3J8Gxybcjkbn1067HbGy4wUrYYIfEiOxR7%2Bn6OF4RwKaLIXR3K8CrGwpMVz5Wga785RhKZh0hOki1vBfs%2BKGcrNL2mRE6CWmMARG6H5NyAQlz3afiYY4vAoHDUMwVa4c&X-Amz-Signature=85a65a1993a1e508b0eb77230487104efa6c5caee78bf026863852be9656ff4b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a25736e2d332f779&x-notion-source=api)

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







