# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667KZQBW3O%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T081348Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEL3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDEbSOoiePjWtEYQY1wRbl9RXQXwz6Po0KZ4O0%2FNj%2BbvgIhAO7db9VqMiA7pkRpJEGKY2EG5h5KYyAjMqsPSrQosNF3KpcECIX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igwhuq4bJ9NOJLvksb0q6wMyaQCIKPP6%2FJYl3G8r78ucC5TGKUegB3Rz5iB1XbGuOc%2BJKrLROZ%2BIVlJNXOVcApGPbQKAaQ87jSFjmjFQb%2FUSTk%2BLv59StgsFErBm2rH0H3vC4C5TOHVmKv6470kEVFcBl3m6fwu8YHxNSDpT6wX6M8Na7uKflXDg9ack0RJWZP4yIw4vRN0lg4JFa33ov2t4u3jpZISTNJVkEvIziUz%2Bt5timDgbgyNa%2FCYTSQo4kLYTN0MWVV6Ux0FfLHHHGqcazFbhFSZbcUv9wpDarcwzdfr2gH2tQtswGzggYbU7rg97L%2Fmwr6MLaZ288QclkHDsX0KFq1iJr4OrurxFUVhtompvQoMSqbOatKKlTKbq9F%2BZcuprK3OzmJAMd%2Bof9SwyMxB6ee8%2FeFm0rGMGhNIldoUSwijSnlq47Tr33CjklPws8sRsKPn%2FHEO9GvTsuPGF5BpGFhUXyuvMkVyVzhrMu187ROhka%2FXEPP51kARPlRdVLKxCtJB%2FJ1c5BxM9F4E%2FZdEIrCVosMe%2BN0Yak1cY7aB3%2BiH9ZTyAfBSEvvOgmM%2F%2Bv2CtLP0FApSrgDOM9NkcyPdJoY262sCfcvYNPmzg5T4he54ybbiFn53wnmSMx5P6R7IyWP5KtVMkf7p138kADeUNOyHo77xjWjDYgb3ZBjqVAUjb%2FW7pGv%2FxNfQS8KHXbo9zm%2FrDyglaYLgUQnx2mlBt0v2Xodl6yZFHdWVvq1yUv4epH%2BdAPc6XAr4o7ccquDJfWY5sGwkvteKGTQku7sx%2FAw9At80KwZ%2BxJJ1QWQopBQd2GMwuHIrSXTaTUOb99V9wSSpVsf8sj4p05Jp%2FXcFtT%2B9TWGFONiugjTT2nmqhryqjL8T9&X-Amz-Signature=f8718439d8bcc7fa10a75571b36601c3d4bd34e9ad529b56236b4679c59b499d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=99dbfe98af03f4a3&x-notion-source=api)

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







