### 全部配置
```kotlin
    zfile {
            imageLoade {
                // 配置 ZFileImageListener
            }
            fileLoade {
                // 配置 ZFileLoadListener
            }
            qwLoade {
                // 配置 ZQWFileLoadListener
            }
            config {
                // 配置 ZFileConfiguration
            }
            fileType {
                // 配置 ZFileTypeListener
            }
            fileOperate {
                // 配置 ZFileOperateListener
            }
            fileOpen {
                // 配置 ZFileOpenListener
            }
            fileClick {
                // 配置 ZFileClickListener
            }
            fileBadgeHint {
                // 配置 ZFileFolderBadgeHintListener
            }
            fileSAF {
                // 配置 ZFileSAFListener 
            }
            fileOther { 
               // 配置 ZFileOtherListener        
            }
            result {
                // 获取结果
            }
        }
```
### 注意

***

**0. 除 `result` 必须需要每次都配置，其他配置 配置一次即可！若存在动态变动，只需要在 使用 `result` 前配置即可**  
**1. 通常情况下一个项目的图片加载框架只有一个，图片配置什么的都是公用的。不需要配置 `imageLoade`，只需要在 `Application` 中 `getZFileHelp().init(MyFileImageListener())` 调用一次即可**  
**2. 当开发者嵌套在 `Fragment` 或 `ViewPage + Fragment` 中使用时，需要在宿主 `FragmentActivity` 单独配置 `ZFragmentListener`，导致DSL方式失效**

***

### 举个栗子

```kotlin

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        main_defaultMangerBtn.setOnClickListener {
            dsl()
        }
    }
    
    private fun dsl() {
        zfile {
            fileType {
                MyFileTypeListener()
            }
            config {
                ZFileConfiguration().apply {
                    filePath = ZFileConfiguration.WECHAT
                }
            }
            result {
                val sb = StringBuilder()
                this?.forEach {
                    sb.append(it).append("\n\n")
                }
                main_resultTxt.text = sb.toString()
            }
        }
    }

}
