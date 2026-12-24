# 桶排序

一般情况下都需要根据数据状况来定制 

例：

一、记数排序：

使用一个词频数组进行统计，统计“1”出现的次数，“2”出现的次数等等，到最后n位置上的数为 i 就代表有 i 个 n ，按index顺序依次输出若干个index，致使数组有序。时间复杂度为O(N)，但是当待排数组元素量很大时，实现起来很费时。（借助数组index本身的有序性实现排序）

二、桶排序

桶：一种排序时用到的队列结构容器，元素先进先出

桶排序：

1. 准备若干个桶容器，按顺序记为 0号桶，1号桶，2号桶…，n号桶
1. 针对待排序元素的个位数字，分别将元素放入对应的桶内（个位为n就放入n号桶）：然后，再依次将0-n号桶内元素依次输出到原数组中（对某一桶内元素而言，输出遵循先进先出；对各个桶之间而言，输出顺序遵循桶的序号顺序）
1. 针对上面输出后的数组元素的十位数字，分别将其让入各桶内并依次输出
1. 针对数组元素的百位数字，再分别将其放入各桶内并依次输出
1. 完成以上四步后，即可得到排好序的数组

优于记数排序，n进制就对应n个桶即可，但是也要求待排元素必须要有进制。

三、桶排序代码实现方式：

1. 先通过分析待排元素中的最大值，来确定需要进行几次出入桶。
1. 然后通过循环依次对数组进行若干次出入桶
1. 出入桶实现方法：

a. 设定两个数组 `count[]` 和 `help[]` ，针对 `arr[]` 元素的某一位数字，将某位数字 i 出现的次数依次记录在 `count[i]` 上，然后对 `count[]` 数组进行一定的操作：将0~i 位置上的值累加，并将其存在 `count[i]` 位置上，这样我们可以得到 i 位置上的值就是当前待排序数组中 `<=i` 的元素数量；

b. 我们对待排序数组 `arr[]`从右往左（可以保证让元素先进先出）依次遍历元素，其个位数字为 i ，则将 `count[i] - 1 `，得到当前数 i 完成该次入出桶后的位置，将其放在 `help[count[i] - 1]` 上；

c. 更新词频 `count[i] = count[i] - 1` 。

