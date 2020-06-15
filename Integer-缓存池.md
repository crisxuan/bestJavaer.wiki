Integer 缓存池也就是 `IntegerCache` ，它是 Integer 的静态内部类。

![](https://img2020.cnblogs.com/blog/1515111/202006/1515111-20200612142441234-819966512.png)

它的默认值用于缓存 -128 - 127 之间的数字，如果有 -128 - 127 之间的数字的话，使用 new Integer 不用创建对象，会直接从缓存池中取，此操作会减少堆中对象的分配，有利于提高程序的运行效率。

例如创建一个 Integer a = 24，其实是调用 Integer 的 `valueOf` ，可以通过反编译得出这个结论

![](https://img2020.cnblogs.com/blog/1515111/202006/1515111-20200612142452535-486111457.png)

然后我们看一下 valueOf 方法

![](https://img2020.cnblogs.com/blog/1515111/202006/1515111-20200612142458324-599592811.png)

如果在指定缓存池范围内的话，会直接返回缓存的值而不用创建新的 Integer 对象。

缓存的大小可以使用 `XX:AutoBoxCacheMax` 来指定，在 VM 初始化时，`java.lang.Integer.IntegerCache.high` 属性会设置和保存在 `sun.misc.VM` 的私有系统属性中。