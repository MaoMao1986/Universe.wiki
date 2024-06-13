* ListObject创建
> * 在插入Tab页中选择插入表，或者快捷键Ctrl+T
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/ListObject%E4%BB%8B%E7%BB%8D_1.png)
> * 在弹出的对话框中，可以选择表的范围
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/ListObject%E4%BB%8B%E7%BB%8D_2.png) * ListObject的结构
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/ListObject%E4%BB%8B%E7%BB%8D_3.png)
> * 插入一个ListObject后，会出现一个设计Tab，在里面可以修改表名称以及样式
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/ListObject%E4%BB%8B%E7%BB%8D_4.png)

***

* ListObject优点（只介绍常用的，更多功能暂不介绍）                              _
> * ListObject是一个使用名称代表区域的数据结构，它代表的区域发生变化后，Excel内部会自动维护区域变化并通知所有调用的地方，因此效率高，而且由于其是有数据边界的，用来做数据定位非常方便
* 自动维护（重点）
> * ListObject的数据边界发生变化后，会自动通知所有调用方，因此不用用户自己维护
> * 例：在下方加一行数据后，公式并未发生什么变化，但是结果会发生变化
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/ListObject%E4%BB%8B%E7%BB%8D_5.png)
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/ListObject%E4%BB%8B%E7%BB%8D_6.png)

***

* 常用数据源索引方法的问题
> * 在Excel中调用数据很多时候不知道边界，所以经常使用公式的时候，会直接使用整列的内容
> * 使用整列：会导致运算效率问题，以及下面区域一旦不小心有数据导致的计算问题
> * 使用选定区域：插入数据时必须在中间插入，不能在最后一行直接添加，否则就要维护公式
> * 索引列的时候：必须输入索引列的序号，例如vlookup(1,a:c,3,false)，插入列需要非常谨慎或者需要维护公式，进阶的写法是vlookup(1,a:c,match(“a”,1:1,0),false)，这种情况下也会容易出现运算效率，以及右边区域一旦不小心有数据导致的计算问题
> * 跨表引用：如果使用的是选定区域，B调用A的数据，B关闭，A打开的时候插入行列，B打开后公式肯定错误
> * 使用ListObject后，以上问题全部不可能出现，直接使用=vlookup(1,表1,match(“a”,表1[#标题],0),false)即可，其中1和“a”分别代表行key和列key，表1为ListObject的名称，用这种方式，无论用户如何操作，都会自动维护和更新
> * 颜色格式化，好看，有多重样式可以选择，且在数据自动维护的时候，格式也会自动生成，设计Tab页中有各种样式可供使用，迅速切换
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/ListObject%E4%BB%8B%E7%BB%8D_7.png)
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/ListObject%E4%BB%8B%E7%BB%8D_8.png)

***

* 更多应用                                                                      _
> * 定义一个名称
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/ListObject%E4%BB%8B%E7%BB%8D_9.png)
> * 添加一个数据有效性
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/ListObject%E4%BB%8B%E7%BB%8D_10.png)
> * 查看下拉菜单
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/ListObject%E4%BB%8B%E7%BB%8D_11.png)
> * 增加数据
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/ListObject%E4%BB%8B%E7%BB%8D_12.png)
