Welcome to the mycard wiki!

1. httpclient在android6.0放弃使用，如果要继续使用，在app gradle里添加
android {
   xxxx
   useLibrary 'org.apache.http.legacy'
}

2. 与Flask服务器连接时，请添加internet权限，在manifest.xml里添加：
<uses-permission android:name="android.permission.INTERNET" />
