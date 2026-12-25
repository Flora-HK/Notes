# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UWLQDV5U%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T083848Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICEVquLDGcUFVQvCtC%2B2wX9qiWncwPGteJCqJ59jaNDGAiBt3ZAc3LJBUwkP8QJiDXANrYzabxKVHU01ChX2WyrxqiqOBAhuEAAaDDYzNzQyMzE4MzgwNSIMEBrkxGyAYWv8TCaSKusDKFJ471IFkR16pXarUB0fCpaKiumKPlvpJmso9uR8Q4FCePDTGVO9PxJ9Pf5UdqA2gjs8y0WBcpE5CRZHfRFHaUl0worPPuB%2FG%2BnCGj1jEqpljCfUmP%2FLI5CTE5Tm933j1hXqEaQ%2FlDyfk9bBQtEOUM7yUc6913z7L2QcAP%2FpzN3KuWoDF7DIgYsGtmIyuPRI1d4pbdaumkfrDVomvmo4IZegH5snAhC52ql23AcUtozcbX5R2vqEWfiT48OrPpi3hDnWIWgXOpXtLkz0cHfNj98as2DCPTZA%2F5TJkSNs6myKcDnwIyHyWiKAH2xPm0uAODd2vWOVj7UUnfv9V3RXtY3tboB8BH9SWHg515%2BWB2uF%2FNQs18blGfRHvC7TVMXiWi18JOV8QAtwJhQ%2Bhy2ZlEqDmpEt7uY9WFMajXFgU8UVZQTyQH97hnJYSWywWyVLgzU9u0yNhdu8t%2FBOeQjIOJqDiGLtN1I7udlbrKPTwA3xlw5Z1sOUrHCwE6xsNH%2BSd%2Bbbct0yXjuDj96LwkT4yoqlEwQ69ntUL1oKIEVZCkg4p8k9B556Hs14lBm%2B3LKnWM6znhkAUGZM6ws7LsqmlzdwXACrw2OakZ%2BN6if9%2FkqC6C%2FHbqMmHFIXCVN3Q2hdVbOtuB1mfMyYYKgwuOy32QY6lwEEwNulTjPknegZ7%2F34wjPgaQyAj2EeewVv4R%2FrxMWMpqY0p9yZtJJCG4%2BC3kxRgT7hbqE5FfLQw9RLiXvNvVlgb5ctN2v2ERGabHsTVvyRRUMVFn48phLUMupKqjhckC85BdKv2dIoNpDul50JY0X0jLMnd80l7VSJMKkFRXvhcqhHVSuZCocxGdM8uenk0oXkrBBdDPCc&X-Amz-Signature=18b20c3de8123f6b622dd874388b921cb617eb2892790907d91012674754cd5a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ede04c88b98dc806&x-notion-source=api)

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







