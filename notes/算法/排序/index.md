# 排序

快速排序常数项低，速度快优先级最大，无稳定性，空间复杂度高，归并稳定性空间复杂度高，堆排空间多时间快，空间使用率低。

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/a5640f5b-e3fa-4e96-893c-684bf0fa27a3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YNGGJPPV%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T085907Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDUaCXVzLXdlc3QtMiJGMEQCIBgrlWG%2FNQ%2BBcH1lVUHKgBhcNRvOFJFIUlZq25kNaaGsAiAdJYIdNvtWgC2Hx5lulwMHuB9w%2FakLirdGjoEvqNIlgCqXBAj%2B%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMrGCsSxzNwrb4JXs2KusD2ywHH%2FKJGPtN9fbHTvlYJCFg4bSdM9%2BiI0zUsfPm%2B6JnmPjzbIM26mNFzpHo8fjWJbhg%2Bpyhv8Aq0MGT8uwltRnhojg5%2Bwh3YQYYwfyY56q%2FK%2Fnxnc5d2J8sbFkF4YuRb6IjQOGKNE9iSnweYCXfeAO8QA3tNIwIUZ9ouWdIVnhQK1BAlnA2Va0Svc8LdYuCsrhdca5W5ic314aBY%2FHgWUWl2smNFR7A5apaWpuYnFag7FAagZzf%2FtVMyCz113qtZ%2BDI%2Bhjf%2BG6E61mLc9EnlZwn5ho1oZJfIQ8%2BhesxV599HOzE%2BELMvU8njvzLEzCoPR7G6W%2BfN0o2mc4lOo2%2FlDay639UMh0d9PxSUvUHrr19a5j3LSfA2Thn42E0q5d5YRkUjLagteOcQ0sF5mchkpI0pbll%2F5QD%2FlpuGuMlxwVqEYpC%2B7WNI6J9zByPgg1udWRkPMzlyk6YQLRXyRlfLKQTURn%2BIYFo0sxtS2q6gjHSGLAFmHQCQIFxtPbBKwaWapDVV5kWzban4j0RW81PwdSkqIVtFgwUzudn2yHUgxmuHO2%2BB8ZDzIjmo5ec9TGYqbEd8tUKjoJXVetxxFVXrWSGJX2umQKCgB9Z%2BBJjrlgCSPRMI1pVQabTRpS2FZSDUkplJzTYwwBYYdowisfX2QY6lwEJgFxKjEqmI0t88EqmSOe5O5ZEYjrth3%2BlUZblJzWnLJXkuGXjWFKwV%2FNhHCXf%2B1072WSCM%2Feug1qfH9mwBiFC57uF3IvJtWuWJiKyEw0DbfYAA4Q3zjA0cCRSpNtePF2vUQb8XwriVfAuMXLLSo3uQ9SIdTm1v%2FcHITrYpnoon%2FtbgVWO4kWe5Kob60nJcoESYag%2FNFj1&X-Amz-Signature=9bdf33e549ffe792c6f0ebb36d3e375cd58d0b472233098c28d3688f02a6c1a8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6985cde5cf83df02&x-notion-source=api)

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







