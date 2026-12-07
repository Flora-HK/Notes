# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YJ42RANM%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T110159Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDDCslEiW5sCCV3SU7L89VT%2Fp5U%2FY6OqQ9eNjzJ%2BmPWAAIgbspZ9rUVep8RzllnO%2FBBEBZkLth%2BahQwZLRL3Q59qLkqiAQIw%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIuNTjjFsSfSIwVWcSrcA42XKg1FDrJViGwCyhXk4NldmmeocaP1Z8yOpkB8H%2FRwowGFl9x%2FhW2UfjsuHuHBNu2k%2FJSjWwnLACQ8gajhv%2F6BZDPxgnPakGxbzk3YURnk36C9kFbTbc81HQyHcGJQV0%2FDaT85Jx5Y58Gxc9aZuCtq9hkAlASRfNk6C8AHZXqR3L6qNAwQdIcRnYiRcrsGtM4i4eEA6aWzM4ahut15le20QOaRE3feb5XGD9d%2FlZtclqJqmn5%2BxFebI8MHqdZAROZOAzJMOeVr8GTguAzj7CxrjQ6b%2B%2BZ9uMKP5UFnx94W%2BlYNSAFElI4UhNXOyhMUGPTcQxeXxD5aHx6%2BnyQOC9B8e2UAwyPGbE%2FJ8ZlIoh9YJM%2BS4kMVueQXzj4la4056hr8PxFGVJ5QfHEIRUy01iozfNxTizNC73may7gEPViG%2BFjamaA2%2FLlUvUsiZam4lGuDmJQZhTNbudDLLwwNTltib0kgBk0Wu5TCpLBbkFDb2AF27l8%2FWtJjnvtrAFVyrIs9rnOVtjceIRPIzUPpRm26oPqZhAaeJ0TPjEb7J8SYlZjkl%2BBOcntaBWJPleaklK0KTSNEW11z1J%2FooCtC40js9Z%2FeFsFhAZHoJtCBYCRchfZGLV8E%2BDY3IT0jMKiI2tgGOqUBz7bYL5h8T0ZFiySky8TmGoST2yC4ED33cP3Em9XWEhVggwSTgYyxQlCqifSGCcR8oaBMU%2FV%2BSSzLlG%2FWDt4q3LVxhfTowmCci%2FLJt3alpCbBoRIJKaNuhL5qTQDXTtSsYHfARySJKaj%2FcPxGNMLBLMJE67yVaQPLslbHT7w1jGBr%2Fw40RrxYmd7QQfGAtKqwRWFjmlYyfVxXScrV5kh4IEDw7Zru&X-Amz-Signature=846d73dee2b9707adde86c015fb8c2e9c8a6429a3fedccf271f606ff59bae2e6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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







