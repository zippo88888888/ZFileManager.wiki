### 0. ROOT情况下的问题不予解决
### 1. Android 10++ 配置
``` xml
<application
  ...
  android:requestLegacyExternalStorage="true">
  ...
</application>
```
### 2. 文件获取
* 无法获取文件列表数据
1. 请检查所有权限是否已经给予（特别是所有文件访问权限），AndroidManifest 是否已配置 android:requestLegacyExternalStorage="true"
2. 部分系统的安全管家会自动拦截
3. Android 11及以上版本中 Android/data目录数据无法获取！
* SuperActivity 
1. 部分功能无法获取数据，请注意 ZFileStipulateAsync中的判定条件：即只有 size > 0 才会显示到列表上，如有需要，请继承ZFileStipulateAsync
2. SuperActivity 中部分功能只是本库的一个扩展，请选择性的使用！
### 3. QQ、微信文件
1. 部分QQ或微信文件由于保存在 Android/data目录中，这部分文件属实无法获取到！
2. 正常情况下若QQ或微信部分数据无法获取，请告知作者 QQ或微信的保存路径！作者会在下一版本中新增该目录！解决办法，在 ZFileConfiguration.qwData 配置路径即可！