d. 在依次对每一个元素都进行了如上操作，保证已经遍历了 `arr[]` 之后，将 `help[]` 倒回 `arr[]` 中，进行下一位的出入桶排序

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/79b2a317-63ab-42bd-9194-d90f4e5fccd4/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XSSCMPLS%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T082152Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIB4ybTEMyjzc%2FDHzcKBc4wSfaaAEEcVs9gAfy34Wtli9AiBeTChaKJ8WoLCv3ukG41oF%2FG7Y5UgRp1jfHAUtVlqytCqOBAhVEAAaDDYzNzQyMzE4MzgwNSIMAcBcb3zH8zQ3w767KusDNgdRl6JIDm4KCjEKNQDkfHWLGceRqNuJD%2FpkkkPZTnKvrsI64B%2FrzYxMNPOQO6QscTagQS36%2Brq4khgfEKQzspBpO0bNg%2Fd50F6R4cuSli%2Blrj3wJIv0qg%2BKEDc2%2Bf1%2F%2Fnlpm%2FVyi2YXVLY6X5ehKN20xA1DQIC4zZW35eaA67rUjrzQvX9jv%2BAZxsoeqPWwqepc7LUQ51wzvt5wZTRGVhj%2BP2JHTHmt%2F%2FnJaEf5WStMaKI9xIS8tZX9b1i06dSxpNf%2BC9ZHU%2F2CkRCiRy9bWMtS1dfYpCqn3vhLQP8aWH2uRst890X5SDvdvZ1XQfQDN8Hi83XDvHWWkdN%2BCuF0K5t8ef8DPRE2QklTCMr%2BhR0nMWVGDmPDjxCqGEQDt3%2FE%2FcIRSyf94bkJgCLaYBkG6ufl3aS2vr3XWnpuUN4t%2Ff4RG%2FH2u%2FUIDoMYFGffb63Sir2meHl2CyzLzOi2scbDP6pw7%2FD2hr3sOchdqTJNOt8GKQ1VAdulpgZMTNtMQeJQbzrsS2OVrxGdSZdQ9ptKzRwRIFi%2Bpod2gBq41YwSzmWq9oFp935%2F5CTduztZp2qz209KqY%2F%2BFh3OeXyBFEZk2adF1LlgRt%2B%2B4LKY24f7eZn51moHXziM%2FDI9NUqwk2kTbFVMk7XGs9k8xYkwsbCy2QY6lwFET6Dyx0y61iraW8P9qR6tEhbT09eALlNUpQqB1sj5TtwT1XMpMRCdVQTbKmyXMb29gdjeWBeAvGicg72ny%2FSxQJ%2F6SWwGcohlwHU95raMOoB1ZxWKN%2Bsy4%2FE63Ztrr7f7Y4Q6OvOSKtG5ew67HAFXS41wx%2BNWE941%2BEv6NNAUOccF4restLqvfAmTxJFZaDc32QBU95C2&X-Amz-Signature=5168b2b37938ed51524e475ceede09146fc48d7fd77f1968d25e059a973da9c6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7e4de466d7df7772&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/9acfca21-6bff-444a-8975-bc5bd6bab6dc/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XSSCMPLS%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T082152Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIB4ybTEMyjzc%2FDHzcKBc4wSfaaAEEcVs9gAfy34Wtli9AiBeTChaKJ8WoLCv3ukG41oF%2FG7Y5UgRp1jfHAUtVlqytCqOBAhVEAAaDDYzNzQyMzE4MzgwNSIMAcBcb3zH8zQ3w767KusDNgdRl6JIDm4KCjEKNQDkfHWLGceRqNuJD%2FpkkkPZTnKvrsI64B%2FrzYxMNPOQO6QscTagQS36%2Brq4khgfEKQzspBpO0bNg%2Fd50F6R4cuSli%2Blrj3wJIv0qg%2BKEDc2%2Bf1%2F%2Fnlpm%2FVyi2YXVLY6X5ehKN20xA1DQIC4zZW35eaA67rUjrzQvX9jv%2BAZxsoeqPWwqepc7LUQ51wzvt5wZTRGVhj%2BP2JHTHmt%2F%2FnJaEf5WStMaKI9xIS8tZX9b1i06dSxpNf%2BC9ZHU%2F2CkRCiRy9bWMtS1dfYpCqn3vhLQP8aWH2uRst890X5SDvdvZ1XQfQDN8Hi83XDvHWWkdN%2BCuF0K5t8ef8DPRE2QklTCMr%2BhR0nMWVGDmPDjxCqGEQDt3%2FE%2FcIRSyf94bkJgCLaYBkG6ufl3aS2vr3XWnpuUN4t%2Ff4RG%2FH2u%2FUIDoMYFGffb63Sir2meHl2CyzLzOi2scbDP6pw7%2FD2hr3sOchdqTJNOt8GKQ1VAdulpgZMTNtMQeJQbzrsS2OVrxGdSZdQ9ptKzRwRIFi%2Bpod2gBq41YwSzmWq9oFp935%2F5CTduztZp2qz209KqY%2F%2BFh3OeXyBFEZk2adF1LlgRt%2B%2B4LKY24f7eZn51moHXziM%2FDI9NUqwk2kTbFVMk7XGs9k8xYkwsbCy2QY6lwFET6Dyx0y61iraW8P9qR6tEhbT09eALlNUpQqB1sj5TtwT1XMpMRCdVQTbKmyXMb29gdjeWBeAvGicg72ny%2FSxQJ%2F6SWwGcohlwHU95raMOoB1ZxWKN%2Bsy4%2FE63Ztrr7f7Y4Q6OvOSKtG5ew67HAFXS41wx%2BNWE941%2BEv6NNAUOccF4restLqvfAmTxJFZaDc32QBU95C2&X-Amz-Signature=71285871f97ccac9bd70cc3bf962ce42eb6e661300c64ccd0f3fb17abe8b8643&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=fe315a82f0133847&x-notion-source=api)



