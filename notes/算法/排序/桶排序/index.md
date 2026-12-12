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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/79b2a317-63ab-42bd-9194-d90f4e5fccd4/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664IBVV26E%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T163453Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHgaCXVzLXdlc3QtMiJGMEQCIDp002iFdMgSo12C01dv1cr6wnesffxzDEe8lWjq3NNpAiA21GW1sCKhjGthCZcC6u5sngty%2B9045rKNTLVox8XwkCr%2FAwhAEAAaDDYzNzQyMzE4MzgwNSIM%2FzuTFAI4OZv0qsnsKtwD255pHLhnfXLipkpSZZQJIR4596XmyYmr5oO%2BmlCqYcRFV6Eq8ZV%2B6TKVUlOlVzXj4ml0nJv5avaYQmszHmFvfZo%2Bib4Msc4x0yhR%2BrzKO0SPxJ6yHDdv0ANW138LzigN2%2F6eJ%2BdVmkuQpihQIQ%2BT6FUQsqBDk%2BVWMu%2F7DZpLnnIXAlkTTLLAhKS7xk%2Bn4ijc%2FPuAOngr8VbYXwLa38cNWq5x8eUsk98Mfp7a1%2Fw0gDdpGrP00BpurOOodq3bhN7JD2bVRIXBRWPLBfhl7FQ%2BwXbgJPoHojsDyNK9ClSlsUblQu5s1qkEGo3GAxzv9SmQqTgLbnX0xU%2FYXVI7Qg%2F8RenKK111bruEkWuoYBP3KYyLPkIWm5PVyZ10A3eE%2B0vnv5i7k3BbpUT6VD8iGYdc7D5237OVF%2FM2DyR%2FSY60FCJKTO3IRGDhFgqd2TmLx6neMPFX3Ffdr1r2VGJMuys7gcMYS%2BlE%2BlRad2JX7frzIH4bFPz0jgXyRTGfwUsQouxJrnGw4rBxtaYOHn8pC0O9Z%2Fn82XZ8P%2B2YMD5xpifu5r9Opna5kV2J2GJNLtvEV3e2QG2HCBHq14Fma9Dh2l1OGu6LExC%2BbFCVKbxai4grZ4DHjABz%2F7a9WDCu9vEw8NL12AY6pgGnnibRUhkxOx0KzHv%2Bcao9d9WjqO2242E4%2Bmc1ZMFbW5Z%2F5uBbv%2B3YHvrF7KgUXK%2BRk3EbF5gUA8ovuZSL9r28n2CF6Y1gemyeaYL96Gfo7GCM%2Fa4HYfo31ZybP1Hf1Za8%2FrBq4VubmaE8rWJWhNSW9DOjA8QXAR4UYd0DD%2BzL7jZMLmxkTQJVwZomwzJQzHr5rJuLk8M3XdiNtgm9qeed3fe9Prhm&X-Amz-Signature=d308bb063b0d6b6b435829a59d17a0353f64a5877cc7c552ca0021fd54eb009e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=18cf1399ae4dda64&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/9acfca21-6bff-444a-8975-bc5bd6bab6dc/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664IBVV26E%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T163453Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHgaCXVzLXdlc3QtMiJGMEQCIDp002iFdMgSo12C01dv1cr6wnesffxzDEe8lWjq3NNpAiA21GW1sCKhjGthCZcC6u5sngty%2B9045rKNTLVox8XwkCr%2FAwhAEAAaDDYzNzQyMzE4MzgwNSIM%2FzuTFAI4OZv0qsnsKtwD255pHLhnfXLipkpSZZQJIR4596XmyYmr5oO%2BmlCqYcRFV6Eq8ZV%2B6TKVUlOlVzXj4ml0nJv5avaYQmszHmFvfZo%2Bib4Msc4x0yhR%2BrzKO0SPxJ6yHDdv0ANW138LzigN2%2F6eJ%2BdVmkuQpihQIQ%2BT6FUQsqBDk%2BVWMu%2F7DZpLnnIXAlkTTLLAhKS7xk%2Bn4ijc%2FPuAOngr8VbYXwLa38cNWq5x8eUsk98Mfp7a1%2Fw0gDdpGrP00BpurOOodq3bhN7JD2bVRIXBRWPLBfhl7FQ%2BwXbgJPoHojsDyNK9ClSlsUblQu5s1qkEGo3GAxzv9SmQqTgLbnX0xU%2FYXVI7Qg%2F8RenKK111bruEkWuoYBP3KYyLPkIWm5PVyZ10A3eE%2B0vnv5i7k3BbpUT6VD8iGYdc7D5237OVF%2FM2DyR%2FSY60FCJKTO3IRGDhFgqd2TmLx6neMPFX3Ffdr1r2VGJMuys7gcMYS%2BlE%2BlRad2JX7frzIH4bFPz0jgXyRTGfwUsQouxJrnGw4rBxtaYOHn8pC0O9Z%2Fn82XZ8P%2B2YMD5xpifu5r9Opna5kV2J2GJNLtvEV3e2QG2HCBHq14Fma9Dh2l1OGu6LExC%2BbFCVKbxai4grZ4DHjABz%2F7a9WDCu9vEw8NL12AY6pgGnnibRUhkxOx0KzHv%2Bcao9d9WjqO2242E4%2Bmc1ZMFbW5Z%2F5uBbv%2B3YHvrF7KgUXK%2BRk3EbF5gUA8ovuZSL9r28n2CF6Y1gemyeaYL96Gfo7GCM%2Fa4HYfo31ZybP1Hf1Za8%2FrBq4VubmaE8rWJWhNSW9DOjA8QXAR4UYd0DD%2BzL7jZMLmxkTQJVwZomwzJQzHr5rJuLk8M3XdiNtgm9qeed3fe9Prhm&X-Amz-Signature=0a2933289f48e2c3d6d7899ececa6f8327ddad42714d76edd4ac9df5a211dbb9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f99c96fbfa359479&x-notion-source=api)



