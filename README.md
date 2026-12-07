最近点对（Closest Pair of Points）

我在 UC Berkeley Extension 的《数据结构与算法》课程中完成的结课项目,用 Java 实现了三种算法，找出二维平面上距离最近的两个点，并比较它们的运行时间。



1.三种算法

暴力法逐对计算点之间的距离，找出最小值,时间复杂度为 O(n²)。

分治法 1.0 先按 x 坐标排序，再递归求出左右两半各自的最近点对。合并时将分割线附近的点按 y 坐标排序，检查分属两边的点是否更近,时间复杂度为 O(n log² n)。

分治法 2.0 在递归前分别按 x 和 y 坐标排序，划分左右两半时保留 y 坐标顺序，省去合并时的重复排序,时间复杂度为 O(n log n)。



2.测试

FIXED 模式下使用手动输入的坐标，RANDOM 模式使用固定的随机种子，默认生成 500 个点。



3.代码结构

ClosestPair 包含程序入口和三种算法，Point 保存点的坐标，ClosestPairResult 保存最近的两个点及其距离。


运行方法
需要 JDK 8 或更高版本。在项目根目录依次执行下面两条命令。

javac src/ClosestPair.java
java -cp src ClosestPair
