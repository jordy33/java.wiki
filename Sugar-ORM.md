### Sugar ORM

I. Gradle:

```
compile 'com.github.satyan:sugar:1.4'
```

II. Edit Manifest.xml
Replace DOMAIN_PACKAGE_NAME value with your company domain in reverse and the app name:
Replace DATABASE with your database name.
```
<application
        android:name="com.orm.SugarApp"
        >
        <meta-data
            android:name="DATABASE"
            android:value="jupiter.db" />
        <meta-data
            android:name="VERSION"
            android:value="2" />
        <meta-data
            android:name="QUERY_LOG"
            android:value="true" />
        <meta-data
            android:name="DOMAIN_PACKAGE_NAME"
            android:value="mx.com.madd.MyAppName" />

        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
```

III. Create Class for Table inherit from SugarRecord

**Note: Please retain the default constructor.**
```
public class Book extends SugarRecord< {
  String title;
  String edition;

  public Book(){
  }

  public Book(String title, String edition){
    this.title = title;
    this.edition = edition;
  }
}
```
