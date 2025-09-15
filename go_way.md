阶段一：从“Hello, Bluetooth World!”开始 (目标：只扫描，别的都不做)
忘掉连接，忘掉收发数据。我们第一个目标，仅仅是看到附近有什么蓝牙设备。

创建一个全新的项目：是的，一个全新的、干净的 Android Studio 项目。这可以确保我们不受任何旧项目配置的干扰。

添加Kable依赖：在 build.gradle.kts 中，只添加 Kable 库的依赖，然后确保项目能够成功同步。这是我们的第一个小胜利。

Kotlin

implementation("com.juul.kable:kable-core:1.0.0")
申请权限：在 AndroidManifest.xml 里加上最基本的蓝牙权限。对于现代安卓系统，这几项是必须的：

XML

<uses-permission android:name="android.permission.BLUETOOTH_SCAN" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
<uses-permission android:name="android.permission.BLUETOOTH" android:maxSdkVersion="30" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" android:maxSdkVersion="30" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" android:maxSdkVersion="30" />
写最简单的扫描代码：在 MainActivity 里，我们只写扫描逻辑。不要考虑复杂的 ViewModel，直接在 Activity 里写，目标是在 Logcat 里打印出扫描到的设备名字。

Kotlin

// 在你的 MainActivity.kt 里
import com.juul.kable.Scanner
import kotlinx.coroutines.flow.catch
import kotlinx.coroutines.flow.onCompletion
import kotlinx.coroutines.launch
// ... 其他 import

class MainActivity : AppCompatActivity() {
// 在 Activity 范围内创建一个协程作用域
private val scope = lifecycleScope

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // 检查并请求权限的代码（这里省略，但实际项目中必须有）
        // ...

        val scanButton: Button = findViewById(R.id.scan_button)
        scanButton.setOnClickListener {
            startBleScan()
        }
    }

    private fun startBleScan() {
        val scanner = Scanner()
        scope.launch {
            Log.d("BluetoothApp", "开始扫描...")
            scanner.advertisements
                .catch { cause -> Log.e("BluetoothApp", "扫描出错: $cause") }
                .onCompletion { Log.d("BluetoothApp", "扫描完成。") }
                .collect { advertisement ->
                    // 过滤掉没有名字的设备
                    if (!advertisement.name.isNullOrBlank()) {
                        Log.d("BluetoothApp", "发现设备: ${advertisement.name} (${advertisement.address})")
                    }
                }
        }
    }
}
当你点击按钮，能在 Logcat 看到设备列表时，恭喜你，你已经完成了最难的一步！ 你已经成功地与手机的蓝牙硬件交互了。