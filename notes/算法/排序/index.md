# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664ZW4MZFP%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T142023Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC4aCXVzLXdlc3QtMiJIMEYCIQCpanMhb9JeqA%2BFq1z4e%2BGrrJD4qKf1wkD03Rg4KQrPYQIhANn%2BoJL%2F6PiL9JvaMWS7AWmdPi0BurDUQYqbCMhnSb%2BJKogECPb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igw91PbWpcjWbaimnf0q3ANhtlAH%2B%2B7%2FZtRe4rhXueYDQMueqSyu4ddDjgbYFobuTJD5aIDqfvGDGM8%2BoNxxLPa23EdYvwJ8wSJ2x9F6bsDOEZbqN2GjXJi%2BGfaKpCA%2F6NR7gFKiT3KFA403BiHCB6z5w%2F0VU5yE4UksOZffHB1q3ltdoFPkGcweGAKiBXlN36XPC1KqDKLTiFYj%2FZytU%2B%2Bh9Oba1hcZBJaOPI7j6SdDn9MSSb4MTpZqqVf%2FQyv4Jfwq%2BIpSjimGFma3ujJNpvrAzov57vVzIRq%2BUhsocYH1RieP9%2B3CgWLiXyFxQMH5rTT1VMEHd1lKqcy7%2Bf26DPh6Y3wKW4m%2FtyzGiQP%2B48ZKBu3BQrmHl3tV9zC8Pt6q1u51LBKhSi%2BL1Vko%2FLJmIoGO0i5AocirED%2BlU%2BisBBPBQzXXZu5ueSv7rOdOwBNpMjOPeI8BDkzelF2Etkbe7HCQ7ocTga%2BeZr3Y2DKKMpzAsIw7NQXTstWPrLGR%2FNR0n9svK2e3o9bn78VWcUVHol6GF5lwdJOnHGfUQHC9vZFaEvZNmlzpjOu11M4egevy5emDY2sjOyIl1k3elXwfQBszk1JPmGCO%2F7hnV2icjVzus%2FHV507uv1eqQHoFees0nAayaLvzqz2QWJJc9zCTteXYBjqkAU4btsYkjwrQOJKaifDc6TdSWEnPK5qIApQ3tY%2F9i7NQcmE6Am4sMek8B7thgkKcB9Pepr6SGcM32rYvDkd3uWdMwvex2LdSlhxf64%2BfIwyI%2F%2Boa9373yEeGa9qzZbviPCYRwKr3W04RKRUo9p%2BUonVRxKHDJJ3ycR3iqSJeHjdlDy8rOGvtJ%2BAuaGhqmfRT4csbt7ivmiQwPi32qb%2B0HQnngBqd&X-Amz-Signature=508097832af94b113a3bcc0de4728e70fa3e458f08b0510d176cf9341f07fc9e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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







