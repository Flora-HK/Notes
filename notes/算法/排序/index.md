# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RLPTBSHW%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T125201Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBMaCXVzLXdlc3QtMiJGMEQCIHy9gv5H0Vr4w1Gig%2FeJ94fsy4FGQN9dBwfw1etIzYAhAiBARI6auiRXO1uceJQF%2FT9syB%2FEBGHvyHvjRvqihnIuniqIBAjc%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM%2F5r42dV60MmYaJoaKtwDYwl9T3ybUKw%2BVIRBBZRO8K7mYFpDG5dyDqs3b9BApAZKwZPam1Icrs47u17nMDq4qXgKT5uPyGi8w8CPNIr392P0%2FBVd7gbS3yAmTRZlg4eVNXJtUDaJ8W%2BWfts8d5A2m5LJevlFq3wOHHpbuGLnnU9WZdB8KLjUf3YqQas%2F3a1fHu0FqemwJj3IfFdg1RkYfMTkNc0Oz7G6laClNfE1GTKKesjfLLqRG34tOdMrxCg9eSqjW4twIRGZ3qNWKT9fu5uSeUs2YpLE%2B2TDPKyUgPgSIJl94RGr4MU89oLBye3kH6441woOgcgVFOa25qBaB58D8cw3IOIJitJcKyYLB7f1KTItGxKAhrh0H8D7oGKCsAO3JNYB0mJDQmOYV0kiVLuXM4mFov5i4176DdbbuDOfkZ13vICB0NzzSm4VNmw3F3L1eIU7IZGDOWi6sCEjPfvQCimodfELhLrtA2wPsLqHwU%2BDung%2FayAZhqjvJ7x52pRqzOunu1KPBZ2prvZUB%2F3ZUOlQjAMK2ojxU5dhxjfmHsfqxmhEvj8BZ9r08mC7DtCtFj%2B3tMJ%2BzLlMM2PEO%2B%2BVQY%2FB0VWnDkqfnidDKEymU5o8ExYDl8j4BtGGB506OLSBn2GtVmx97o0w28zf2AY6pgEN0niyX8cpVTTRfQm1wn7vhdr5O5qjksdiYq0KFsD3W6%2F2GMU34Zm8Q2hzKBMgdavmTkrMIAVtQ%2FR%2BYjNOAiMLMCCmVHjdiEAF00tWFPbAZoo%2FZl0ktfMyWsMoke1%2FFIzOScvONf4VFwIvCfg%2F5BgIuw9xq1klFp7Q9LkV%2Bw8Eo%2Bgf85qf59%2BebU93wln%2Bjfddb1%2FXJfj%2FukLy8VvXd%2BkOigMAZ1fb&X-Amz-Signature=f1785beca6cca03620cc0f1f0cad7e11ec2d0e16ec7291118acaed9ab6ebcea2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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







