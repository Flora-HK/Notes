# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X4HYXLTC%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T131258Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCmHzMucOMgluYaLF1A04sghtkGFHEU9%2FewZTnIXEPSYwIgXux7Wu0PZmBxe0taNMT2azW1APJJzFrvCznNVrp5q8kqiAQInv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLfJrlby51KKuuX1wyrcA3LhK7JfGQe8cPkmtCrfVEY5iNJvPgEv4w7vX4PzYbCCZzBYSCav42oTI1pv803QOHNeS12OJ%2FSy0VGVv2y0JWF3xARUJq9DooTl9gbvd4RFG7H4y8ZR97wG09raWZxMQYIw7qBH6uNkz7l8HmgDYb1RpW4MaKd1Z9RcGFq1OqjC4EcrihW4XJAeI0dIb1bUxgi6dhNcS7h5IwyUR7xd5uorguo%2B%2FvK1PztzWcE%2B%2FF2MiJKBzYvvw58mAKVSeQ7xrlFGM%2FwXONGgLJ0U%2F9Vus3%2Bg2qLRi9FJdoDEFGUaDbDYOoXniwCc4a43cQdNWHSiwr99S0XkR%2BNsQl1p%2FxHWfdnGzfZqVjE3J1%2FgRQbApHL8EecMBR0tYiSVZVwOrT%2Fee1sYT4W5hI%2B64%2BA6EM9Yv027k2DzWrQNSidAfEvzZrnEDOfooBtcWyrBZw5u6SA%2F%2B6hQS%2FrXl89tsXlMkZuk%2B5VxOsJb0jTmT43txj91pF3KQZatFZCEnbMUuLkxoZmsV6QaYzarZvOfYzy9yQeZIRQ8sjmPZcjYQp%2BCt%2BXiwE0mKqm7Nwd3UT5%2BMZMEW0C7hiZ7HFNEmCDByT%2BPnHBSxKvSleosiW6aLBeNeLvVx6QAkV%2BVC5bffsvdeJYIML6bitkGOqUB3hrSUigDDLCfqA8VT1V%2BjWUmQHRoaoGs93Z707%2FO2N1vfIqDtL52qBeT%2FGZ%2F00W68k2ZwEgFhU8YjyLE1xidIPS0%2Fh1lqg9EyzK9OZs%2BFX2O2oxM7sI%2Fo3e2eFKNtRyZWxvPv5VOr5p0MdfmQzfjhe5jO47dJGcl%2FHawnW4pSErbpoUItgZ5362SdB4IPK4euNBSwygJ7WZU4xnFJEU5q29eK%2BCT&X-Amz-Signature=1801801a4d45a07611f36b7700a332d62d44cc99bbe0b4e1ae0cbaf0f7bb8dcd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0a01258a63cadb1b&x-notion-source=api)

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







