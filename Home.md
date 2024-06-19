简介：
* Universe主要用于辅助策划提高工作效率，降低出错率，降低大量的无效操作，无效记忆等，扩展excel功能等

***

**## 主要解决以下痛点**：
> * 配置表中大量ID不知道是什么，确认需要手动打开配置表去查询——**数据转换->配置表**
> * 配置表中大量枚举需要人工记忆，无法第一时间知道是什么——**数据转换->枚举值**
> * 配置表中大量数据配置需要检查是否正确——**表头->正则表达式**、**文件导出配置->导出前置Python**、**文件导出配置->导出后置Python**
> * a:b|c:d或者a|b|c|d等需要手动填入的数据，特别容易出错且无法进行计算——**数据转换->数据表**
> * 同一份数据，需要按字段按版本导出到不同路径（客户端服务器）不同版本不同文件格式——**分组、版本**
> * 海量的数据录入和配置——**数据组合功能**
> * 跨表引用问题（多人跨表引用维护、单人多表跨表维护）——**数据配置**
> * 计算表和配置表关联，海量公式计算导致性能低——**数据转换->数据表**


***

基础信息：
> * [工具核心设计思路](https://github.com/MaoMao1986/Universe/wiki/%E5%B7%A5%E5%85%B7%E6%A0%B8%E5%BF%83%E8%AE%BE%E8%AE%A1%E6%80%9D%E8%B7%AF)
> * [ListObject介绍](https://github.com/MaoMao1986/Universe/wiki/ListObject%E4%BB%8B%E7%BB%8D)
> * [安装卸载](https://github.com/MaoMao1986/Universe/wiki/%E5%AE%89%E8%A3%85%E5%8D%B8%E8%BD%BD)
> * [工具使用的文件](https://github.com/MaoMao1986/Universe/wiki/%E5%B7%A5%E5%85%B7%E4%BD%BF%E7%94%A8%E7%9A%84%E6%96%87%E4%BB%B6)

***

工程窗口：
> * [工程列表以及工程操作](https://github.com/MaoMao1986/Universe/wiki/%E5%B7%A5%E7%A8%8B%E5%88%97%E8%A1%A8%E4%BB%A5%E5%8F%8A%E5%B7%A5%E7%A8%8B%E6%93%8D%E4%BD%9C)
> * [创建工程](https://github.com/MaoMao1986/Universe/wiki/%E5%88%9B%E5%BB%BA%E5%B7%A5%E7%A8%8B)
> * [打开工程](https://github.com/MaoMao1986/Universe/wiki/%E6%89%93%E5%BC%80%E5%B7%B2%E6%9C%89%E5%B7%A5%E7%A8%8B)

***

版本窗口：
> * [版本解决的问题](https://github.com/MaoMao1986/Universe/wiki/%E7%89%88%E6%9C%AC%E8%A7%A3%E5%86%B3%E7%9A%84%E9%97%AE%E9%A2%98)
> * [版本列表以及版本操作](https://github.com/MaoMao1986/Universe/wiki/%E7%89%88%E6%9C%AC%E5%88%97%E8%A1%A8%E4%BB%A5%E5%8F%8A%E7%89%88%E6%9C%AC%E6%93%8D%E4%BD%9C)
> * [新建版本](https://github.com/MaoMao1986/Universe/wiki/%E6%96%B0%E5%BB%BA%E7%89%88%E6%9C%AC)
> * [修改版本](https://github.com/MaoMao1986/Universe/wiki/%E4%BF%AE%E6%94%B9%E7%89%88%E6%9C%AC)
> * [版本组定义](https://github.com/MaoMao1986/Universe/wiki/%E7%89%88%E6%9C%AC%E7%BB%84%E5%AE%9A%E4%B9%89)
> * 版本使用示例

***

工程配置数据：
> * [工具系统配置](https://github.com/MaoMao1986/Universe/wiki/%E5%B7%A5%E5%85%B7%E7%B3%BB%E7%BB%9F%E9%85%8D%E7%BD%AE)
> * [工具文件配置](https://github.com/MaoMao1986/Universe/wiki/%E5%B7%A5%E5%85%B7%E6%96%87%E4%BB%B6%E9%85%8D%E7%BD%AE)
> * [工具数据配置](https://github.com/MaoMao1986/Universe/wiki/%E5%B7%A5%E5%85%B7%E6%95%B0%E6%8D%AE%E9%85%8D%E7%BD%AE)
> * [工具表头配置](https://github.com/MaoMao1986/Universe/wiki/%E5%B7%A5%E5%85%B7%E8%A1%A8%E5%A4%B4%E9%85%8D%E7%BD%AE)
> * [工具枚举配置](https://github.com/MaoMao1986/Universe/wiki/%E5%B7%A5%E5%85%B7%E6%9E%9A%E4%B8%BE%E9%85%8D%E7%BD%AE)
> * [工具Python配置](https://github.com/MaoMao1986/Universe/wiki/%E5%B7%A5%E7%A8%8BPython%E9%85%8D%E7%BD%AE)
> * 工具日历配置

***

配置表隐藏规则：
> * 版本
> * [分组](https://github.com/MaoMao1986/Universe/wiki/%E5%88%86%E7%BB%84)
> * [注释](https://github.com/MaoMao1986/Universe/wiki/%E6%B3%A8%E9%87%8A)

***

导出功能：
> * [导出txt类型](https://github.com/MaoMao1986/Universe/wiki/%E5%AF%BC%E5%87%BAtxt%E7%B1%BB%E5%9E%8B)
> * [导出excel类型](https://github.com/MaoMao1986/Universe/wiki/%E5%AF%BC%E5%87%BAexcel%E7%B1%BB%E5%9E%8B)
> * 导出json类型
> * 导出xml类型
> * [导出功能](https://github.com/MaoMao1986/Universe/wiki/%E5%AF%BC%E5%87%BA%E5%8A%9F%E8%83%BD)
> * [自定义数据](https://github.com/MaoMao1986/Universe/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89%E6%95%B0%E6%8D%AE)

***

表头功能：
> * [创建表头](https://github.com/MaoMao1986/Universe/wiki/%E5%88%9B%E5%BB%BA%E8%A1%A8%E5%A4%B4)
> * [删除表和增删格式化列](https://github.com/MaoMao1986/Universe/wiki/%E5%88%A0%E9%99%A4%E8%A1%A8%E5%92%8C%E5%A2%9E%E5%88%A0%E6%A0%BC%E5%BC%8F%E5%8C%96%E5%88%97)

***

数据功能：
> * [根据表头生成和格式化数据](https://github.com/MaoMao1986/Universe/wiki/%E6%A0%B9%E6%8D%AE%E8%A1%A8%E5%A4%B4%E7%94%9F%E6%88%90%E5%92%8C%E6%A0%BC%E5%BC%8F%E5%8C%96%E6%95%B0%E6%8D%AE)
> * [根据配置表生成表头配置和数据导出配置](https://github.com/MaoMao1986/Universe/wiki/%E6%A0%B9%E6%8D%AE%E9%85%8D%E7%BD%AE%E8%A1%A8%E7%94%9F%E6%88%90%E8%A1%A8%E5%A4%B4%E9%85%8D%E7%BD%AE%E5%92%8C%E6%95%B0%E6%8D%AE%E5%AF%BC%E5%87%BA%E9%85%8D%E7%BD%AE)
> * [根据数据生成文件导出配置](https://github.com/MaoMao1986/Universe/wiki/%E6%A0%B9%E6%8D%AE%E6%95%B0%E6%8D%AE%E7%94%9F%E6%88%90%E6%96%87%E4%BB%B6%E5%AF%BC%E5%87%BA%E9%85%8D%E7%BD%AE)
> * 根据列表数据生成
> * [根据所选数据删除所有配置（表头配置、数据配置、文件配置）](https://github.com/MaoMao1986/Universe/wiki/%E6%A0%B9%E6%8D%AE%E6%89%80%E9%80%89%E6%95%B0%E6%8D%AE%E5%88%A0%E9%99%A4%E6%89%80%E6%9C%89%E9%85%8D%E7%BD%AE%EF%BC%88%E8%A1%A8%E5%A4%B4%E3%80%81%E6%95%B0%E6%8D%AE%E3%80%81%E5%AF%BC%E5%87%BA%EF%BC%89)

***

日历功能：
> * 生成日历

***

数据转换功能：
> * [枚举](https://github.com/MaoMao1986/Universe/wiki/%E6%9E%9A%E4%B8%BE)
> * [配置表](https://github.com/MaoMao1986/Universe/wiki/%E9%85%8D%E7%BD%AE%E8%A1%A8)
> * [行内数据](https://github.com/MaoMao1986/Universe/wiki/%E8%A1%8C%E5%86%85%E6%95%B0%E6%8D%AE)
> > * [行内列表](https://github.com/MaoMao1986/Universe/wiki/%E8%A1%8C%E5%86%85%E8%BF%9E%E6%8E%A5%E2%80%90%E8%A1%8C%E5%86%85%E5%88%97%E8%A1%A8)
> > * [行内字典](https://github.com/MaoMao1986/Universe/wiki/%E8%A1%8C%E5%86%85%E8%BF%9E%E6%8E%A5%E2%80%90%E8%A1%8C%E5%86%85%E5%AD%97%E5%85%B8)
> * [数据表](https://github.com/MaoMao1986/Universe/wiki/%E6%95%B0%E6%8D%AE%E8%A1%A8%E2%80%90%E7%AD%9B%E9%80%89)
> > * [筛选](https://github.com/MaoMao1986/Universe/wiki/%E6%95%B0%E6%8D%AE%E8%A1%A8%E2%80%90%E7%AD%9B%E9%80%89)
> > * [连接](https://github.com/MaoMao1986/Universe/wiki/%E6%95%B0%E6%8D%AE%E8%A1%A8%E2%80%90%E8%BF%9E%E6%8E%A5)
> > * [查找](https://github.com/MaoMao1986/Universe/wiki/%E6%95%B0%E6%8D%AE%E8%A1%A8%E2%80%90%E6%9F%A5%E6%89%BE)
> > * [行字典](https://github.com/MaoMao1986/Universe/wiki/%E6%95%B0%E6%8D%AE%E8%A1%A8%E2%80%90%E8%A1%8C%E5%AD%97%E5%85%B8)
> * [Python运算](https://github.com/MaoMao1986/Universe/wiki/Python%E8%BF%90%E7%AE%97)

***

单元格辅助功能（右键菜单功能）：
> * [辅助输入](https://github.com/MaoMao1986/Universe/wiki/%E8%BE%85%E5%8A%A9%E8%BE%93%E5%85%A5)
> * [查看字段备注](https://github.com/MaoMao1986/Universe/wiki/%E6%9F%A5%E7%9C%8B%E5%AD%97%E6%AE%B5%E5%A4%87%E6%B3%A8)
> * [ID跳转](https://github.com/MaoMao1986/Universe/wiki/ID%E8%B7%B3%E8%BD%AC)

***

Log：
> * [显示Log](https://github.com/MaoMao1986/Universe/wiki/%E6%98%BE%E7%A4%BALog)
> * 显示帮助
> * [显示工具](https://github.com/MaoMao1986/Universe/wiki/%E6%98%BE%E7%A4%BA%E5%B7%A5%E5%85%B7)

***

导入功能：
> * 单文件导入
> * 文件夹导入

***

Python功能：
> * [人工调用](https://github.com/MaoMao1986/Universe/wiki/%E4%BA%BA%E5%B7%A5%E8%B0%83%E7%94%A8)
> * [见Python运算](https://github.com/MaoMao1986/Universe/wiki/Python%E8%BF%90%E7%AE%97)
> * Python中可调用的C#对象和方法
> > * Project对象
> > * [Log对象](https://github.com/MaoMao1986/Universe/wiki/Log%E5%AF%B9%E8%B1%A1)
> > * [Values对象](https://github.com/MaoMao1986/Universe/wiki/Values%E5%AF%B9%E8%B1%A1)
> > * Sheets对象
> > * DataOperate对象
> > * MapDataInfos对象
> > * OpenedWorkBooks对象
> > * Reward对象
> > * Random对象
> > * [CMethods对象](https://github.com/MaoMao1986/Universe/wiki/CMethods%E5%AF%B9%E8%B1%A1)
> > * Process对象

***

数据重组：
> * [生成组合](https://github.com/MaoMao1986/Universe/wiki/%E7%94%9F%E6%88%90%E7%BB%84%E5%90%88)
> * [数据重组](https://github.com/MaoMao1986/Universe/wiki/%E9%87%8D%E7%BB%84%E6%95%B0%E6%8D%AE)
> * [高级重组](https://github.com/MaoMao1986/Universe/wiki/%E9%AB%98%E7%BA%A7%E9%87%8D%E7%BB%84)

***

格式化：
> * [格式化sheet页](https://github.com/MaoMao1986/Universe/wiki/%E6%A0%BC%E5%BC%8F%E5%8C%96sheet%E9%A1%B5)

