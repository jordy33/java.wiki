## Books CRUD

_Disable instant run in android studio._

File | Settings | Build, Execution, Deployment | Instant Run

I. Gradle:

```
    implementation 'com.android.support.constraint:constraint-layout:1.1.3'
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile 'com.android.support:support-v4:24.2.0'
    compile 'com.android.support:appcompat-v7:24.1.1'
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
        .
        .
        .
        .
        android:name="com.orm.SugarApp"
        >
        <meta-data
            android:name="DATABASE"
            android:value="books.db" />
        <meta-data
            android:name="VERSION"
            android:value="2" />
        <meta-data
            android:name="QUERY_LOG"
            android:value="true" />
        <meta-data
            android:name="DOMAIN_PACKAGE_NAME"
            android:value="mx.com.madd.Books" />

        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
```
### 1.Create a project with an application name: Books.
_With an Empty activity (MainActivity)._

### 2.Modify activity_main.xml with the following:
```
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/activity_main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <android.support.v7.widget.RecyclerView
        android:id="@+id/books_recycler"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:orientation="vertical"
        android:scrollbars="none" />

</RelativeLayout>
```

### 3.Create class Book and insert the following:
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

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public String getEdition() {
        return edition;
    }

    public void setEdition(String edition) {
        this.edition = edition;
    }
}
```

### 4.Create BooksAdapter.java
```
import android.content.Context;
import android.support.v7.widget.RecyclerView;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;

import java.util.List;

public class BooksAdapter extends RecyclerView.Adapter<BooksViewHolder> {
    private Context context;
    private List<Book> bookObject;

    public BooksAdapter(Context context, List<Book> bookObject) {
        this.context = context;
        this.bookObject = bookObject;
    }

    @Override
    public BooksViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        View layoutView = LayoutInflater.from(parent.getContext()).inflate(R.layout.books_layout, parent, false);
        return new BooksViewHolder(layoutView);
    }

    @Override
    public void onBindViewHolder(BooksViewHolder holder, int position) {
        final Book currentBook = bookObject.get(position);
        holder.bookTitle.setText(currentBook.getTitle());
        holder.bookEdition.setText(currentBook.getEdition());

    }

    @Override
    public int getItemCount() {
        return bookObject.size();
    }

}
```

### 5.Create BooksViewHolder.java

```
import android.support.v7.widget.RecyclerView;
import android.view.View;
import android.widget.TextView;

public class BooksViewHolder extends RecyclerView.ViewHolder {
    public TextView bookTitle;
    public TextView bookEdition;
    public View mItemView;


    public BooksViewHolder(View itemView) {
        super(itemView);
        mItemView = itemView;
        bookTitle = (TextView)itemView.findViewById(R.id.book_title);
        bookEdition = (TextView)itemView.findViewById(R.id.book_edition);
    }
}
```

### 6.Create BooksTouchListener
```
import android.content.Context;
import android.support.v7.widget.RecyclerView;
import android.view.GestureDetector;
import android.view.MotionEvent;
import android.view.View;

public class BooksTouchListener implements RecyclerView.OnItemTouchListener {

    OnItemClickListener mListener;

    public interface OnItemClickListener {
        public void onItemClick(View view, int position);
    }

    GestureDetector mGestureDetector;

    public BooksTouchListener(Context context, OnItemClickListener listener) {
        mListener = listener;
        mGestureDetector = new GestureDetector(context, new GestureDetector.SimpleOnGestureListener() {
            @Override
            public boolean onSingleTapUp(MotionEvent e) {
                return true;
            }
        });
    }

    @Override
    public boolean onInterceptTouchEvent(RecyclerView view, MotionEvent e) {
        View childView = view.findChildViewUnder(e.getX(), e.getY());
        if (childView != null && mListener != null && mGestureDetector.onTouchEvent(e)) {
            mListener.onItemClick(childView, view.getChildAdapterPosition(childView));
        }
        return false;
    }

