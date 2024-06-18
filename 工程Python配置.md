* 路径Python文件：
> * 在系统配置中配置Python脚本路径参数，该参数默认为在工程路径（即导出配置.json）的上层目录的PythonScript文件夹下。即：导出配置.json\\..\PythonScript\\
> * 如果此处配置，则Python文件路径=导出配置.json\\.. + Python文件路径
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/python%E8%AE%BE%E7%BD%AE_%E8%AE%BE%E7%BD%AE%E6%96%87%E4%BB%B6%E7%9B%AE%E5%BD%95.png)

***

* 工程Python配置：
> * ![](https://github.com/MaoMao1986/Wiki/blob/main/python%E8%AE%BE%E7%BD%AE_%E6%89%93%E5%BC%80.png)
> * 【名称】列为关键字，即为在工程的其他地方调用该Python脚本的key
> * 【文件名】列为该关键字对应的文件名
> * 【方法名】列为该关键字所调用的默认方法，如果该关键字不是调用文件中的某个方法，而是直接整文件运行，则可以不填
> * 【方法参数】列为该关键字所调用的默认参数，如果该关键字不是调用文件中的某个方法，而是直接整文件运行，则可以不填
> * 【文件路径】列为工程Python目录的相对目录，即可以在工程Python中对Python文件进行子文件分组等操作，最后该关键字所对应的文件路径的完整目录为Python文件路径=导出配置.json\\.. + 工程Python文件路径设置 + 【文件路径】列内容 + 【文件名】列内容
