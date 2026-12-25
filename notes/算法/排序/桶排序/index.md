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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/79b2a317-63ab-42bd-9194-d90f4e5fccd4/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665RF2AOW4%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T083850Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCvVASqWGTP0aFd4lxQNt6QUCrata%2FL07zHy1TOxvqK9AIgTZTHzMhC64RaeuwilcP27rDwLsPyGHvJ%2F0umYrk5dKIqjgQIbhAAGgw2Mzc0MjMxODM4MDUiDJUz0xqyhfyc7CyRIyrrA6qMEWZGMzaQprouKPwbLdQNFBC5rMZdv5j0FqS%2FXovSuufuqPRBz%2FbBGXEFCHVIx0qnVgHftpGqAfTCtzWR%2F3JAAgNPiu%2Fa1AOZMCMD5ToGnfllN8ptr7bhcUTeQkGZ8A42DYPiNxLFXkY9JeD814oxrtLBweFkwTYTPYHqGEE5HmaLUaIc2Rfod4Vfzg24c7hok348ODnsBaRAZpFh4bOY3DWpEw4DXe4mHL%2F3sY44c2JvLSvp0hP0DGu0Ik6hcpjR6ps%2BTlzQHkvKb%2FUvd%2FW2Nme9S%2F7q5LNG5BoRAyIjXXqdQ4wiKqGuKr1RhVghFMtwlHGBFIgl3Q02xABVzr7mz5nM6btVIY%2BiiQULWpomee8N1xq5Kl4gcB0sPQ7yBoN6t9iT04l08IpohM%2FCkQ3a61MiA7DcJ78A%2BlAo%2BTmPIy3wdned9ZU0ia0P%2FJmGfYF%2FVMDLpH6iLPAqyIy%2BxS3pBD6JIdKKAWKDgV%2BFUOdnhLLWDI5XtoburSwRsbLLuEgAGWxsMndDzAnCclNz1WQKs%2FoTtZwS2nqrOuaYEPEmwVichsk7c36fm7VtoWwHzw8VgfqZwGhSJHLgz58WLIbwssp%2B96ZhlaU7lhNWfG47Y%2FVScrYMsqxgKnoWDUOCaV%2Bi1FKFE00FfA0xMO71t9kGOpYBHjOzzUQ2O3h9pNy7gEKXe%2FV1qrhKc6z%2B1VbKiwrhCtLC%2FeYq1wWgKpJlVlKh5WXEtClg6VogT17l%2FsxUvjiSp%2F9mnqSBoAHZupuCsFGJSdwC7XLn4PG8WVHb72u2FsZjn5NQcaDk2m4aJXdD4ZexM2RchiSBdQkAATakXkoPTHisVF%2F6PvctoFsp7U4pVDQc%2B%2BIov06b&X-Amz-Signature=f54e30985a54221b8553f6e14d6862840de95bd07a4875af1c9d4f40843d6d5f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b99ff33b3748eb19&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/2a419b7a-fce9-8120-8ba6-0003ab9eff18/9acfca21-6bff-444a-8975-bc5bd6bab6dc/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665RF2AOW4%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T083850Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCvVASqWGTP0aFd4lxQNt6QUCrata%2FL07zHy1TOxvqK9AIgTZTHzMhC64RaeuwilcP27rDwLsPyGHvJ%2F0umYrk5dKIqjgQIbhAAGgw2Mzc0MjMxODM4MDUiDJUz0xqyhfyc7CyRIyrrA6qMEWZGMzaQprouKPwbLdQNFBC5rMZdv5j0FqS%2FXovSuufuqPRBz%2FbBGXEFCHVIx0qnVgHftpGqAfTCtzWR%2F3JAAgNPiu%2Fa1AOZMCMD5ToGnfllN8ptr7bhcUTeQkGZ8A42DYPiNxLFXkY9JeD814oxrtLBweFkwTYTPYHqGEE5HmaLUaIc2Rfod4Vfzg24c7hok348ODnsBaRAZpFh4bOY3DWpEw4DXe4mHL%2F3sY44c2JvLSvp0hP0DGu0Ik6hcpjR6ps%2BTlzQHkvKb%2FUvd%2FW2Nme9S%2F7q5LNG5BoRAyIjXXqdQ4wiKqGuKr1RhVghFMtwlHGBFIgl3Q02xABVzr7mz5nM6btVIY%2BiiQULWpomee8N1xq5Kl4gcB0sPQ7yBoN6t9iT04l08IpohM%2FCkQ3a61MiA7DcJ78A%2BlAo%2BTmPIy3wdned9ZU0ia0P%2FJmGfYF%2FVMDLpH6iLPAqyIy%2BxS3pBD6JIdKKAWKDgV%2BFUOdnhLLWDI5XtoburSwRsbLLuEgAGWxsMndDzAnCclNz1WQKs%2FoTtZwS2nqrOuaYEPEmwVichsk7c36fm7VtoWwHzw8VgfqZwGhSJHLgz58WLIbwssp%2B96ZhlaU7lhNWfG47Y%2FVScrYMsqxgKnoWDUOCaV%2Bi1FKFE00FfA0xMO71t9kGOpYBHjOzzUQ2O3h9pNy7gEKXe%2FV1qrhKc6z%2B1VbKiwrhCtLC%2FeYq1wWgKpJlVlKh5WXEtClg6VogT17l%2FsxUvjiSp%2F9mnqSBoAHZupuCsFGJSdwC7XLn4PG8WVHb72u2FsZjn5NQcaDk2m4aJXdD4ZexM2RchiSBdQkAATakXkoPTHisVF%2F6PvctoFsp7U4pVDQc%2B%2BIov06b&X-Amz-Signature=cbdd50ced5dd116950eb8843c4ec344d33aa54274e831638761e49e11e9bda2b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e0bec163b7f5bb30&x-notion-source=api)



