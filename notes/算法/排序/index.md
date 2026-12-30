# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ULBKZI7L%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T090026Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEB4aCXVzLXdlc3QtMiJHMEUCIDdl38Y39njk9H9%2FZhVltrTNRlMpccciWagzkxb0pxn5AiEA0CnFB5GD%2FKgWfxwwbPYzpuix%2Fo1nfxazX%2Bb7y2zL%2FtAqlwQI5%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIZcBHKstTXLnOaatirrAw4Gd5whQSHbOeSiO4%2FeHLoBdmuBtz%2BhfAHdgNt3CPsRdkySYLEQClreGZQbDiKbe%2B2MqMS10IgxFzXqos7YcB9ikFelF30vUtu6KU28PhoLNta%2BtOQQpJH1wWTfBuH9Uu0NNHTLcWVyvnkgW7tVFtOC%2FQkCV8T8tucwEJYbgTZ3ky7xdhhwEhCD9HppRCvb9XzJzXHx2kBwQ%2Fyh6gnhIlTfeBfpVh0S%2BctMevJORT7I%2BgcoGEKh4Kzev6MLKcBuKGYOtOzoNpxZ%2F1TolErZMqWp1ObPw%2FJXbCNHTEwNBoxwCJXV40asLfY%2BpoI475F3wCdegvCQsjzBm8UMu7HXuVx705PRMIttFRJEUQLX4O%2FVXNVYYlJ9FKcqMal1ZJ9qv65VnvdO6agYkgYoCRRVMXO4rUQqSqm19G3vkIurU%2BBbUiz%2Bw98hPJ3qVIn0Jn9HS9%2B8bl8AI%2Boq4W602qF4cx9%2Bo8bGh1aG6DrfKfvIzsqzYN5wwtj%2FgZ1KV7UbLI70btBeY34eCbbbFIYXXsfMogkFECC9frMtrrZaavshpaEzrCRaumBVL9asb1T%2FkI6qPbY%2BPNBhfkPv4USYaUbsjiPI4dCQMPl7Mh2SlKA9hZx%2Fr6FF61ziCPYcd0jbJahZ24bS0nS0SSUBO9NWMM6%2F0tkGOpYB4xczdSTUtGZsa5z3uuh2Ohdr9oMCA82TW0GkZpYW2SvOyPo0hsH2RQ47S9gIXS1uQ2leRTJFOa8fOQIcfQUPIljkdOkOB9oTjHIoyjY%2BxC3ZG7vKAPRQfzv632IIohPjvG38FQ06%2F73eVLa7n5O23i4xjGO9WhqACmKJltqEnoiLJ2Vle8aoBxNCfMr%2BFlmxhJPRppMt&X-Amz-Signature=f101e9c3f3c076a7cca688e106279639f9fb2496f1199153aa7814bb89db93e1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=35fb409f5f49f232&x-notion-source=api)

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







