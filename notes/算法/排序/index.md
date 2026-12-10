# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663ZPVQHI7%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T162614Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEgaCXVzLXdlc3QtMiJHMEUCIQCa2wYml%2F%2FURfoQlEQdrXXH3wKoEFJjV%2B6AmpJ%2FqRr6TwIgaZNWVS6Wg8VBnChGHBrXZ6zy2N7iNALpIrVpPV40lQ8q%2FwMIEBAAGgw2Mzc0MjMxODM4MDUiDAKnW1s1oolIlOnR9CrcA3JURYzBuQ3blH3Oj3Yb%2FzUT3pt8a84LKjCLi3dds5PBrDyxn0icfpF6qqqlTVeQuEpDZryhLsaqlJ3bWHB2GqI9VuCyuDAmKydRlYfEtshWt1RPex1B2D8lt8bHBFDPqMniFd0Cb0OF%2BZ1mo%2B9EMgftxv6mNDj1aSNKfgeuMwpWgBzR8FDppa5tBR0OQPGmGRj6mdxhMPzYobU2%2FeQQNTyPy%2Bw7PM9HxqwHbIPKJ8xdJQ3Uc3ieB37Y5ZdH2Ap3F5Lvuq9loWiD1oE61Bddhscs9JinvPFNoLlsX6qwIQgR%2FGrKoTPj73IpnNNMH%2FNklHQHVcaxzxnG7sD7Vvr1jk2SV6EbnyCdvpH7Tcb%2BjMJ84sMBNwwY09uSpev1kM1qtulV7iEIgh2NduVULS6cjGMjtG%2FdgMZcHHaNpEGKYtPGUbmuWtfbEeMp%2BSOdSDGhB%2BRyk%2FOF1kbJZR7tOEvscl0CHgcLwfl%2BBwShaNaoit5hO8sLAhK9Nnlpvi%2BZretKB2cBIH78daW2puIyNuieB7L%2F9EXstHC43bbTRHuc877s2beUMm2YPSIChutoYW3qaVu0IrT%2FQQbXG5tutUD%2FNILkuGDCMAdjbzd%2FVCpN14CwmdCpDLpeKR3yZ2%2BJMN6T69gGOqUBElzCniF8LyYooy3K8WYcqAHxa%2FqbG5nVkawbInblYs51ktLvlM8F9eABikIe0GLiRPNgRKJXaNKrVcIxgZy9Dk7aeMUT6teqfT7tzFYJQj7CAaivblWdHARQrQW%2Fw8188sRs9rMQSk5WuMzcvWm3gf4t%2B96lRarAQOzvcuvqeI4k%2Fol0aO6QOSPvFL43Z7Sgw51v2OeRES7h2nERDbeDKRnn80qc&X-Amz-Signature=7405a4651ec3d244a0fa2761c39a95f830f6c7c1d4ea926396c449385247cb27&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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







