# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZE74N3FU%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T083115Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEF4aCXVzLXdlc3QtMiJHMEUCIDQD3yEMpiI%2FVb2Zq84mqtV%2BKeMyH35Hm2SVcimZJF9wAiEA0x6TmmygYT6uPmGMn7dKI7Dag%2BiUtq1Xlxq0NXBvWOgqjgQIJxAAGgw2Mzc0MjMxODM4MDUiDHef3RwU6D20tD27hCrrA35GVZb0PNIMfdFi7hPQbEsFOOwcQm7tr%2FrxvJ32cszcNQWTeWAKD5kov8jwnIiQUfSSX5D6QnbIsNPgvPgywai2vzCRGKRXnp5Kb0X9HLoIOUMIBrqJW%2F2DS6S0oJdLXV7Hp6RkMl%2FjNrcv%2FUcjy6NaKzRCrWwhwzJJwPPZYrVp5egoSAsNgvGUPFUOk91CwPASFMAuDlVkTSUoS6GB%2FcR6W6INFuJGPkzQhuHdfL46gUMsHKkBetTK2tD15oVL%2F7Q7yTJ59eQhjedUcgYj9xK6O%2BFtvixO3eR4fU1oavnVF6cMrv%2FTfpgNdUzrJsyUY9VibDoznc7g5fi2rDmxCVyrpwqYFNGQqLKLfY74dJ1RjtBO2xEE%2FkJBg7yLxOvotZNNqYm7ucxGEiqP0KoIr8jKQXaQBiKmJZvCK28gU6plbMX%2F%2FyLpAP3c9tvtI52WvG7jU5%2BxMIQHcw1I%2BBsSuyoyFX%2FCFPA1tQhomLRgp5BTn9p5BCd4zoBFCc69Yy2TRBwtxfRcjDxiLfCkunAUyDkj19N14KFYbO8AwHg6a9xV26k%2B4Wc9iRPBeqO9vU7mzyrF4o49OZXU1A1LAiH4BVtyHJJN1m%2Bd5ELNzKq3H1zVQOztT3Oi%2BbQM%2BcX6F1mJjySIy4DT8hmN6IWqMNurqNkGOpYBSDnFtpbVtooR%2FDv%2FDkebZznMKwnbhNFwMn4ziX1l%2FZqLq7mYaBmemHmkGj2t0fKOqtalokwiHgG0mIml8ZaeMG6s45eqHb0S6ZUIq0Ms2GR8QSzrMTTH2HByTAqUGGwPbbt%2B4XElBXYIUaj3nvt0T%2FqscYbR6QINU6LlPSt0o6WBcW7Wj7b0b8grDeQzRTC8%2BWZFv8ee&X-Amz-Signature=e1321c940564c912338c323485d2773f20044b9a793498c96f64b4f43b76a311&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=871cd600e3047bd5&x-notion-source=api)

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







