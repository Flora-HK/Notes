# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QXX5AHIL%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T082330Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHcaCXVzLXdlc3QtMiJIMEYCIQCKktlfzOzsoST%2Bk9sOKigatE880pJI4R2AiK4IgTcNqQIhALWPsdZ4ML%2FBvVzdeDlZAPk0d4uxZU%2F1vim7oKlhqwdVKo4ECEAQABoMNjM3NDIzMTgzODA1IgyZoU7W4RN8WucB%2FtQq6wOXYbgMT35JqZxoGaz6%2F%2FXBTKgvfV4LA1hFUH7WvpTybmHxNsHwFGB5SV5jNFDz%2BmZMG6YpUP%2BVavDYgtQnCiprkW0Zwm5tDWOlJOpmnfjEFWBMyMaxcZsFBivGGEzUPKeUdD4CzqSYuLLD0AMr5tk28lBYxfIES7nSpzG%2BZOOCnPOEFZmZC3ocCT84wNF7hNP0BDicn6RZYD0RheUqgyGO2yxsgaav9cSzaeIIQJW1xMneP1FlaIoNsZSaxtouqL%2FUDr%2B40xEZy7TsDZppcMIha%2BK9Y%2BCBZSEkDldm0cD%2B2vFM8ZVkZMMMZM26lniw5xdLJ6HT%2BfW%2FrdJaKTKsVc9Z7dbikVkg0zDUwQtALulo8e9mGOuMjHnc9rCN5UI4ieig2%2FvDtQSY102tW4oDQ2MurfGBfDCFaMRLpUv%2FAp2U%2FMAQmMSUEezr9fhA0v7pBHZkgzfB9jKKs8gc8%2BgUI7NkFdL1YZuNM3Kr81S5AoL2ygrjOqY%2Bq86HY2cfnrAfBpzLPIDxxe0%2B5EF1%2FiEOEIFAjqV8rfxbzvdVLtGflel503fVGn0fwD0IvraYYceKd%2FA2%2FIwkMeaRHHfd3S5lqGwqu27EYZKn1DI69fGdeed1sRrPrUDSRUGQsAB8Qjo3smE3eLkCyQPjuZNSYTDo5a3ZBjqVAb3ywpkl0X6P5s1N9FwXqmLE5c4u%2B3HQ8CRG50uDrU8a4%2BEP9dFhSc0khlj0gSuQ5lA5kH9iGwq4ZkCt2p2MX0DoIY6YcMTFNdcKjz%2BFSsVgMQcxFzy%2FdcuCKCDi0YHHT9TZ88Hgv4LwxYe6BIoSZMnFhz0UtYqsOgY0p8lGVKjs3CBHbXQTOd4AkHccbpdY1Cf3Q4sX&X-Amz-Signature=27ff11cd78458c54b0de08a02c8876e32fdf4ff13ed6953671c39a3a4b11d4e2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=03225bef56662771&x-notion-source=api)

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







