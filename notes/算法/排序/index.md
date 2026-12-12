# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SVYQZXTQ%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T163451Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHgaCXVzLXdlc3QtMiJGMEQCIH7CxxBCgFmj5zbc7ot9OEafZi3BlDNkS1y2FJU5NtwvAiBz2DUgmu7dOnEylf%2FxNnfM8ms7R0Yt3YzXrfusZ3s7%2Bir%2FAwhAEAAaDDYzNzQyMzE4MzgwNSIMGiQ%2BncXY%2F3epSsQaKtwDGbARLpS3qQDVck95dqBqjgzi81gfknQ7GAyquXMTlrR5VGH7K1RlankcDwxh5%2BJgM0iigwFy7hKzTxp8hB7AJmk7lm%2BvmpvsVWSeFGfZHd7oUw2ZrHRjm0X0M4AB%2FAlABJw%2F6cbkm34qb4nr5a4kD%2BcnJHrZtA6hX7R4jDmsglPUNbtsM0ealGDBn9fGHM%2FHpmkLBvHLkkBVUfe71CjEcrLcBcYttOb%2FICYfEP%2F8aJcBqfTv7b8Y%2BI4iCKk28LXSZ%2BDBso6ah2F%2B%2BK1HeX9I%2BIN9hRubu2KUcIJ9v%2FNGGPXRmG%2F3MDVF5L0dUEqJDHqZVKUhOcFetaTaKZqADAZ%2Bh7j6g3c2%2BkuL3AzUMNvZnCrI71w7Rv61m%2FnE%2FK1EVZ9a%2FWaIFdaGGxa2t1S%2B71WS08kgfLE2NyeFMUxVON1cyUlcIVTbsMLPNZEkI5Keu1sNeeQ1k8Vk7N7PqCQYVrYYMlilYbK%2BTnbIuIsrzF5jl5ZDzzBN97thCAo2HM46%2FFGymDj920HTDVLjYYYy5TGqbS0E2srYho2t1zup0A4Idyeb6gX2dsHx8%2BN172cKMqeUv0YOvkyF%2BovJOLv6eGkKNhJe8CGGDBukxANOiyEBtlmt4fh84n2d3gcCI74w3NP12AY6pgGVEDsGXUN807ZcA%2FsKcgk5SpGHn6yVhURpoxoY2SdjgzLLkQ0%2F9NSG6zkPcSAF8hKD13bF%2Fqo%2B8rhPs6FdJ2RyJxtP0imRF5CszTU7J9tpD0ZJKIJDXc8eKYO3cEIoG9Gkj89Zf3XcmkuTN6NIN7EmyDIGnib2EcUDDT7G8rtkN7QJ0gOr8CLGxGZ9sfnxFmQZuZ%2BrNr9gHSVGVtyPqffMo5zAmLKx&X-Amz-Signature=96bc06d01576a967a922f0157ed154ec67c42eed6b2ab8e72616c807fff0119e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=994c0e2a1c74c36c&x-notion-source=api)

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







