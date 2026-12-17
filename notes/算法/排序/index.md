# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VILKRETF%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T080615Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDijxeP49vqPR%2FKtEBlRma6mgds6jKkL1mSbi%2BdGIHtcQIhAK76bm6psVCDJfJCFHHSu7vWlRJOSYYljMBYOFSqxiHLKogECK%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxPlpH%2BuQ5xlUBKHo8q3AMAWNr6wcJ6R3jbZloB9JHmBwEoSJJZS%2FajPDHpwpKNO4NfNLDmfj7PC2tvSj6AlFGmChEkRMx4Pl8wm3YYdzyBRCltE9bPKxindhLcX2FBFIpW0BmYyEpX1V6Y9A%2F2vbVC9jX0KK22Gm3bMVej63UAwU3c1u59dad0Giq0VRyoJXh7iCtnH3Pn9aQlrJSRK7zyQhCt1%2Bq%2B%2F7svKBR%2FywuJumoD7MeaJvGpZJ62GK7J8ayI71BZJvJbn6sD6A%2FDZLk7NHcCnQ26diK5Cl7A1k7yyu18MU7TmfT%2BG8i2XGxaCEnWtf0up3xbyK%2BoK3cG9a626arsjR1E%2BPn5vzl2WoDmtYAS%2BQAyeqNRfE3vYvq6iZjS6SlOYUQSuph70bRHLRKUSDhsxWIVIihnqL%2Btn70UGXtZGKXb97%2BypcoJHp3%2BvSq6y5Rk3buoVSguPkNtmBslyJUR655UnMOEi505HR4LHiDAjJvxEB1VcQI6wXrh1SulaAvoqEHfazZRraA79%2BGWpfi5vXwfrwu1xyy6dFkMbqfveYNjB7YHglcUt40yE9gQ43kqW2gJvf5PEMBufaVw%2F%2BufUlvsPdAJGP64Sk6SzGggmSKj%2FeZxtB40QOmVEDqTc4tjjdA58uiLUzCs9I3ZBjqkAY7i43JQ8tBYqhLLEP9T%2F8dl8D7zE0BI8A7bKVgCFWch0wUInaoL%2BsYxt6EiX9QnPNDUTkDQwB4JmzyQEGq1h46n2smpyqn0uPnnPtxS%2BPTyJe6HRJiC%2FVINKiM85VPolj1ouwQlwI%2B4eGwtw86kr%2F9EFTvFy21up6mcvPLwc9JrukYIQVUbD742I5gKBzFaAGpy6wjQTAKh2Zm%2Bd93bsheO79AZ&X-Amz-Signature=9270980d514f9da200165fe46e63216fe4d1d542db7e8f73db7571c94ec3186c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d9e2df8490b279d6&x-notion-source=api)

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







