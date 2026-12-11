# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VHW5XDMA%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T174231Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGEaCXVzLXdlc3QtMiJHMEUCIQDBFHLPgATirSctv3NS2qtn%2Bvxd6A2NNTz97q3vgOo9YgIgZA5%2BG18HElZjuWrNSJ4bf%2B566Hs6Ch9U5p4tcIHmYSUq%2FwMIKhAAGgw2Mzc0MjMxODM4MDUiDNGvRydLWWFkDzWCUCrcA5OBy8GDGS%2F3ZaBGnv6YxEEkY79AyXERrdRVsplrO3WIDWDGdmozg7mJ2TkOwYRomLesPosybMLGEogjV0S1OVhfnVohxbrklSR%2FeMTnPE2ejAzBD0ZiCb3tG8oJAQRjwQW2XrFzbVa2fLYg466P%2BNLehhFEfn5OwJXSPPNF8pqd4xQ%2BSUPNGMB3IxM2RbePssk7PsaNhTjs2Ob0nTLizsPRl2YQdfw78lMrblaMJZIUvvbxrbOW2oXOdvnJcJNq3G5FUAvb2kJ6NGAnw05Gy5dvTtvkw8%2FVB3zU1pEQqV8Sowq%2FM4fJOYzPvukTUetjdJBCFXC1%2FdMj%2Bv0ZvEmQeMxS0q%2FqT7gL6vVz4zb17NZ6E%2Bf%2FOzpfgm0r%2B84F%2FlPPUimcjOba%2Bb6cDiYVTkxiktzTlVmyjx8MAWHJWeI5bhYnCnD%2BQNUGjXeGrWFrRnO6JD5jp%2FWnz77KEFE2m7SLp9FwgDl30xhj4GlkhMLXFJgaTJeewh3yDlmIjhYtWEwtgHspSp3VLRCk5RFvLoZWiNYwdvzgcUJTV%2B4laiWsQptDjhuyEJZFw6yeJQU7%2F%2BXf06v%2F4ZGuqn4107imwhrblhlLtXmayL%2BRSKZ3mVyjJUQ%2FGTplI3EiTRqhdB3nMLjd8NgGOqUByH0UxXX0Qv9E9d2kZZ5vtuig5BM06ByEBReZMjhg11iv%2FRKBXMo1Ij%2FR1jsoYVjxRsDM5qa0U6OcH2y9ujshH%2B1qwdO48ml8PBKsnyCprSllkxHrUZXzTm4tNuBj8CfsVyz5ovdzi%2Bzwn8hWO%2FWC%2FY%2BDL39xXe7AGkKiMs6jxm%2BkH2u9vU99Zl9vIX7XF%2BSMJeqxCCSlbsrLg99gVGYu8L2ymlQA&X-Amz-Signature=b83f078594c05a47fb1449c7ce616ae9c9d76b03132357b29f61bfeae5fcac80&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=cc1cc37b0615cb7b&x-notion-source=api)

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







