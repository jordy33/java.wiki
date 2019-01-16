### Sugar ORM Example

**Create a new project with an empty activity.**

Edit Manifest
```
android:name="com.orm.SugarApp"
```
and the meta-data
```
<meta-data
            android:name="DATABASE"
            android:value="sugar.db" />
        <meta-data
            android:name="VERSION"
            android:value="2" />
        <meta-data
            android:name="QUERY_LOG"
            android:value="true" />
        <meta-data
            android:name="DOMAIN_PACKAGE_NAME"
            android:value="mx.com.madd.your_app_name" />
```

### Create Table Class:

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
Modify the activity_main.xml with the following code:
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
        android:layout_marginBottom="8dp"
        android:onClick="create"
        android:text="Create"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent" />

    <Button
        android:id="@+id/read"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginLeft="8dp"
        android:layout_marginBottom="8dp"
        android:onClick="read"
        android:text="Read"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toEndOf="@+id/create" />

    <Button
        android:id="@+id/update"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginLeft="8dp"
        android:layout_marginBottom="8dp"
        android:onClick="update"
        android:text="Update"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toEndOf="@+id/read" />

    <Button
        android:id="@+id/delete"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginLeft="8dp"
        android:layout_marginEnd="8dp"
        android:layout_marginRight="8dp"
        android:layout_marginBottom="8dp"
        android:onClick="delete"
        android:text="Delete"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toEndOf="@+id/update" />
</android.support.constraint.ConstraintLayout>
```
**Modify the MainActivity**
```
import android.content.Intent;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.EditText;
import android.widget.Toast;

import java.util.List;

public class MainActivity extends AppCompatActivity {

    EditText title;
    EditText edition;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        title = (EditText) findViewById(R.id.title);
        edition = (EditText) findViewById(R.id.edition);
    }

    public void create (View v){
        String mytitle =  title.getText().toString();
        String myedition =  edition.getText().toString();
        if (mytitle.length()>0 && myedition.length()>0){
            Book book = new Book(mytitle, myedition);
            book.save();
            Toast.makeText(this, "Record created", Toast.LENGTH_LONG).show();
            title.setText("");
            edition.setText("");
        }
    }

    public void read (View v){
        Intent intent = new Intent(this, BooksListActivity.class);
        startActivity(intent);
    }

    public void update (View v){
        String mytitle =  title.getText().toString();
        String myedition =  edition.getText().toString();
        List<Book> scopeBooks = Book.find(Book.class, "title = ? and edition = ?", mytitle, myedition);
        for (Book currentBook:scopeBooks){
            currentBook.title=currentBook.title+ " * ";
            currentBook.save();
            Toast.makeText(this, "Record found and updated", Toast.LENGTH_LONG).show();
        }
        title.setText("");
        edition.setText("");
    }

    public void delete (View v){
        Book.deleteAll(Book.class);
        Toast.makeText(this, "All Records deleted", Toast.LENGTH_LONG).show();
    }
}

```
### Create a new empty Activity. Use the name BooksListActivity:
Modify the activity_book_list.xml in res/layout with the following code:
```
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
xmlns:tools="http://schemas.android.com/tools"
android:id="@+id/activity_main"
android:layout_width="match_parent"
android:layout_height="match_parent"
tools:context=".BooksListActivity">

<android.support.v7.widget.RecyclerView
    android:id="@+id/books_recycler"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:scrollbars="none" />

</RelativeLayout>
```
### Modify BooksListActivity.java with the following code:
```
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.support.v7.widget.GridLayoutManager;
import android.support.v7.widget.RecyclerView;
import android.view.View;
import android.widget.Toast;

import java.util.List;

public class BooksListActivity extends AppCompatActivity {
    private RecyclerView recyclerView;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_book_list);
        recyclerView = (RecyclerView)findViewById(R.id.books_recycler);

        GridLayoutManager mGrid = new GridLayoutManager(this, 1);
        recyclerView.setLayoutManager(mGrid);
        recyclerView.setHasFixedSize(true);

        List<Book> books = Book.listAll(Book.class);
        BooksAdapter mAdapter = new BooksAdapter(this, books);
        recyclerView.setAdapter(mAdapter);

        //Listener
        recyclerView.addOnItemTouchListener(new BooksTouchListener(getApplicationContext(), new BooksTouchListener.OnItemClickListener() {
            @Override
            public void onItemClick(View view, int position) {
                //Place item click action here
                List<Book> books = Book.listAll(Book.class);
                Toast.makeText(getApplicationContext(),"You clicked: "+books.get(position).getTitle(),Toast.LENGTH_SHORT).show();
            }
        }));

    }
}

```

### Create BooksAdapter.java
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
### Create BooksListActivity.java
```
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.support.v7.widget.GridLayoutManager;
import android.support.v7.widget.RecyclerView;
import android.view.View;
import android.widget.Toast;

import java.util.List;

public class BooksListActivity extends AppCompatActivity {
    private RecyclerView recyclerView;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_book_list);
        recyclerView = (RecyclerView)findViewById(R.id.books_recycler);

        GridLayoutManager mGrid = new GridLayoutManager(this, 1);
        recyclerView.setLayoutManager(mGrid);
        recyclerView.setHasFixedSize(true);

        List<Book> books = Book.listAll(Book.class);
        BooksAdapter mAdapter = new BooksAdapter(this, books);
        recyclerView.setAdapter(mAdapter);

        //Listener
        recyclerView.addOnItemTouchListener(new BooksTouchListener(getApplicationContext(), new BooksTouchListener.OnItemClickListener() {
            @Override
            public void onItemClick(View view, int position) {
                //Place item click action here
                List<Book> books = Book.listAll(Book.class);
                Toast.makeText(getApplicationContext(),"You clicked: "+books.get(position).getTitle(),Toast.LENGTH_SHORT).show();
            }
        }));

    }
}
```

### Create BooksViewHolder.java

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

### Create BooksTouchListener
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