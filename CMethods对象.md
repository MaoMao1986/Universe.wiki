【待补充】
* 方法：List\<string\> GetColumnData(DataTable p_DataTable,string p_ColumnKey, string p_ValueRegex, string p_TargetColumn = "", bool p_DuplicateRemoval = false)
* 语法：
* 返回值说明：
* 返回A列的数据中符合条件的行的对应B列的数据，是否去重
* 参数说明：
* 参数1：

***
【待补充】
* 方法：public static List\<string\> GetColumnData(MapData p_MapData, string p_ColumnKey, string p_ValueRegex, string p_TargetColumn = "",string p_Version = "", bool p_DuplicateRemoval = false)
* 语法：
* 返回值说明：
* 返回A列的数据中符合条件的行的对应B列的数据，是否去重
* 参数说明：
* 参数1：

***
* 方法：public static string GetCustomData(string p_ColumnKey)
* 语法：CMethod.etCustomData(p_ColumnKey)
* 返回值说明：
> * 根据关键字，返回本机的自定义数据
* 参数说明：
> * 参数1：string p_ColumnKey——自定义数据的关键字

***
* 方法：public static bool IsNullOrNote(string p_String)
* 语法：CMethod.IsNullOrNote(p_String)
* 返回值说明：
> * 判断所传入的字符串是否为空或者注释（第一个字符为#），返回的是TRUE或者FALSE
* 参数说明：
> * 参数1：string p_String——要判断的字符串

***
* 方法：public static bool IsNullOrEmpty(object p_Object)
* 语法：CMethod.IsNullOrEmpty(p_Object)
* 返回值说明：
> * 判断所传入的对象是否为空或者空字符串，返回的是TRUE或者FALSE
* 参数说明：
> * 参数1：object p_Object——要判断的对象
