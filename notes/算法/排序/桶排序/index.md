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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/79b2a317-63ab-42bd-9194-d90f4e5fccd4/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RIFVCQOZ%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T211549Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQD88y6WfoVkby5Zia8cvXjpcqiUHque32ZFtdjrscJLnQIgC4PZsPs%2BUsgvTOSm4f3QCb3arMQ7aKAygEnEU6m67V0qiAQIjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDPS9shITzCyNLGcU1yrcA%2BKw6CX5LvTbi7hxd4InwhlrXlE0HjKH8lnl3%2Fd0%2Bsq2CUeP5wkssR5LRM4azvOmaIpxIxB1Se5nxcXTq8Laz7IROKz1c8817HjCmuI4tmf4DNJkdpraE6hbSB0JOfiwy7knTPb6KdApCMEORTDYlfcKO9OccASSaMv1J0h7d4g4C%2FjC5M7%2F7luvvWlgjf3ZjNhKr9FWuPe%2FxpEGDMNZjWy89v4vazpfwBe7exrHX98t9Dj4k6nJZK8ByxUzUZ01265r8LzDQmFc6EAg5dlUFCk3gUQyx1Lc2H9IKRuVE0CHEdjssps0ohOa1Bwm%2FmKCKwV%2BHK8wxwVz4fDSoZ0y%2BlvxjVjnC5RWe%2FLY%2FxeuoqRLnhvGXyhFwcH%2FgWTsqRrYITKn5rEvwrM9xavvd7AIZa3MV%2FwMWQEL0BwhiNEeEPeu8rv7lDeiVV%2B3gKmUHEUI%2Fk8rqOm32lMvJMrEA0C5NXZswFTBZDq6pnMDUqcEvop9l%2FHTp8k9n28I6ccfwtNUO6ubI9fUh060uxQlXmgnjrSEp7%2Fc8HabaePE%2BihMDeOGVUZNC6kkyldi7HGx7SIXjWW2Es8OvlLy2BsNLqxrM0IXCrO76iS%2BNdo1Vf0Mr1K%2F%2FalfKZMLprAV2Cz7MOrZhtkGOqUBrhfxaGq0QlHmThQOk6S3wzeQBhRslP20wz%2BQaULos9K1yLXJHTx2gqKdKxGjtPO0GMY0xRVgVM9dlZ5aFbLb2Twjn3ie6AeaUy4eFJn3ZADkq%2BBL3Pa%2B2x17xDbSH5GmxBLp0QA%2FxO7CGLbw%2FFEFZ1%2BY6I8IflufxSEHT19X0OPT7TaZ0ZUnci%2FPU4nEXxNtiSyJilrAHKPLdmf0LNwpLZa5spg0&X-Amz-Signature=fe1efc5ffb49d5780c9106dcd96711b8c6f7033655321752c0a2dfb02b91b665&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a32765039c97e5a4&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/9acfca21-6bff-444a-8975-bc5bd6bab6dc/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RIFVCQOZ%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T211549Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQD88y6WfoVkby5Zia8cvXjpcqiUHque32ZFtdjrscJLnQIgC4PZsPs%2BUsgvTOSm4f3QCb3arMQ7aKAygEnEU6m67V0qiAQIjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDPS9shITzCyNLGcU1yrcA%2BKw6CX5LvTbi7hxd4InwhlrXlE0HjKH8lnl3%2Fd0%2Bsq2CUeP5wkssR5LRM4azvOmaIpxIxB1Se5nxcXTq8Laz7IROKz1c8817HjCmuI4tmf4DNJkdpraE6hbSB0JOfiwy7knTPb6KdApCMEORTDYlfcKO9OccASSaMv1J0h7d4g4C%2FjC5M7%2F7luvvWlgjf3ZjNhKr9FWuPe%2FxpEGDMNZjWy89v4vazpfwBe7exrHX98t9Dj4k6nJZK8ByxUzUZ01265r8LzDQmFc6EAg5dlUFCk3gUQyx1Lc2H9IKRuVE0CHEdjssps0ohOa1Bwm%2FmKCKwV%2BHK8wxwVz4fDSoZ0y%2BlvxjVjnC5RWe%2FLY%2FxeuoqRLnhvGXyhFwcH%2FgWTsqRrYITKn5rEvwrM9xavvd7AIZa3MV%2FwMWQEL0BwhiNEeEPeu8rv7lDeiVV%2B3gKmUHEUI%2Fk8rqOm32lMvJMrEA0C5NXZswFTBZDq6pnMDUqcEvop9l%2FHTp8k9n28I6ccfwtNUO6ubI9fUh060uxQlXmgnjrSEp7%2Fc8HabaePE%2BihMDeOGVUZNC6kkyldi7HGx7SIXjWW2Es8OvlLy2BsNLqxrM0IXCrO76iS%2BNdo1Vf0Mr1K%2F%2FalfKZMLprAV2Cz7MOrZhtkGOqUBrhfxaGq0QlHmThQOk6S3wzeQBhRslP20wz%2BQaULos9K1yLXJHTx2gqKdKxGjtPO0GMY0xRVgVM9dlZ5aFbLb2Twjn3ie6AeaUy4eFJn3ZADkq%2BBL3Pa%2B2x17xDbSH5GmxBLp0QA%2FxO7CGLbw%2FFEFZ1%2BY6I8IflufxSEHT19X0OPT7TaZ0ZUnci%2FPU4nEXxNtiSyJilrAHKPLdmf0LNwpLZa5spg0&X-Amz-Signature=376776f53d4c5476c29d553d53fc8f9dabd661124f6dda431103dcc5e778b028&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6ffb2d82cf9735bc&x-notion-source=api)



