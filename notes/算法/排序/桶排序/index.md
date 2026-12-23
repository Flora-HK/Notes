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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/79b2a317-63ab-42bd-9194-d90f4e5fccd4/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W43QFLUX%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T082331Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHcaCXVzLXdlc3QtMiJIMEYCIQD%2BN%2BQsHWhaTsgGRF3Nyqh%2BObbDIs%2FioxNgOUWaTd0vmQIhAPnQDI3ckKxvixWfsfBmY7bf5e9ov1spEXGENrZXuVheKo4ECEAQABoMNjM3NDIzMTgzODA1IgxJb%2BDPL%2F0JJP9N3D0q6wOuLK93xrhLunAOGiZVx4JxziuUn1ceNUvf%2FmEsRYLGATobcYK83y1aFaOVzrZZWSOPC40XyeUZeEl%2BwhbtA5OrEbQ3MtUmiyVory2ZiOXgNva3CboiwjwD%2B7i83PRR7A1xHizjrDEd8ATf4ZB2%2FN9Ij6xJBGUPywPbKiOKG%2F61lF9QHxNQrIxIacKpu2yIZO5xNSwaFtBimqTHP%2FQCtavdxCEK5%2FgOBLz0bmRq1Qh55Ubq1OJwUh4Nu8YN4Ph43%2BRnJbzYibiOsmJmCMDlU%2Fhw8QXoid6k2R4aWMYrRywOfDvv%2Btoa%2F7SpKW64m2kPLSRvnNBuqVFLmg1t1Mc0T8UpkQS9BmubtnViEZ52ZlCftAbeHRukj%2F78Zwv6K7945BMFw60w%2FJytMwHFCjlTPDJQsba%2Fu7hFsdaMfS4XhPU5b33vi7RD2GXjQUnOr3t0jCKQXXT%2BminF%2Fp29chRQsU2uTe15fsB9DcRVFOgXF0r123TvM5%2FEb9eqXEto9s%2F1M1r0aVptQI9FMbqp7DdLxHgI2yR40q%2Bn5V0Q327r%2FJpqXBesOWOAvSi6iY3ts2k%2BZOo3SqRuyLi6WztJjMW6CR%2FrdePuEGPcGMXr5AEJ59l2raozmVRX0vxR3axGAl5%2B5LbIImQdj1RN97IpsDCm5K3ZBjqVAVU5GtqvsotOCJSC7pJEQW%2Bd6egwN4Yu%2Boc44eJFLeQWadXi3VTZY9j2lByEOcL5FXwfGPssSIOXq1attWvyFVauddyWhv8bEz7fdks4sH3t1LRH3AtRRuMpzG1mERDF3nCJ53l48QQruVWVRAgFyQxEvT1rXJREDNaYSgkFsxTdhh9WfLDQIl4Brv1eLQL8toJ5W7Qx&X-Amz-Signature=d20fa7312a95686b8123008b9379e2735d6ac7099b32ef1a4366e565f25a38a7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d3f1b7fa2919fbda&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/9acfca21-6bff-444a-8975-bc5bd6bab6dc/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W43QFLUX%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T082331Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHcaCXVzLXdlc3QtMiJIMEYCIQD%2BN%2BQsHWhaTsgGRF3Nyqh%2BObbDIs%2FioxNgOUWaTd0vmQIhAPnQDI3ckKxvixWfsfBmY7bf5e9ov1spEXGENrZXuVheKo4ECEAQABoMNjM3NDIzMTgzODA1IgxJb%2BDPL%2F0JJP9N3D0q6wOuLK93xrhLunAOGiZVx4JxziuUn1ceNUvf%2FmEsRYLGATobcYK83y1aFaOVzrZZWSOPC40XyeUZeEl%2BwhbtA5OrEbQ3MtUmiyVory2ZiOXgNva3CboiwjwD%2B7i83PRR7A1xHizjrDEd8ATf4ZB2%2FN9Ij6xJBGUPywPbKiOKG%2F61lF9QHxNQrIxIacKpu2yIZO5xNSwaFtBimqTHP%2FQCtavdxCEK5%2FgOBLz0bmRq1Qh55Ubq1OJwUh4Nu8YN4Ph43%2BRnJbzYibiOsmJmCMDlU%2Fhw8QXoid6k2R4aWMYrRywOfDvv%2Btoa%2F7SpKW64m2kPLSRvnNBuqVFLmg1t1Mc0T8UpkQS9BmubtnViEZ52ZlCftAbeHRukj%2F78Zwv6K7945BMFw60w%2FJytMwHFCjlTPDJQsba%2Fu7hFsdaMfS4XhPU5b33vi7RD2GXjQUnOr3t0jCKQXXT%2BminF%2Fp29chRQsU2uTe15fsB9DcRVFOgXF0r123TvM5%2FEb9eqXEto9s%2F1M1r0aVptQI9FMbqp7DdLxHgI2yR40q%2Bn5V0Q327r%2FJpqXBesOWOAvSi6iY3ts2k%2BZOo3SqRuyLi6WztJjMW6CR%2FrdePuEGPcGMXr5AEJ59l2raozmVRX0vxR3axGAl5%2B5LbIImQdj1RN97IpsDCm5K3ZBjqVAVU5GtqvsotOCJSC7pJEQW%2Bd6egwN4Yu%2Boc44eJFLeQWadXi3VTZY9j2lByEOcL5FXwfGPssSIOXq1attWvyFVauddyWhv8bEz7fdks4sH3t1LRH3AtRRuMpzG1mERDF3nCJ53l48QQruVWVRAgFyQxEvT1rXJREDNaYSgkFsxTdhh9WfLDQIl4Brv1eLQL8toJ5W7Qx&X-Amz-Signature=991eaf84d040b3df3ff414f5ee790d6456b84c9bc96d2dec8897ca057b7bcc1e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e08375d25bc940dc&x-notion-source=api)