    @Override
    public void onTouchEvent(RecyclerView view, MotionEvent motionEvent) {
    }

    @Override
    public void onRequestDisallowInterceptTouchEvent(boolean disallowIntercept) {

    }
}
```
Add greenbook.png from images to the following directory:
```
⁨app⁩ ▸ ⁨src⁩ ▸ ⁨main⁩ ▸ ⁨res⁩ ▸ ⁨drawable⁩
```
**Important do not use drawable-v24 directory**

IN res directory go to layout. Right click New-Layout-Resource-file and create books_layout.xml
Insert the following code:
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:card_view="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_marginBottom="4dp"
    android:layout_marginTop="4dp"
    android:gravity="center"
    android:orientation="vertical"
    android:padding="8dp">

    <RelativeLayout
        android:layout_width="match_parent"
        android:padding="10dp"
        android:layout_height="wrap_content">

        <ImageView
            android:id="@+id/fImage"
            android:layout_width="60dp"
            android:layout_height="60dp"
            android:adjustViewBounds="true"
            android:contentDescription="@string/app_name"
            android:src="@drawable/greenbook" />

        <TextView
            android:id="@+id/book_title"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_alignParentTop="true"
            android:layout_marginLeft="15dp"
            android:layout_toRightOf="@+id/fImage"
            android:text="Hamlet"
            android:textColor="#212121"
            android:textSize="24dp" />

        <TextView
            android:id="@+id/book_edition"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_alignLeft="@+id/book_title"
            android:layout_below="@+id/book_title"
            android:text="First"
            android:textSize="20dp"
            android:textStyle="normal|italic" />
    </RelativeLayout>
</LinearLayout>
```

