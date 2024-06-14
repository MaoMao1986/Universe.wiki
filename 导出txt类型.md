* 先拆解txt类型文件的数据结构。此类文件一般为二维数据结构，主要包含以下几个大的组成部分：
> * 表头行：有几行数据，数据顺序
> * 数据：数据内容
> * 分隔符：上图是tab分隔符，即\t，csv一般为逗号分隔符，即“,”，也有一些自定义的符号的（也有用多个字符串作为分隔符的），但是一般都是固定字符串。第二个图中即为自定义符号的，虽然是csv文件，但是分隔符用的是"#@"
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/%E5%AF%BC%E5%87%BAtxt%E6%96%87%E4%BB%B6_%E7%A4%BA%E4%BE%8B2.png)
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/%E5%AF%BC%E5%87%BAtxt%E6%96%87%E4%BB%B6_%E7%A4%BA%E4%BE%8B1.png)

***

* 工具中如何配置：
* **表头行**：
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/%E5%AF%BC%E5%87%BAtxt%E6%96%87%E4%BB%B6_%E8%AE%BE%E7%BD%AE%E8%87%AA%E5%AE%9A%E4%B9%89%E8%A1%A8%E5%A4%B4.png)
> * 系统配置中的txt自定义表头属性配置了整个工程的表头有几行，以及这几行读取的分别是什么数据内容，其读取的数据对应的是表头配置的对应列。可以读取表头配置中的所有列的数据
> * 其中，“表头”代表的是表头配置的“表头”字段，该字段为一维数组，“|”分隔开
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/%E5%AF%BC%E5%87%BAtxt%E6%96%87%E4%BB%B6_%E8%A1%A8%E5%A4%B4%E9%A1%BA%E5%BA%8F.png)
> * 例如图中的“字段名|表头|表头|表头|字段索引”，那么代表导出后的txt文件有5行，第一行是表头配置中的“字段名”列，第行是“表头”字段的数组第一位，即“cs”，第三行是“表头”字段的数组第二位，即“string”，类推
> * 如果想调换表头顺序或者更改行数，例如想表头第一行是数据类型，即“string”，第二行是中文说明，即“字段索引”，第三行是“cs”，第四行是字段名，那么在系统配置中的txt自定义表头属性配置的配置应该是“表头|字段索引|表头|字段名”，且表头配置中“表头”字段的数据顺序应该是"string|cs"
* **分隔符**：
> * 分隔符较为简单，如下图所示
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/%E5%AF%BC%E5%87%BAtxt%E6%96%87%E4%BB%B6_%E8%AE%BE%E7%BD%AE%E5%88%86%E9%9A%94%E7%AC%A6.png)
* **数据**：数据内容
> * 即该文件对应的数据关键字列，填入要的数据即可，详情见文件到处配置的关键字列的说明。

***



* 举例（来个变种配置作为示例，要导出的全内容如下图）：
* ![](https://github.com/MaoMao1986/Wiki/blob/main/%E5%AF%BC%E5%87%BAtxt%E6%96%87%E4%BB%B6_%E7%A4%BA%E4%BE%8B_%E7%9B%AE%E6%A0%87%E6%96%87%E4%BB%B6.png)
1. 分析表头行，有六行。将系统配置中的txt自定义表头配置修改为“表头|字段名|表头|表头|表头|字段索引”

2. 分隔符为“@@”，将系统配置中的txt分隔符修改为“@@”

3. 数据。实际数据中行较目标导出文件远多，在数据中插入一列，分组，将目标要的行的分组列全填入test
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/%E5%AF%BC%E5%87%BAtxt%E6%96%87%E4%BB%B6_%E7%A4%BA%E4%BE%8B_%E6%95%B0%E6%8D%AE%E9%85%8D%E7%BD%AE.png)

4. 表头配置：（目标要导出的列比表头数据要少一列，在分组列中，对应列都加入test）
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/%E5%AF%BC%E5%87%BAtxt%E6%96%87%E4%BB%B6_%E7%A4%BA%E4%BE%8B_%E8%A1%A8%E5%A4%B4%E9%85%8D%E7%BD%AE.png)

5. 文件导出配置：
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/%E5%AF%BC%E5%87%BAtxt%E6%96%87%E4%BB%B6_%E6%96%87%E4%BB%B6%E9%85%8D%E7%BD%AE.png)
