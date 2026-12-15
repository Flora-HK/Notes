# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663ASWV2HA%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T211548Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIBbMfs%2FGNaOff2QkoPIZWr1DkNq47%2BfEX4hT2kBUSkGlAiA6M0uJIKrxzLIXQjUr28dQ354NPx092C%2BSpfviruLFlyqIBAiO%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMhJV2ATP%2BdLiAd8pGKtwD6zIkc%2F8KX4M%2Fv3HW9Ynx3WkG%2BPWmH0GQZL40IO9S2FwSLVYukV3gtErWtAYU2cDia%2BwtkGvov11qMxbdtVDKHP5WznnS3e%2FEQJZO6neYoIWv5BpQMp7T%2FLvyWelX2U5WLtYogO%2BSeTH%2BytAAAT2wSczkrPdKpkdvu5UZSHV2FHPPVOtEy3%2Bhi%2FeJlYWo6cTVQg%2FZsAIBy8PTqSMl%2FJm8nUIxuH4CsfZkjDU1yA2Lb1poIIYKkEub3SNzEg6sOG22C8sGsg2qCF7PDBYfGQTfjXdVDR0s4hG5LzGOR%2B9cFC%2BjhlNR7Ntgd9KxoRAmfVguv4VIkPyKWlNjcP4YU2tKxm2hCo0TNnyXx1M1zVE8E2ot2SKRdyr0UYKAHNoiKE9SjCejJiIWG481iHjU%2Fizsr34jHbmLw4%2B%2FiiL2FfNjwMukylLK%2BEyK8CaYZeIaTzvbTuHOe3OjOkZT1zt%2FhZ0YC2jBaB7WJjY8thOkDPF%2Fj5StWZIDINGTwXtSEC176woO8UvtZoAMG5yqBD1oU8mbbaM7BEPZTUJV7JVG5GsIcqtSz0p%2Bc6cybAjefjaYZFMHB8DWEA5C6H6S%2B6hFHBlGEqM59s0qhsSahoukIOkmSr5FzfuzTIxWB80x8oUw2NiG2QY6pgHtZ0vYbJme4SK9AB2m9NhDIyr0NRgWVzBTuyt3GT9NIB2cldObebrtBQ5FgIhZJhyVr2beNoRI5PcU5ciBWoFqQGotQ0p1Jb1ylBoFXWRp8C4HKfYAEJJb39BNdGwWdzL70UJs1%2B1CkMb9qH2eq0M7nZE%2FrJEJEIgZdtaEBcRhfuTXVTn9C2MDBkL%2Ftq5cSaF4Eoihwzvqy%2FtjZtI11eJk35TWN1f6&X-Amz-Signature=94dd331d35b9137365e617592ac893add71c8865ac56876ca5af89eecf365032&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=715c6dcf7643e051&x-notion-source=api)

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







