# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663264FPYN%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T092456Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQD0alSyGsBfHBgMseJT2uFLS6wKoj7EQJCsRuGKWQxSgQIgWHqFa%2FcDOCowPA6VHQEeHo984MZ5WbbMQnVCYoGBUVwqlwQIuP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDO3d3m9Pe5sgZkKZsSrrA6XqNMjEhVZ%2F2fPDh7r86CJvatWXFN2f9T8EwyynfW5G4QqcGALJ95y099PHBotP7WxPiLvJh8Wv%2F3BbZiRx5aIylVzhOgMaXwzzK2OwawQn2zQQh3T5vz2RviUJCRmtqr27V5uNrL0AJQxyLgoujyKhDg440XkKfCKvP4Y4VzTKX%2BuVkIi31Wwu86SFebf1E2fC5R0Nlh6Hsw7s8pG4n1VRBlDPxjwwmuuntXc5bat8btxLENCjKrdxwZsutxzATL5mSF7NjdAryj52uLVl9mfgHtWwXOc8L06i5xgyQEURK%2FIWssp6tiG7xiNn1dWVQy8HFvusPndna1uQU7wzk3tDkg4GuQGphXMj1%2F8mneH8Sg%2Fw6ypuhEQuMbToA9zsQL1w%2B5nW4fudIxt9kcXtDkMklWTFvjH7c3DY8eVtLSnt294VXNM%2FqcgPxF43qHb9qM7AqERladqQLx6jxTztyAPj5LS3Oj9qpox0SG3OvD%2FE%2BSELdEW4BWHRNccVhGHwlO%2F%2Bv8F2Dn%2BqPveMFJXJ7loHpwjjxwPBxKhmSajb1Hmy3%2FdplwblcwqKU5rtbyvaOgyz3FA1pqLAtl2do2mGfwlS%2FJoJvfovuG9gB8yAfx7%2FZm1VKRvQthi9IBZu4sl7elUWz%2FZvUfs6%2B4VdMNegyNkGOpYBM%2FpWeEP248yJ0cC6eMru5ZOlFLunXbFQqiINR%2FYmG%2BmJXkLsEqUp62ST49it5%2Ff5b%2Fs0dFG7WLAQ9nRXu7EjPn0vFdey9hxwnsZMoqX6VerxexALWnLlrsMPbpNTrmBAfjgM7RA3t1bUPi1lF%2BPPTWBkVpBofg2f8C1ThfBg6LiAtYAGF1s3YsqT3R3vJkGuFnTTLhQk&X-Amz-Signature=2fee7d443aa94b7578717869e69e05271fe378323085c14262cabb24784abf6b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9343e7893bb3ccc8&x-notion-source=api)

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







