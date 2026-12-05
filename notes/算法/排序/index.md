# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665F5V6KY7%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T101626Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCofzfivbbjnaWKKrXeBRCH%2Fp7ecQAc6P4BySKZyHJYEgIgYk3V7TODZL2Lx9fLIfnVicdhJTQNlIhudWABrdLleHEqiAQIkf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMjb8MJ5XiZWgyJMfSrcA63ZBy%2Ffn6mBl81omW9wKRNyDcTevzeQNWNOUVlglWJx%2BYf7vA%2F5F6mvzYW%2F%2FPPycJZlCrIX2sXdi4vm9eG%2BFw%2BC6STFe1QTY4cQTcMb2bLRFBBoKBAzkoMSTq%2FKhzL8NNTfyUziRY2hwVkL5YKkFE6of3dwNaqz6C33mOwaLH9DnrweuCsvf0n5uDtvPNef76yFQ39H6IZpPORCrdT3p86ClHznxHExVhj7DwtreuCuYfntPzV8xT61PoNNR2JeWIdzq%2Fcxq0GotMi3R6SAXPNzLoxTmCLcshsH66471226tef0Y8fl3f20gIWzgwSgEC85unmI%2FC%2BJtYkHca3rRMzb0pJJ5cvk0dPdEzsDPcc2Dz7zfqmjpIEYSjaa4RS7RyhjPRwpXgcWXGYkB9SEhx3nYPqzaHWFi1xS8z4vW%2BXy%2BuZnrPbjV%2FXCYX2qWQWpbTkDRRXwN7uTW%2BIrTXiGkgFijYoHPpa7seggv12DG2PBDBfyyQbA9muY3rRA5IGKnmfMfK6Tp8KPbFA28b9K44bI3hWN1%2FXNW2j9uVXqQsW2mENzu6zy%2FKQnjNQvEzavZnkYtn1dxMKec7a2Eq%2B9Jh%2Fz22LEaJnXgeZOqMWBI2G93spF%2BONNMcd5JDeGMOmaz9gGOqUBMdWdgySJvjRBybPqiDzbTWIx%2BPIF4zC%2Bd%2FKnaViOj%2FuYeCy88kr%2BTquy7hloMRZMyojH8xU22T4Ot%2B%2Bo3n5iNuEiJ207G9kqHhuTA1VGbMqbF1S1AODyTITrB8kVWamSaTdLnb2w0urKKIhVTHMpZAjEamAbLiwn5h4awj%2FBDpw%2BKWGEoTygKgvEsLE0cN3bKyGiHNyBM6rL47dtQNBXoTNbwZhH&X-Amz-Signature=24a5a2837a29d20d352bf7fe64c620c6565e0039bc241880f58b4217cce1cfe0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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