### 7. Add folder menu in res and add menu_main.xml
_Add the following:_
```
<menu xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    tools:context="mx.com.madd.dwimroad.SettingsActivity">
    <item
        android:id="@+id/action_add"
        android:orderInCategory="100"
        app:showAsAction="always"
        android:icon="@drawable/plus48x48"
        android:title="Go Back"/>
</menu>
```
### 8 Add new Empty Activity BooksAddActivity
_Edit activity_books_add.xml and insert the following:_
```
<?xml version="1.0" encoding="utf-8"?>
<android.support.constraint.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <TextView
        android:id="@+id/textView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="16dp"
        android:layout_marginLeft="16dp"
        android:layout_marginTop="28dp"
        android:text="Title:"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <TextView
        android:id="@+id/textView2"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="16dp"
        android:layout_marginLeft="16dp"
        android:layout_marginTop="56dp"
        android:layout_marginEnd="8dp"
        android:layout_marginRight="8dp"
        android:text="Edition:"
        app:layout_constraintEnd_toStartOf="@+id/edition"
        app:layout_constraintHorizontal_bias="0.0"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/textView" />

    <EditText
        android:id="@+id/title"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginLeft="8dp"
        android:layout_marginTop="16dp"
        android:layout_marginEnd="8dp"
        android:layout_marginRight="8dp"
        android:ems="10"
        android:inputType="textPersonName"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toEndOf="@+id/textView"
        app:layout_constraintTop_toTopOf="parent" />

    <EditText
        android:id="@+id/edition"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="24dp"
        android:layout_marginEnd="60dp"
        android:layout_marginRight="60dp"
        android:ems="10"
        android:inputType="textPersonName"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/title" />

    <Button
        android:id="@+id/create"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginLeft="8dp"
        android:layout_marginEnd="8dp"
        android:layout_marginRight="8dp"
        android:layout_marginBottom="8dp"
        android:onClick="addBook"
        android:text="Add Book"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent" />

</android.support.constraint.ConstraintLayout>
```
### 9.Modify BooksAddActivity.java
_Insert the following_
```
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.EditText;
import android.widget.Toast;

public class BooksAddActivity extends AppCompatActivity {
    EditText title;
    EditText edition;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_books_add);
        title = (EditText) findViewById(R.id.title);
        edition = (EditText) findViewById(R.id.edition);
    }

    public void addBook (View v){
        String mytitle =  title.getText().toString();
        String myedition =  edition.getText().toString();
        if (mytitle.length()>0 && myedition.length()>0){
            Book book = new Book(mytitle, myedition);
            book.save();
            Toast.makeText(this, "Record created", Toast.LENGTH_LONG).show();
            title.setText("");
            edition.setText("");
            finish();
        }


    }
}

```
### 10.Modify MainActivity.java
_Insert the following:_
```
import android.content.Context;
import android.content.DialogInterface;
import android.content.Intent;
import android.os.Bundle;
import android.support.v7.app.AlertDialog;
import android.support.v7.app.AppCompatActivity;
import android.support.v7.widget.GridLayoutManager;
import android.support.v7.widget.RecyclerView;
import android.view.Menu;
import android.view.MenuItem;
import android.util.Log;
import android.view.View;


import java.util.List;

public class MainActivity extends AppCompatActivity {
    Context context;
    private RecyclerView recyclerView;
    BooksAdapter mAdapter;
    String msg = "Info";
    int pointer;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        recyclerView = (RecyclerView)findViewById(R.id.books_recycler);

        GridLayoutManager mGrid = new GridLayoutManager(this, 1);
        recyclerView.setLayoutManager(mGrid);
        recyclerView.setHasFixedSize(true);

        List<Book> books = Book.listAll(Book.class);
        mAdapter = new BooksAdapter(this, books);
        recyclerView.setAdapter(mAdapter);

        //Listener
        recyclerView.addOnItemTouchListener(new BooksTouchListener(getApplicationContext(), new BooksTouchListener.OnItemClickListener() {
            @Override
            public void onItemClick(View view, int position) {
                //Place item click action here
                pointer=position;
                AlertDialog alertDialog = new AlertDialog.Builder(MainActivity.this).create();
                alertDialog.setTitle("Delete entry");
                alertDialog.setMessage("Are you sure you want to delete this entry?");
                pointer=position;
                alertDialog.setButton(AlertDialog.BUTTON_NEGATIVE, "NO",
                        new DialogInterface.OnClickListener() {
                            public void onClick(DialogInterface dialog, int which) {
                                dialog.dismiss();
                            }
                        });
                alertDialog.setButton(AlertDialog.BUTTON_POSITIVE, "YES",
                        new DialogInterface.OnClickListener() {
                            public void onClick(DialogInterface dialog, int which) {
                                Book book = Book.findById(Book.class, pointer);
                                book.delete();
                                List<Book> books = Book.listAll(Book.class);
                                mAdapter = new BooksAdapter(context, books);
                                mAdapter.notifyDataSetChanged();
                                recyclerView.setAdapter(mAdapter);
                                dialog.dismiss();
                            }
                        });
                alertDialog.show();
                //
            }
        }));

    }


    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        // Inflate the menu; this adds items to the action bar if it is present.
        getMenuInflater().inflate(R.menu.menu_main, menu);
        return true;
    }

    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        // Handle action bar item clicks here. The action bar will
        // automatically handle clicks on the Home/Up button, so long
        // as you specify a parent activity in AndroidManifest.xml.
        int id = item.getItemId();

        //noinspection SimplifiableIfStatement
        if (id == R.id.action_add) {
            Log.d("INFO", "settings tapped: ");
            startActivity(new Intent(getApplicationContext(), BooksAddActivity.class));
            return true;
        }
        return super.onOptionsItemSelected(item);
    }


    /** Called when the activity has become visible. */
    @Override
    protected void onResume() {
        super.onResume();
        Log.d(msg, "The onResume() event");
        List<Book> books = Book.listAll(Book.class);
        mAdapter = new BooksAdapter(this, books);
        mAdapter.notifyDataSetChanged();
        recyclerView.setAdapter(mAdapter);

    }
}
```

