# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WVF5NPY5%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T084940Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGkaCXVzLXdlc3QtMiJHMEUCIQCDypQmZdImMmMtPkzfPL%2BO793t3LJHT66Y1Npf%2Bn3mVgIgD28%2FGiHmfE4KLLNJcr%2FZVPh5FiF2YnSkU5RQU%2BEJuHYqjgQIMRAAGgw2Mzc0MjMxODM4MDUiDM%2B5BDZQ%2BiyLVwJabirrAy%2FfImO05TklmvRerQrwptGfqBlDGtjS3Gzzubndrgwdx4GG2JOe7%2FXnDLm%2BKwkVB2wLxdCxBncnUMUl3RujO1U5moQRuxq2UjbcCCPYygP9W2Sf8DQJzcPBNCXp8itH5ueOKWOp9vF21dhRpJb5SH9mxw3rF8VKCJmDraqdQ9%2Flr4ORIgqpoal%2FWiTFdCNuVMwm0O%2FX0UT4H5el2%2FRs6IPoAyJytruTFqsReZeLqhJfVEXRfVFREP%2BMm4Dp924ZtIaQVqpw7HwRsBqXfnskW268xWgvBqP%2BQx%2FTnK9Q9bIMNNotACUxdXZ0egI2dWdNozTCEf9yJ4%2BiMhq1i80i%2BwWv%2BHl0X8NDXI2ey2JP2qYp2BywdQVX7TmRBpztX3BYqpDfuSFLxgL0O3bJKodwFh5p0Ai7q97sLFByoMEzTtz%2FQz7udkBhAOIsqj27IEdGP0FDZYz%2FoWaSP46GZ2oIk9Q0bw6yvjjRMSaUSO9qic7VzwqAPBdi1zVrerSZ30m%2BUJbXco%2BgUK9P4bCmToW%2BqKJJionXaLsAVjFFAWcX0uNnq7ukJf4znLkgdYe0245O%2FNL641%2FhoZTvObUsbNAN2bgooHysp9KzE5L4QozYfccQFkJnwA9KAjjJXw%2FwCeISUdnRTLkWSfcMTykXMJPq4tkGOpYB5UiIpwIjQYlr50soV79QSRUeMynU2ehLPNnon%2Bb4uNHRfVF8taOXD%2B%2BXhc%2BlxIVcCeRSKlXYg51gi0x90Z2bOICM0jhsmz5fTjOJ%2FGPEnDCE70Z64aabswpltIaAF6kxRerwWc0QjZJVOFz%2FgF0%2BT8w1oIChPbx8tC%2BLNERkevvBawFeXUoniNUzWG4CXhZ4zn6UFP%2FP&X-Amz-Signature=2a9c992b60af1ceaba1a855e1b8cadeca30de0a1d007c342be9070217b226993&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c24013d728cda5e6&x-notion-source=api)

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







