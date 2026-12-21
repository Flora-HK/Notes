# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W75F5I6T%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T082828Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEcaCXVzLXdlc3QtMiJGMEQCIA72bARRFTNgzlUd7PsYPA9yGvWDhO%2F7MCbIZSZBk4y9AiAzbtjAijbbnVRkEe%2B29wmLUqS3iMGb3%2BD%2F%2Bg5KufltHiqOBAgPEAAaDDYzNzQyMzE4MzgwNSIM449BJ8txpzO0SteQKusDzH8zAwHaUel5j%2BgVsQcO31fFdiXsx3q%2FyNSMOIOD4nAk5WfRgD6EIY0Gi8b%2BWPp8IcmX8cTBT4wIP11mMmsWL0BhUosRwXl7Gi8F0LtQJzatq%2BAd3ojHbEJs5ynKSiImFhf2NPw7wkGjxBA85KvyiBXWcULKfbHdTOeq%2FBWIocj0UQBvJJpsmEnpPP%2FmEe1Hrl975%2BqJy%2FWcfLf8D1FexKOYPWkh1QpCKelh7KlurrR%2F7xKhmFqSIAqYoF%2BVPdohrUex45gA8MGMCkhYZNT%2FgmSRgWqGZPtbXW1Kl0LbLnNBzSYddFYywd6k72ETS74sAdHex7y0%2BbCoX%2F%2BpMDGeQPW5seeOOXkSoUpDdNN8D1fHcdRAoQRJs8vnlq6QaQL91QF0DCWaIdmNR4gqMqfWu5asSyAvUi35PEM%2Fx4BQWiGbUebH0NH4fuoQW9H1zwdBOanb7oN55XKJGDwV6dleS6waK5TmjhXk9qiXEw2g3bijk%2FZ9wt%2BEIDoFQOH9QKyMd44%2FFjXA4VNIC8QHsglstraiQAisyuyxY3l0ZqdHWyOWJxz2XHjkelDvnPR9CCv7oCi9DjKm9IMpN%2B2kIDF5E6ux2XCHgzA0haGsL4OJRnXJvUCv5piF%2Bl0%2BKMBiRJEiLdP%2Fv2O7UpSq4Xow5puj2QY6lwH818IeCm4TnbdmnP8b19VAWjVQ5XnJ0NTfHWdFCe2%2BmVdjffc0ZWS0aFmhhNvzUSrwFi9BUUpNH10%2BXftJgKqYtN9ZIM6xUD7PzTLbA2pWqzG8r6o6%2BF2Bcr7F4iyPdszPTdqBM9LXKkNGiUBOb7RK91Gdz7XUBR1lXs6DGC8AXA3yzRzqEYRKdLEqYXBHXToOSjMk%2BLMg&X-Amz-Signature=48ac2dbfc958c3b0ea595c9c362f7f74f5f2ed40a7741fb4bec9bc36ae6cb253&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b9f41f5c41be8c5d&x-notion-source=api)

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







