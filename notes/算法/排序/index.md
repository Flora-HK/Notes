# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WIEQR64A%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T081713Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQC2eC%2BdsoF%2FzA7aF1rJcuz7FM0ITr9xlT10fcmERwZ5fgIgHP1YyV%2B5z3Osi2X8Bk%2B0wgweXk%2BxkhKtvAwKGEthVHYqlwQIm%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDGQyLnG%2BA9CiXQPjqSrrAwHWeaMQPmRsyI4LOJqodq%2F5ThpSqKrX42RbS8fxn0rD6%2B0hCOTjYba9b7%2BkiVWIiF03b1xIEH9zrHrjkKDysEFJOxMqEMIM%2F3TuNakx9EqML5QggZfZDWyeDG0u9m5bcTcEPvT2P9uLLyaWZeNE0DXqoH%2FVZArKpKXHDcJVd9SX0rlNXve4bY06%2BEEw29kHnUsIhuhWY1Bt3S0DUScwWNczrY0AWyo6tcYoszQoB13MACN4Q1VerpszTxHfIQj%2F3ouxghC5XsauoOtGzrVlUYR0DgLnHfKL2JUeHDrLAKNxCxKO%2Fp83JxUsSw1NjFQsGYcQPuQisIlgrJMldhCrEOB%2BxlhTerqY7jInuFVFUxCHlZmofE80FYm3MAnUrJxxN3qwMYYFE5561pHAbYpyJpzZMTP0ofNHI0Yk4ZTryjYZ8jEHNnSdyjDLY42sPBvaAdo6R%2BmTi4ACa0Tq8TA2s5sYwGY0cx5zSBA5Hr5ZcsTlUMYWhMOYC4iK8rJxw0R09V2WdGvL1685A3bJwaY4LUbiGX65XZNEZwYygttWwrH9VVD37KZYU875XAXyuDKeiEnU6lqDIDlWbNGoBUI5VxxW24nfmvPRrzLfcEwKHHax73q0EQlE6PMYi6VgHqPdw5%2B88SPB9tSnIW0LMNz6wdkGOpYBNWgQww%2B%2Fa9viDj0c6UBX3SyvxlFzvz0QBcMj2xxs0%2BDvnc5nVHNNJr%2FmqHCIuzsvulnzBIBuGZ%2FyIBMX%2FhtH%2FPbqcaTVHwDA5zd1U2gY%2FOrhv6m%2Bn%2BDRHrSpfyLT%2F2ekwJwkY7AcXro6FDsxERpOeuo8hYy3u2HxWBZ7E8qnx%2BxBofuphVJLIn1HMzQ4L90clidhmvGL&X-Amz-Signature=0ff554be859e45c6b697edad2218744ecfce3ae77beaaa71f5da49c2fb31d0da&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1eae43afdf1eca10&x-notion-source=api)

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







