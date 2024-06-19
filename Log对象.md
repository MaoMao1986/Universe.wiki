* 该对象主要用于在运行过程中输出不同的log，以辅助debug和信息提示


***


* 例子：
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/Log%E5%AF%B9%E8%B1%A1_%E7%A4%BA%E4%BE%8B.png)

***

* 语法：
> * Log.WriteLog(object p_LogString, bool p_ShowWindow = false, params object[] p_ParamArray)
> * Log.WriteError(object p_LogString, bool p_ShowWindow = true, params object[] p_ParamArray)
> * Log.WriteWarning(object p_LogString, bool p_ShowWindow = false, params object[] p_ParamArray)
> * Log.WriteSuccess(object p_LogString, bool p_ShowWindow = true, params object[] p_ParamArray)

***
* 参数说明
> * 参数1：object p_LogString——log字符串，使用通配符形式，变量使用{0}{1}{2}的形式
> * 参数2：bool p_ShowWindow = false——输出log时是否会弹出窗口，根据不同方法，默认值不同
> * 缺省参数：params object[] p_ParamArray——前面字符串对应的变量，字符串中有几个变量，此处需要输入几个参数

***

* 差别：
> * 四个方法主要差别在于字体颜色不一致
> * Log.WriteError方法会中止进程，其他三个都不会