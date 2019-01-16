### Android RecyclerView with OnItemClickListener

In gradle:

```
implementation 'com.android.support:recyclerview-v7:28.0.0'
```

**Creating Layouts**

Open the activity_main.xml, This is where we are going to create recyclerview.
Copy and Past the code below in it.
```
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
xmlns:app="http://schemas.android.com/apk/res-auto"
xmlns:tools="http://schemas.android.com/tools"
android:layout_width="match_parent"
android:layout_height="match_parent"
tools:context=".MainActivity">
<android.support.v7.widget.RecyclerView
    android:id="@+id/recyclerView"
    android:layout_width="match_parent"
    android:layout_height="wrap_content">
</android.support.v7.widget.RecyclerView>
</RelativeLayout>
```
**Create another Layout Resource file for holding RecyclerView data.**
```
Right click layout => New => Layout Resource File and name it fruits_list_data.
```
Copy and Paste the code below to your fruits_list_data file.

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    android:orientation="vertical"
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:focusable="true"
    android:clickable="true"
    android:foreground="?android:attr/selectableItemBackground"
    >
    <RelativeLayout
        android:layout_width="match_parent"
        android:padding="10dp"
        android:layout_height="wrap_content">
        <ImageView
            android:id="@+id/fImage"
            android:layout_width="60dp"
            android:layout_height="60dp"
            android:src="@drawable/apple"
            />

        <TextView
            android:id="@+id/fname"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_alignParentTop="true"
            android:layout_marginStart="15dp"
            android:layout_toEndOf="@+id/fImage"
            android:text="Apple"
            android:textColor="#212121"
            android:textSize="24dp" />

        <TextView
            android:id="@+id/fdesc"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_alignStart="@+id/fname"
            android:layout_below="@+id/fname"
            android:text="Malus Domenstica"
            android:textSize="20dp"
            android:textStyle="normal|italic" />
    </RelativeLayout>
</LinearLayout>
```
**Adding fruit images**
```
Download fruit images from this repository.
copy to res/drawable
```

**Creating Model class**

Create a new java class and name it Fruits, This class will be used for storing and getting our RecyclerView Items.

Copy and Paste the code below in Fruits.java class
```
public class Fruits {
    String name,desc;
    int image;

    public Fruits(String name, String desc, int image) {
        this.name = name;
        this.desc = desc;
        this.image = image;
    }

    public String getName() {
        return name;
    }

    public String getDesc() {
        return desc;
    }

    public int getImage() {
        return image;
    }
}
```

**Creating RecyclerView Adapter**

*Create a new class and name it FruitAdapter.

*This class extends RecyclerView Adapter and also manages and displays our data.

*This class have 3 method.

*The first method is onCreateViewHolder which typically set the view which is used to display data.

*The second method is onBindViewHolder which needs to fetch appropriate data and use it to fill the view holder layout.

*The third method is getItemCount which return the size the of the items.

Copy and Paste the code below inside your FruitAdapter class .

```
import android.content.Context;
import android.support.v7.widget.RecyclerView;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.ImageView;
import android.widget.TextView;

import java.util.List;

public class FruitAdapter extends RecyclerView.Adapter<FruitAdapter.FruitViewHolder> {


    Context context;
    private List<Fruits> fruitsList;

    public FruitAdapter(Context context, List fruitsList) {
        this.context = context;
        this.fruitsList = fruitsList;
    }


    @Override
    public FruitViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        //inflate our view holder
        LayoutInflater inflater = LayoutInflater.from(context);
        View view1 = inflater.inflate(R.layout.fruits_list_data,null);
        return new FruitViewHolder(view1);
    }

    @Override
    public void onBindViewHolder(FruitViewHolder holder, int position) {

        Fruits fruits = fruitsList.get(position);
        holder.fName.setText(fruits.getName());
        holder.fDesc.setText(fruits.getDesc());
        holder.fImage.setImageDrawable(context.getResources().getDrawable(fruits.getImage()));
    }

    @Override
    public int getItemCount() {
        return fruitsList.size();
    }

    public class FruitViewHolder extends RecyclerView.ViewHolder {
        TextView fName,fDesc;
        ImageView fImage;


        public FruitViewHolder(View itemView) {
            super(itemView);
            fName = itemView.findViewById(R.id.fname);
            fDesc = itemView.findViewById(R.id.fdesc);
            fImage = itemView.findViewById(R.id.fImage);

        }
    }
}
```

* Now we need to set this Adapter to our recyclerView that we had created.

*Set FruitAdapter to recyclerView

* Open your MainActivity class.

Copy and Paste the code below in your MainActivity.java file.
```
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.support.v7.widget.DividerItemDecoration;
import android.support.v7.widget.LinearLayoutManager;
import android.support.v7.widget.RecyclerView;
import android.view.View;
import android.widget.Toast;

import java.util.ArrayList;
import java.util.List;

public class MainActivity extends AppCompatActivity {
    RecyclerView recyclerView;
    List fruitsList;

    //Array of fruits names
    String[] names={"Apple","Strawberry","Pomegranates","Oranges","Watermelon","Bananas","Kiwi","Tomato","Grapes"};
    //Array of fruits desc
    String[] sntfNames={"Malus Domestica","Fragaria Ananassa ","Punica Granatum","Citrus Sinensis","Citrullus Vulgaris","Musa Acuminata","Actinidia Deliciosa","Solanum Lycopersicum","Vitis vinifera"};

    //Array of fruits images
    int[] image ={R.drawable.apple,R.drawable.strawberry,R.drawable.pomegranates,R.drawable.oranges,R.drawable.watermelon,R.drawable.banana,R.drawable.kiwi,R.drawable.tomato,R.drawable.grapes};


    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        //finding views
        recyclerView = findViewById(R.id.recyclerView);
        recyclerView.setHasFixedSize(true);

        //item decorator to separate the items
        recyclerView.addItemDecoration(new DividerItemDecoration(this,DividerItemDecoration.VERTICAL));

        //setting layout
        recyclerView.setLayoutManager(new LinearLayoutManager(this));

        //initialize fruits list
        fruitsList = new ArrayList<>();

        //method to load fruits
        loadfruits();

        //onItemClickListener
        recyclerView.addOnItemTouchListener(new FruitTouchListener(getApplicationContext(), new FruitTouchListener.OnItemClickListener() {
            @Override
            public void onItemClick(View view, int position) {
                //Place item click action here
                Toast.makeText(getApplicationContext(),"You clicked "+names[position],Toast.LENGTH_SHORT).show();
            }
        }));

    }
    private void loadfruits() {

        for(int i=0; i<names.length;i++) {

            fruitsList.add(new Fruits(names[i], sntfNames[i], image[i]));
        }

        FruitAdapter adapter = new FruitAdapter(this,fruitsList);
        recyclerView.setAdapter(adapter);

    }
}

```

*The code will set our FruitAdapter to recyclerView and also set OnItemClickListener.

*Finally Create FruitTouchListener class that will enable us to perform some actions when an item is clicked.

*Creating FruitTouchListener

*Create a class and name it FruitTouchListener.

Copy and paste the code below in it.
```
import android.content.Context;
import android.support.v7.widget.RecyclerView;
import android.view.GestureDetector;
import android.view.MotionEvent;
import android.view.View;

public class FruitTouchListener implements RecyclerView.OnItemTouchListener {

    OnItemClickListener mListener;

    public interface OnItemClickListener {
        public void onItemClick(View view, int position);
    }

    GestureDetector mGestureDetector;

    public FruitTouchListener(Context context, OnItemClickListener listener) {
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