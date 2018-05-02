### 引入

```java
allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
  
  dependencies {
	        compile 'com.github.bifan-wei:HwTxtReader:V1.3.2' 最新版本号查看release
	}
```

### 在你的主工程，记得添加以下权限<br>
```java
 <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
  <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
```
<br><br>
### 添加HwTxtPlayActivity<br>
```java
 <activity
     android:name="com.hw.txtreaderlib.ui.HwTxtPlayActivity"
     android:theme="@style/HwTxtFullScreen"></activity>
```
<br><br>
### 通过以下方法播放文件：<br>
```java
 HwTxtPlayActivity.loadTxtFile(this, FilePath);//传递一个文件路径
 HwTxtPlayActivity.loadTxtFile(this, FilePath,"testName");//传递一个文件路径、文件显示名称
```
<br><br>
