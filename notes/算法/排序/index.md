# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WWUGEUTG%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T153639Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEI7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCigdD3SeFD4OSlCHQdk175EfsqAnIlr66mhQrdj9%2FzgQIgJmGguOBIeIlbCOZDM9hCAbK4YosgDFGJK%2Ba9O4LYneoq%2FwMIVhAAGgw2Mzc0MjMxODM4MDUiDC4jVxO%2BSCNAZKgjBircAz64IeBZ560D%2FrH1j48yzBm9QBU%2BJry8E1vrHF%2B7F%2BUaQZMRM4Rj5OErzWe%2BmQDf0sVSA9fFt7ET4gM0L50lPo%2BRqXuP%2FQGUlfTn%2FOhI2T9EVZ03adPkFcFpbh7tr%2FlLKFVDUcTqaXEqk41WVBUe8v33QkGP0C7yySYtwVfoJBJfvGMyH4NQ9a9z44OD%2FYgYndh95JimGj9IL6izL0I7Z%2B%2F89%2FUTxI6GZKCgDNvWGnaptUfFyMgS6DUDjy0s6S%2BdN0PRZ09xNo7savB%2FjsA96CULzsidH3GDOPrT82L7NHEvkcmVeVki%2FMpPQX6KaqUS1Gta9fPYpCupMVE0ZBO4wIaYLsjK4h8FFze5bGoA%2BMENzbkd3NO3J1RiTUhtQ5gICkKUgiqTfk62czGrJa4keoAL157kFxikc%2BAIugCW%2FxXZn3s4%2BBxJdvQgBpP%2BI73GfaTcgP5z7YbJ7VetpwUmtmWleZNO98xmdnELa4fCn8mrty2uLITMIVKFqc5YzB89utID7qkyWQwpK5AAtIKHPeCe%2FRuog%2FXZO0Z7XCvB6ZxrLvrOlWFH5T5f2aKeul56XVtufuc72baa0Iv2EZlTQf2VSM9mwrqjmj%2FBEvswOpG6Np5LaJRQ7GDSmZL%2FMPG%2F%2BtgGOqUBpBXHyhx8fhN7MKzLOMcyZb2fg282%2BMROfGcvBxlQVdKuH1hYNbbySXbeU6lLS8AtIJ0yJ3NmcCafhC61lYIgfDLPHMYREdUGfNS%2BRYI861szV63sEGeBa%2FmEVEXkzlj5BJroA%2FtvLgCoS834dF%2BUR3ft17NXGEvGw9PeNzdIJzjLM159mUm2OCwO7sDvIMDvxUiuONwuf%2B8QjN2gbsjTy7%2FFwWwC&X-Amz-Signature=80c855760e79894623834eac24f317b6abeddd55ffb5ce104276870f33e8cd2f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d901322364c28d0f&x-notion-source=api)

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







