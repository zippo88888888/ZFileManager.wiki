### 1. Android 10++ 配置
 ##### **targetSdkVersion >= 29 清单文件中加上 android:requestLegacyExternalStorage="true"** 
 ##### **targetSdkVersion >= 29 清单文件中加上 android:requestLegacyExternalStorage="true"**
 ##### **targetSdkVersion >= 29 清单文件中加上 android:requestLegacyExternalStorage="true"**

***

### 2. SuperActivity
若 SuperActivity 部分功能无法获取数据，请注意 ZFileStipulateAsync中的判定条件：即只有 size > 0 才会显示到列表上

***
### 3. QQ、微信文件
部分QQ或微信文件由于保存在 Android/data目录中，这部分文件属实无法获取到！正常情况下若QQ或微信部分数据无法获取，请告知作者 QQ或微信的保存路径！作者会在下一版本中新增该目录！解决办法，自定义QQ、微信文件获取即可，参考demo