# NPL Android 中文版安装指南
## 下载android studio
  进入android studio官网 [https://developer.android.google.cn/studio/](https://developer.android.google.cn/studio/) 下载安装文件

## 安装android studio
  安装android studio需要开启代理。当前版本setup运行时可以立即设置代理，如果遇到未设置代理导致无法下一步的情况，可以先关闭android studio 然后修改安装目录下的bin目录下的idea.properties文件 在最后增加一行增加一行代码 `disable.android.first.run=true` ![](https://user-images.githubusercontent.com/19949041/62190215-66f6c400-b3a3-11e9-992f-db3bb6f10304.png) 
然后重启android studio点击configure进行设置![](https://user-images.githubusercontent.com/19949041/62190326-ab825f80-b3a3-11e9-9b7e-3cc87ea86b4a.png)![](https://user-images.githubusercontent.com/19949041/62190340-b0471380-b3a3-11e9-8720-e7c0eba7403c.png)![](https://user-images.githubusercontent.com/19949041/62190352-b937e500-b3a3-11e9-981e-0a57b1deff89.png)
设置好代理服务器后恢复idea.properties文件然后重启android studio即可。