### Sugar ORM
0. Disable instant run in android studio.
File | Settings | Build, Execution, Deployment | Instant Run

I. Gradle:

```
    implementation 'com.android.support.constraint:constraint-layout:1.1.3'
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile 'com.android.support:support-v4:24.2.0'
    // Important - the CameraSource implementation in this project requires version 8.1 or higher.
    compile 'com.google.android.gms:play-services-vision:9.4.0+'
    compile 'com.android.support:design:24.2.0'
    compile 'com.github.satyan:sugar:1.4'
```

II. Edit Manifest.xml


**IMPORTANT !!!!**

**Replace DOMAIN_PACKAGE_NAME value with your company domain in reverse and the app name**

**Replace DATABASE with your database name.**

Otherwise Sugar ORM wont work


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
import com.orm.SugarRecord;
public class Book extends SugarRecord {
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

### CRUD WITH SUGAR

**Create a Record:**
```
Book book = new Book("Hamlet", "First Edition");
book.save();
```

**Update a Record:**
```
Book book = Book.findById(Book.class, 1);
if (book != null){
   book.edition = "Second";
   book.save();
}
```
or
```
List<Book> scopeBooks = Book.find(Book.class, "title = ? and edition = ?", "Hamlet", "First Edition");
for (Book currentBook:scopeBooks){
  currentBook.edition="Second";
  currentBook.save();
}
```
**Delete a Record:**
```
Book book = Book.findById(Book.class, 1);
book.delete();
```

**Delete All Records**
```
 Book.deleteAll(Book.class);
```

**List all elements:**
```
List<Book> books = Book.listAll(Book.class);
for (Book currentBook:books){
    Log.d("Info",currentBook.getTitle());
    Log.d("Info",currentBook.getEdition());
}
```

Query
```
List<Book> myQuerybooks = Book.findWithQuery(Book.class, "Select * from Book where title = ?", "Hamlet");
for (Book currentBook:myQuerybooks){
    Log.d("Info",currentBook.getTitle());
    Log.d("Info",currentBook.getEdition());
}
```