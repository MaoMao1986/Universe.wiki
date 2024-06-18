* 可以在表头列设置转换类型为Python方法，那么在导出的时候，会将该列的内容解析为Python方法去调用，并将运算结果导出到最终结果中，流程如下：

***

* 编写代码：
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/Python%E8%BF%90%E7%AE%97_%E7%A4%BA%E4%BE%8B_%E4%BB%A3%E7%A0%81.png)
* 配置Python方法：
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/Python%E8%BF%90%E7%AE%97_%E7%A4%BA%E4%BE%8B_Python%E8%AE%BE%E7%BD%AE.png)
* 配置表头列：
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/Python%E8%BF%90%E7%AE%97_%E7%A4%BA%E4%BE%8B_%E8%A1%A8%E5%A4%B4%E9%85%8D%E7%BD%AE.png)
* 数据配置：（配置格式为：Key.方法名[参数1|参数2|参数3|……]。其中key为上文中Python配置中定义的名称，方法名为Python文件中调用的函数名）
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/Python%E8%BF%90%E7%AE%97_%E7%A4%BA%E4%BE%8B_%E6%95%B0%E6%8D%AE%E9%85%8D%E7%BD%AE.png)
* 导出结果：
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/Python%E8%BF%90%E7%AE%97_%E7%A4%BA%E4%BE%8B_%E5%AF%BC%E5%87%BA%E8%BF%90%E7%AE%97%E7%BB%93%E6%9E%9C.png)