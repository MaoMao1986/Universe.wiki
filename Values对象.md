* Values对象主要对应的是系统设置中的参数，**可读写，但最好不要写入**
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/Values%E5%AF%B9%E8%B1%A1.png)

***

* **数据名称配置**：
> * 语法：Values.DataName_LootFix.Value——获取当前活动工程的系统参数【固定随机表数据名称】的值，类型【string】
> * 语法：Values.DataName_LootWeight.Value——获取当前活动工程的系统参数【权重随机表数据名称】的值，类型【string】
> * 语法：Values.DataName_XmlStruct.Value——获取当前活动工程的系统参数【xml结构表名称】的值，类型【string】

***

* **导出设置配置**：
> * 语法：Values.FileSuffixCanBeNull.Value——获取当前活动工程的系统参数【后缀名是否可以为空】的值，类型【bool】
> * 语法：Values.ConfigTablePath.Value——获取当前活动工程的系统参数【导出表路径】的值，类型【string】
> * 语法：Values.PythonPath.Value——获取当前活动工程的系统参数【Python脚本路径】的值，类型【string】
> * 语法：Values.CreateFilePythonKey.Value——获取当前活动工程的系统参数【生成工程文件脚本名】的值，类型【string】
> * 语法：Values.XmlNullCheckOut.Value——获取当前活动工程的系统参数【xml缺省导出】的值，类型【bool】
> * 语法：Values.XmlCircleInLineNullCheckOut.Value——获取当前活动工程的系统参数【xml行内嵌套缺省导出】的值，类型【bool】
> * 语法：Values.JsonNullCheckOut.Value——获取当前活动工程的系统参数【json缺省导出】的值，类型【bool】
> * 语法：Values.JsonObjectNullCheckOut.Value——获取当前活动工程的系统参数【json对象缺省导出】的值，类型【bool】
> * 语法：Values.JsonArrayNullCheckOut.Value——获取当前活动工程的系统参数【json数组缺省导出】的值，类型【bool】
> * 语法：Values.TxtSplitString.Value——获取当前活动工程的系统参数【txt分隔符】的值，类型【string】
> * 语法：Values.JsonIndentation.Value——获取当前活动工程的系统参数【json缩进符】的值，类型【string】
> * 语法：Values.XmlIndentation.Value——获取当前活动工程的系统参数【xml缩进符】的值，类型【string】
> * 语法：Values.TxtCustomTitle.Value——获取当前活动工程的系统参数【txt自定义表头】的值，类型【string】
> * 语法：Values.ExcelCustomTitle.Value——获取当前活动工程的系统参数【excel自定义表头】的值，类型【string】
> * 语法：Values.TitleConfigNamePrefix.Value——获取当前活动工程的系统参数【表头配置前缀】的值，类型【string】
> * 语法：Values.SheetConfigNamePrefix.Value——获取当前活动工程的系统参数【sheet前缀】的值，类型【string】
> * 语法：Values.ListObjectConfigNamePrefix.Value——获取当前活动工程的系统参数【listobject前缀】的值，类型【string】
> * 语法：Values.DataTableTitleContent.Value——获取当前活动工程的系统参数【数据表表头的备注内容】的值，类型【string】

***

* 导入设置配置：
> * 语法：Values.TxtCheckInFieldList.Value——获取当前活动工程的系统参数【txt导入表头列表】的值，类型【string】
> * 语法：Values.ExcelCheckInSheetName.Value——获取当前活动工程的系统参数【sheet名称规范】的值，类型【string】
> * 语法：Values.ExcelCheckInFieldList.Value——获取当前活动工程的系统参数【excel导入表头列表】的值，类型【string】
> * 语法：Values.ExcelCheckInWorkbookSuffix.Value——获取当前活动工程的系统参数【excel导入添加后缀】的值，类型【string】
> * 语法：Values.ExcelCheckInNoteColumnRegex.Value——获取当前活动工程的系统参数【excel导入辅助列标记】的值，类型【string】

***

* Ribbon显示配置：
> * 语法：Values.RibbonSimulateVisiable.Value——获取当前活动工程的系统参数【显示模拟功能】的值，类型【bool】
> * 语法：Values.RibbonCheckInVisiable.Value——获取当前活动工程的系统参数【显示导入功能】的值，类型【bool】

***

* 模拟设置配置：
> * 语法：Values.PositionRootName.Value——获取当前活动工程的系统参数【位置表根对象名称】的值，类型【string】

***

* 数据格式化设置：
> * 语法：Values.NoteRowBackGroundColor.Value——获取当前活动工程的系统参数【注释行背景色】的值，类型【string】
> * 语法：Values.NoteRowFontColor.Value——获取当前活动工程的系统参数【注释行前景色】的值，类型【string】
> * 语法：Values.NoteGroupRowStart.Value——获取当前活动工程的系统参数【组合行开始关键字】的值，类型【string】
> * 语法：Values.NoteGroupRowEnd.Value——获取当前活动工程的系统参数【组合行结束关键字】的值，类型【string】
> * 语法：Values.NoteGroupBackGroundColor.Value——获取当前活动工程的系统参数【组合行背景色】的值，类型【string】
> * 语法：Values.NoteGroupFontColor.Value——获取当前活动工程的系统参数【组合行前景色】的值，类型【string】

***

* 版本号设置：
> * 语法：Values.VersionSingleLength.Value——获取当前活动工程的系统参数【版本单位最大位数】的值，类型【string】
> * 语法：Values.VersionNumberLength.Value——获取当前活动工程的系统参数【版本号位数】的值，类型【string】