# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YPEWAQEA%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T082150Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCM4jk6bEiUDuvE8u7%2FmjMDIqkGUt8Smw3ZJZ4EMTBtogIgSGyP1jinAz31LX5CCfjP17re4gf9%2FnBDqFK6thuFNOcqjgQIVBAAGgw2Mzc0MjMxODM4MDUiDIfi4J7T8Lk%2BiqIYvyrrA7qYTnylc3PyVYqpsLlLaZ8yt9iSvdgdAM3UG3wMuvtePaoZ%2FzVoX07Jrd6IrhFmax2Q7bp1xda6ToTWV8lom%2BWFMpcGUA6IUxxl8%2FErvJI%2FXQXDpT5rBTT%2B%2BpUVI93Gq1CHruRRDa%2BBcus48JanD733lAI%2BbBGkbT9dZa7TmYh8SZOxPpW0SMnuwIrmKFcGfc8aLbf1Db1W34TOq%2Btd%2BR4PHM4o1j8%2BkOH%2BSmt5CDLdSgvlHE72q1S7Np8Ocv2sH4na9EYXgbss0C6zIcdnbYg68nQhYDX2vFwCvKns4C8ww64JppFAk7v4FmNCDJdUA3M%2BN5kn3c5CCPvc41AA1kkvzifmL8fQZqFkxqJS2pzCIO8vyOkdFShsp1Z6FsxljTSz02NLY7pLPqhZrSu4%2FXB5JV2gaTWjZ48YDWvOUxT8wbCYfQ5t11ysglXZUKKKeMNcK2kpX82BcInDMok5s4ZN5G2mtQlzZtIT8oQ5jqiumIUYwnhlRHrOq%2F2mdvy8hn9HyiLJbmef71%2FU3SZQiRWe%2BvO%2FTgsAw6KWsnWdvUuCdW4NOCP6WLBJASnroc6AyCHfYdGvP7eYLE2Cm4VGarOmJGUU7n6h1KbZini1OzTqw7o6yR6LcJ6IXdbmxWb%2BvN5jXvYu0T6XZdXCMKmwstkGOpYBoobySxh5l%2BpJLhT%2F7bJk6e9vrbTlkOZv9YlCGUHf62ifdDlAOPBI0dzB6ymhPudCeew41qbf2IzfWu71jhXWHf%2FCU3lyBshR0Fsl8VUO%2B%2FbOwuPLEIlWdDk4iJ67ejrULNDplB%2BZzPmOiYTQ6zmj2S4SNVyIF1d%2BcFngCB9%2BC09huAMu9qyAAwUy%2FGRtZg%2F57apsyC2D&X-Amz-Signature=aa2559a3f12a7f1c88c1b8f789c2011d3d9f9057a01802111440d57ed0c47c85&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a89348a3cfa09e4f&x-notion-source=api)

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







