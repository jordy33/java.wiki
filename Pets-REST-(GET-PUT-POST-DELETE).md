### Pets

### Turbogears code:
```
from tg import RestController
from tg import expose
from pythonmercuryms.model import DBSession
from pythonmercuryms.model.tables import Pets
__all__ = ['PetsController']


class PetsController(RestController):

    @expose('json')
    def get_all(self):
        pets=[]
        allrecords = DBSession.query(Pets).all()
        for item in allrecords:
            pets.append(dict(id=item.id,name=item.name,breed=item.breed))

        return dict(pets=pets)


    @expose('json')
    def put(self, name,breed,id):
        query = DBSession.query(Pets).filter_by(id=int(id)).first()
        if query is not None:
            query.name = name
            query.breed = breed
            DBSession.flush()
        print("PUT Name: {} Breed: {} id:".format(name,breed,id))
        return dict(name=name,breed=breed,id=id)

    @expose('json')
    def post(self, name,breed):
        newitem = Pets()
        newitem.name = name
        newitem.breed = breed
        DBSession.add(newitem)
        DBSession.flush()
        print("Post Name: {} Breed: {}".format(name, breed))
        return dict(name=name, breed=breed,id=newitem.id)

    @expose('json')
    def post_delete(self, id):
        query = DBSession.query(Pets).filter_by(id=int(id)).first()
        if query is not None:
            DBSession.delete(query)
            DBSession.flush()
        print("DELETE Id: {} ".format(id))
        return dict(id=id)
```

### Tables:
```
class Pets(DeclarativeBase):
    __tablename__ = 'pets'
    id = Column(Integer, primary_key=True)
    name = Column(Unicode(16), default=u'', nullable=False)
    breed = Column(Unicode(16), default=u'', nullable=False)
```

### Add to the Manifest:
```
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

### Create class HttpGet
```
import android.content.Context;
import android.net.ConnectivityManager;
import android.net.NetworkInfo;
import android.os.AsyncTask;
import android.util.Log;

import org.json.JSONObject;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.net.HttpURLConnection;
import java.net.URL;

public class HttpGet extends AsyncTask<Void, Void, String> {
    private OnEventListener<JSONObject> mCallBack;
    Context mContext;
    public String urldata;
    public Exception mException;

    public HttpGet(String urlparam,Context context, OnEventListener callback) {
        mCallBack = callback;
        mContext = context;
        urldata=urlparam;
    }
    @Override
    protected String doInBackground(Void... params) {
        // These two need to be declared outside the try/catch
        // so that they can be closed in the finally block.
        HttpURLConnection urlConnection = null;
        BufferedReader reader = null;
        Log.d("INFO","Executing in background<<<<<<<<<<");
        // Will contain the raw JSON response as a string.
        String JsonStr = null;

        if(haveNetworkConnection(mContext)){
            try {
                URL url = new URL(urldata);
                Log.d("INFO",url.toString());
                urlConnection = (HttpURLConnection) url.openConnection();
                urlConnection.setRequestMethod("GET");
                urlConnection.setConnectTimeout(10000); //set timeout to 5 seconds
                urlConnection.connect();
                // Read the input stream into a String
                InputStream inputStream = urlConnection.getInputStream();
                StringBuffer buffer = new StringBuffer();
                if (inputStream == null) {
                    // Nothing to do.
                    return null;
                }
                reader = new BufferedReader(new InputStreamReader(inputStream));
                String line;
                while ((line = reader.readLine()) != null) {
                    // Since it's JSON, adding a newline isn't necessary (it won't affect parsing)
                    // But it does make debugging a *lot* easier if you print out the completed
                    // buffer for debugging.
                    buffer.append(line + "\n");
                }

                if (buffer.length() == 0) {
                    // Stream was empty.  No point in parsing.
                    return null;
                }
                JsonStr = buffer.toString();

                return JsonStr;
            } catch (Exception e) {
                Log.e("PlaceholderFragment", "Error ", e);
                // If the code didn't successfully get the data, there's no point in attemping
                // to parse it.
                mException = e;
                return null;
            } finally{
                if (urlConnection != null) {
                    urlConnection.disconnect();
                }
                if (reader != null) {
                    try {
                        reader.close();
                    } catch (final IOException e) {
                        Log.e("PlaceholderFragment", "Error closing stream", e);
                    }
                }
            }
        }
        else {
            mException=new Exception("No Internet!");
            return null;
        }
    }

    @Override
    protected void onPostExecute(String response) {
        super.onPostExecute(response);
        Log.d("INFO","Callback:"+mCallBack);

        if (mCallBack != null) {
            if (mException == null) {
                JSONObject obj=null;
                JSONObject errorjson=null;
                try {
                    String errorstring = "{\"Error\":\"Could not parse malformed JSON\"}";
                    errorjson = new JSONObject(errorstring);
                }
                catch(Throwable t)
                {Log.e("My App", "Could not parse malformed ERORR JSON");}
                try {
                    obj = new JSONObject(response);
                } catch (Throwable t) {
                    Log.e("My App", "Could not parse malformed JSON:" );
                    mCallBack.onFailure(mException);
                }
                mCallBack.onSuccess(obj);
                Log.d("INFO","Callback Sucess");
            }
        } else {
            Log.d("INFO","Callback Failure:");
            mCallBack.onFailure(mException);
        }
    }
    private boolean haveNetworkConnection(Context context) {
        boolean haveConnectedWifi = false;
        boolean haveConnectedMobile = false;

        ConnectivityManager cm = (ConnectivityManager) context.getSystemService(Context.CONNECTIVITY_SERVICE);
        NetworkInfo[] netInfo = cm.getAllNetworkInfo();
        for (NetworkInfo ni : netInfo) {
            if (ni.getTypeName().equalsIgnoreCase("WIFI"))
                if (ni.isConnected())
                    haveConnectedWifi = true;
            if (ni.getTypeName().equalsIgnoreCase("MOBILE"))
                if (ni.isConnected())
                    haveConnectedMobile = true;
        }
        return haveConnectedWifi || haveConnectedMobile;
    }

}

```
### Create Class HttpPost
```
import android.content.Context;
import android.net.ConnectivityManager;
import android.net.NetworkInfo;
import android.os.AsyncTask;
import android.util.Log;

import org.json.JSONObject;

import java.io.BufferedInputStream;
import java.io.BufferedReader;
import java.io.DataOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.io.OutputStreamWriter;
import java.net.HttpURLConnection;
import java.net.URL;
import java.nio.charset.StandardCharsets;
import java.util.Map;

public class HttpPost extends AsyncTask<Void, Void, String> {
    private OnEventListener<JSONObject> mCallBack;
    Context mContext;
    public String urldata;
    public Exception mException;
    String postData;

    public HttpPost(String urlparam,String postData,Context context, OnEventListener callback) {
        mCallBack = callback;
        mContext = context;
        urldata=urlparam;
        if (postData != null) {
            this.postData = postData;
        }
    }
    @Override
    protected String doInBackground(Void... params) {
        // These two need to be declared outside the try/catch
        // so that they can be closed in the finally block.
        HttpURLConnection urlConnection = null;
        BufferedReader reader = null;
        Log.d("INFO","Executing in background<<<<<<<<<<");
        // Will contain the raw JSON response as a string.
        String JsonStr = null;

        if(haveNetworkConnection(mContext)){
            try {
                URL url = new URL(urldata);
                Log.d("INFO",url.toString());
                urlConnection = (HttpURLConnection) url.openConnection();
                urlConnection.setDoInput(true);
                urlConnection.setDoOutput(true);
                urlConnection.setRequestMethod( "POST" );
                urlConnection.setRequestProperty( "Content-Type", "application/x-www-form-urlencoded");
                urlConnection.setRequestProperty( "charset", "utf-8");
                String urlParameters  = postData;
                byte[] postData       = urlParameters.getBytes( StandardCharsets.UTF_8 );
                int    postDataLength = postData.length;

                urlConnection.setRequestProperty( "Content-Length", Integer.toString( postDataLength ));
                urlConnection.setUseCaches( false );
                try( DataOutputStream wr = new DataOutputStream( urlConnection.getOutputStream())) {
                    wr.write( postData );
                }

                int statusCode = urlConnection.getResponseCode();
                String response="";
                if (statusCode ==  200) {
                    Log.d("INFO","Status:"+statusCode);
                    InputStream inputStream = new BufferedInputStream(urlConnection.getInputStream());

                     response = convertInputStreamToString(inputStream);

                    // From here you can convert the string to JSON with whatever JSON parser you like to use
                    // After converting the string to JSON, I call my custom callback. You can follow this process too, or you can implement the onPostExecute(Result) method
                } else {
                    Log.d("INFO","Status:"+statusCode);
                    // Status code is not 200
                    // Do something to handle the error
                }

                JsonStr = response.toString();

                return JsonStr;
            } catch (Exception e) {
                Log.e("PlaceholderFragment", "Error ", e);
                // If the code didn't successfully get the data, there's no point in attemping
                // to parse it.
                mException = e;
                return null;
            } finally{
                if (urlConnection != null) {
                    urlConnection.disconnect();
                }
                if (reader != null) {
                    try {
                        reader.close();
                    } catch (final IOException e) {
                        Log.e("PlaceholderFragment", "Error closing stream", e);
                    }
                }
            }
        }
        else {
            mException=new Exception("No Internet!");
            return null;
        }
    }

    @Override
    protected void onPostExecute(String response) {
        super.onPostExecute(response);
        Log.d("INFO","Callback:"+mCallBack);

        if (mCallBack != null) {
            if (mException == null) {
                JSONObject obj=null;
                JSONObject errorjson=null;
                try {
                    String errorstring = "{\"Error\":\"Could not parse malformed JSON\"}";
                    errorjson = new JSONObject(errorstring);
                }
                catch(Throwable t)
                {Log.e("My App", "Could not parse malformed ERORR JSON");}
                try {
                    obj = new JSONObject(response);
                } catch (Throwable t) {
                    Log.e("My App", "Could not parse malformed JSON:" );
                    mCallBack.onFailure(mException);
                }
                mCallBack.onSuccess(obj);
                Log.d("INFO","Callback Sucess");
            }
        } else {
            Log.d("INFO","Callback Failure:");
            mCallBack.onFailure(mException);
        }
    }

    private String convertInputStreamToString(InputStream inputStream) {
        BufferedReader bufferedReader = new BufferedReader( new InputStreamReader(inputStream));
        StringBuilder sb = new StringBuilder();
        String line;
        try {
            while((line = bufferedReader.readLine()) != null) {
                sb.append(line);
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
        return sb.toString();
    }

    private boolean haveNetworkConnection(Context context) {
        boolean haveConnectedWifi = false;
        boolean haveConnectedMobile = false;

        ConnectivityManager cm = (ConnectivityManager) context.getSystemService(Context.CONNECTIVITY_SERVICE);
        NetworkInfo[] netInfo = cm.getAllNetworkInfo();
        for (NetworkInfo ni : netInfo) {
            if (ni.getTypeName().equalsIgnoreCase("WIFI"))
                if (ni.isConnected())
                    haveConnectedWifi = true;
            if (ni.getTypeName().equalsIgnoreCase("MOBILE"))
                if (ni.isConnected())
                    haveConnectedMobile = true;
        }
        return haveConnectedWifi || haveConnectedMobile;
    }

}

```

### Create Class HttpPut
```
import android.content.Context;
import android.net.ConnectivityManager;
import android.net.NetworkInfo;
import android.os.AsyncTask;
import android.util.Log;

import org.json.JSONObject;

import java.io.BufferedInputStream;
import java.io.BufferedReader;
import java.io.DataOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.io.OutputStreamWriter;
import java.net.HttpURLConnection;
import java.net.URL;
import java.nio.charset.StandardCharsets;
import java.util.Map;

public class HttpPut extends AsyncTask<Void, Void, String> {
    private OnEventListener<JSONObject> mCallBack;
    Context mContext;
    public String urldata;
    public Exception mException;
    String postData;

    public HttpPut(String urlparam,String postData,Context context, OnEventListener callback) {
        mCallBack = callback;
        mContext = context;
        urldata=urlparam;
        if (postData != null) {
            this.postData = postData;
        }
    }
    @Override
    protected String doInBackground(Void... params) {
        // These two need to be declared outside the try/catch
        // so that they can be closed in the finally block.
        HttpURLConnection urlConnection = null;
        BufferedReader reader = null;
        Log.d("INFO","Executing in background<<<<<<<<<<");
        // Will contain the raw JSON response as a string.
        String JsonStr = null;

        if(haveNetworkConnection(mContext)){
            try {
                URL url = new URL(urldata);
                Log.d("INFO",url.toString());
                urlConnection = (HttpURLConnection) url.openConnection();
                urlConnection.setDoInput(true);
                urlConnection.setDoOutput(true);
                urlConnection.setRequestMethod( "PUT" );
                urlConnection.setRequestProperty( "Content-Type", "application/x-www-form-urlencoded");
                urlConnection.setRequestProperty( "charset", "utf-8");
                String urlParameters  = postData;
                byte[] postData       = urlParameters.getBytes( StandardCharsets.UTF_8 );
                int    postDataLength = postData.length;

                urlConnection.setRequestProperty( "Content-Length", Integer.toString( postDataLength ));
                urlConnection.setUseCaches( false );
                try( DataOutputStream wr = new DataOutputStream( urlConnection.getOutputStream())) {
                    wr.write( postData );
                }

                int statusCode = urlConnection.getResponseCode();
                String response="";
                if (statusCode ==  200) {
                    Log.d("INFO","Status:"+statusCode);
                    InputStream inputStream = new BufferedInputStream(urlConnection.getInputStream());

                    response = convertInputStreamToString(inputStream);

                    // From here you can convert the string to JSON with whatever JSON parser you like to use
                    // After converting the string to JSON, I call my custom callback. You can follow this process too, or you can implement the onPostExecute(Result) method
                } else {
                    Log.d("INFO","Status:"+statusCode);
                    // Status code is not 200
                    // Do something to handle the error
                }

                JsonStr = response.toString();

                return JsonStr;
            } catch (Exception e) {
                Log.e("PlaceholderFragment", "Error ", e);
                // If the code didn't successfully get the data, there's no point in attemping
                // to parse it.
                mException = e;
                return null;
            } finally{
                if (urlConnection != null) {
                    urlConnection.disconnect();
                }
                if (reader != null) {
                    try {
                        reader.close();
                    } catch (final IOException e) {
                        Log.e("PlaceholderFragment", "Error closing stream", e);
                    }
                }
            }
        }
        else {
            mException=new Exception("No Internet!");
            return null;
        }
    }

    @Override
    protected void onPostExecute(String response) {
        super.onPostExecute(response);
        Log.d("INFO","Callback:"+mCallBack);

        if (mCallBack != null) {
            if (mException == null) {
                JSONObject obj=null;
                JSONObject errorjson=null;
                try {
                    String errorstring = "{\"Error\":\"Could not parse malformed JSON\"}";
                    errorjson = new JSONObject(errorstring);
                }
                catch(Throwable t)
                {Log.e("My App", "Could not parse malformed ERORR JSON");}
                try {
                    obj = new JSONObject(response);
                } catch (Throwable t) {
                    Log.e("My App", "Could not parse malformed JSON:" );
                    mCallBack.onFailure(mException);
                }
                mCallBack.onSuccess(obj);
                Log.d("INFO","Callback Sucess");
            }
        } else {
            Log.d("INFO","Callback Failure:");
            mCallBack.onFailure(mException);
        }
    }

    private String convertInputStreamToString(InputStream inputStream) {
        BufferedReader bufferedReader = new BufferedReader( new InputStreamReader(inputStream));
        StringBuilder sb = new StringBuilder();
        String line;
        try {
            while((line = bufferedReader.readLine()) != null) {
                sb.append(line);
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
        return sb.toString();
    }

    private boolean haveNetworkConnection(Context context) {
        boolean haveConnectedWifi = false;
        boolean haveConnectedMobile = false;

        ConnectivityManager cm = (ConnectivityManager) context.getSystemService(Context.CONNECTIVITY_SERVICE);
        NetworkInfo[] netInfo = cm.getAllNetworkInfo();
        for (NetworkInfo ni : netInfo) {
            if (ni.getTypeName().equalsIgnoreCase("WIFI"))
                if (ni.isConnected())
                    haveConnectedWifi = true;
            if (ni.getTypeName().equalsIgnoreCase("MOBILE"))
                if (ni.isConnected())
                    haveConnectedMobile = true;
        }
        return haveConnectedWifi || haveConnectedMobile;
    }

}

```

### Create Class OnEventListener
```
public interface OnEventListener<T> {
    public void onSuccess(T object);
    public void onFailure(Exception e);
}
```

### Create Class Pets
```
public class Pets {
    String id;
    String name;
    String breed;

    public Pets(String id, String name, String breed) {
        this.id = id;
        this.name = name;
        this.breed = breed;
    }

    public String getId() {
        return id;
    }

    public void setId(String id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getBreed() {
        return breed;
    }

    public void setBreed(String breed) {
        this.breed = breed;
    }
}

```

### Create Class Pets Adapter
```
import android.content.Context;
import android.support.v7.widget.RecyclerView;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;

import java.util.List;

public class PetsAdapter extends RecyclerView.Adapter<PetsViewHolder> {
    private Context context;
    private List<Pets> petsObject;

    public PetsAdapter(Context context, List<Pets> petsObject) {
        this.context = context;
        this.petsObject = petsObject;
    }

    @Override
    public PetsViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        View layoutView = LayoutInflater.from(parent.getContext()).inflate(R.layout.pets_layout, parent, false);
        return new PetsViewHolder(layoutView);
    }

    @Override
    public void onBindViewHolder(PetsViewHolder holder, int position) {
        final Pets currentPet = petsObject.get(position);
        holder.petsName.setText(currentPet.getName());
        holder.petsBreed.setText(currentPet.getBreed());

    }

    @Override
    public int getItemCount() {
        return petsObject.size();
    }

}
```
### Create Class PetsTouchListener
```
import android.content.Context;
import android.support.v7.widget.RecyclerView;
import android.view.GestureDetector;
import android.view.MotionEvent;
import android.view.View;

public class PetsTouchListener implements RecyclerView.OnItemTouchListener {

    OnItemClickListener mListener;

    public interface OnItemClickListener {
        public void onItemClick(View view, int position);
    }

    GestureDetector mGestureDetector;

    public PetsTouchListener(Context context, OnItemClickListener listener) {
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

### Create Class PetsViewHolder
```
import android.support.v7.widget.RecyclerView;
import android.view.View;
import android.widget.TextView;

public class PetsViewHolder extends RecyclerView.ViewHolder {
    public TextView petsName;
    public TextView petsBreed;
    public View mItemView;


    public PetsViewHolder(View itemView) {
        super(itemView);
        mItemView = itemView;
        petsName = (TextView)itemView.findViewById(R.id.petsName);
        petsBreed = (TextView)itemView.findViewById(R.id.petsBreed);
    }
}
```

### Create Activity PetsAddActivity
```
import android.app.Activity;
import android.content.Intent;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.EditText;
import android.widget.Toast;

public class PetsAddActivity extends AppCompatActivity {
    EditText name;
    EditText breed;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_pets_add);
        name = (EditText) findViewById(R.id.addPetsName);
        breed = (EditText) findViewById(R.id.addPetsBreed);
    }
    public void addPets (View v){
        String myPetName =  name.getText().toString();
        String myPetBreed =  breed.getText().toString();
        if (myPetName.length()>0 && myPetBreed.length()>0){
            Toast.makeText(this, "Record added", Toast.LENGTH_LONG).show();
            Intent resultIntent = new Intent();
            resultIntent.putExtra("name", myPetName);
            resultIntent.putExtra("breed", myPetBreed);
            setResult(Activity.RESULT_OK, resultIntent);
            finish();
        }
    }
}

```
### In activity_pets_add.xml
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
        android:text="Name:"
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
        android:text="Breed:"
        app:layout_constraintEnd_toStartOf="@+id/petsBreed"
        app:layout_constraintHorizontal_bias="0.0"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/textView" />

    <EditText
        android:id="@+id/addPetsName"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="52dp"
        android:layout_marginLeft="52dp"
        android:layout_marginTop="16dp"
        android:layout_marginEnd="8dp"
        android:layout_marginRight="8dp"
        android:layout_marginBottom="8dp"
        android:ems="10"
        android:inputType="textPersonName"
        android:text=""
        app:layout_constraintBottom_toTopOf="@+id/editPetsBreed"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.0"
        app:layout_constraintStart_toEndOf="@+id/textView"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintVertical_bias="0.0" />

    <EditText
        android:id="@+id/addPetsBreed"
        android:layout_width="wrap_content"
        android:layout_height="58dp"
        android:layout_marginStart="8dp"
        android:layout_marginLeft="8dp"
        android:layout_marginEnd="8dp"
        android:layout_marginRight="8dp"
        android:layout_marginBottom="320dp"
        android:ems="10"
        android:inputType="textPersonName"
        app:layout_constraintBottom_toTopOf="@+id/create"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.453"
        app:layout_constraintStart_toEndOf="@+id/textView2" />

    <Button
        android:id="@+id/create"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginLeft="8dp"
        android:layout_marginEnd="8dp"
        android:layout_marginRight="8dp"
        android:layout_marginBottom="8dp"
        android:onClick="addPets"
        android:text="Add Pet"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent" />

</android.support.constraint.ConstraintLayout>
```

### Create Activity: PetsEditActivity
```
import android.app.Activity;
import android.content.Intent;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.EditText;
import android.widget.Toast;

public class PetsEditActivity extends AppCompatActivity {
    EditText petsName;
    EditText petsBreed;
    String name_parameter;
    String breed_parameter;
    String id_parameter;
    String id_position;
    String msg = "Info";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_pets_edit);
        petsName = (EditText) findViewById(R.id.editPetsName);
        petsBreed = (EditText) findViewById(R.id.editPetsBreed);
        Intent myIntent = getIntent(); // gets the previously created intent
        name_parameter = myIntent.getStringExtra("name"); // will return "FirstKeyValue"
        breed_parameter= myIntent.getStringExtra("breed");
        id_parameter= myIntent.getStringExtra("id");
        id_position= myIntent.getStringExtra("position");
        petsName.setText(name_parameter);
        petsBreed.setText(breed_parameter);
    }
    public void modifyPets (View v){
        String myPetName =  petsName.getText().toString();
        String myPetBreed =  petsBreed.getText().toString();
        if (myPetName.length()>0 && myPetBreed.length()>0){

            Toast.makeText(this, "Record modified", Toast.LENGTH_LONG).show();
            Intent resultIntent = new Intent();
            resultIntent.putExtra("name", myPetName);
            resultIntent.putExtra("breed", myPetBreed);
            resultIntent.putExtra("id", id_parameter);
            resultIntent.putExtra("position", id_position);
            setResult(Activity.RESULT_OK, resultIntent);
            finish();
        }


    }
}

```

### Modify activity_pets_edit.xml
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
        android:text="Name:"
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
        android:text="Breed:"
        app:layout_constraintEnd_toStartOf="@+id/petsBreed"
        app:layout_constraintHorizontal_bias="0.0"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/textView" />

    <EditText
        android:id="@+id/editPetsName"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="52dp"
        android:layout_marginLeft="52dp"
        android:layout_marginTop="16dp"
        android:layout_marginEnd="8dp"
        android:layout_marginRight="8dp"
        android:layout_marginBottom="8dp"
        android:ems="10"
        android:inputType="textPersonName"
        android:text=""
        app:layout_constraintBottom_toTopOf="@+id/editPetsBreed"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.0"
        app:layout_constraintStart_toEndOf="@+id/textView"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintVertical_bias="0.0" />

    <EditText
        android:id="@+id/editPetsBreed"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="52dp"
        android:layout_marginLeft="52dp"
        android:layout_marginEnd="8dp"
        android:layout_marginRight="8dp"
        android:layout_marginBottom="316dp"
        android:ems="10"
        android:inputType="textPersonName"
        app:layout_constraintBottom_toTopOf="@+id/save"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.0"
        app:layout_constraintStart_toEndOf="@+id/textView2" />

    <Button
        android:id="@+id/save"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginLeft="8dp"
        android:layout_marginEnd="8dp"
        android:layout_marginRight="8dp"
        android:layout_marginBottom="8dp"
        android:onClick="modifyPets"
        android:text="Save"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent" />

</android.support.constraint.ConstraintLayout>
```

### Create layout pets_layout.xml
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
            android:src="@drawable/pets" />

        <TextView
            android:id="@+id/petsName"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_alignParentTop="true"
            android:layout_marginLeft="15dp"
            android:layout_toRightOf="@+id/fImage"
            android:text="Bonnie"
            android:textColor="#212121"
            android:textSize="24dp" />

        <TextView
            android:id="@+id/petsBreed"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_alignLeft="@+id/petsName"
            android:layout_below="@+id/petsName"
            android:text="Dog"
            android:textSize="20dp"
            android:textStyle="normal|italic" />
    </RelativeLayout>
</LinearLayout>

```

### Modify MainActivity.java
```
package mx.com.madd.pets;

import android.app.Activity;
import android.content.Context;
import android.content.DialogInterface;
import android.content.Intent;
import android.support.v7.app.AlertDialog;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.support.v7.widget.GridLayoutManager;
import android.support.v7.widget.RecyclerView;
import android.util.Log;
import android.view.Menu;
import android.view.MenuItem;
import android.view.View;
import android.widget.Toast;

import org.json.JSONArray;
import org.json.JSONException;
import org.json.JSONObject;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class MainActivity extends AppCompatActivity {
    Context context;
    private RecyclerView recyclerView;
    PetsAdapter mAdapter;
    List<Pets> petsList = new ArrayList<>();
    String msg = "Info";
    String petPosition;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        recyclerView = (RecyclerView) findViewById(R.id.books_recycler);

        GridLayoutManager mGrid = new GridLayoutManager(this, 1);
        recyclerView.setLayoutManager(mGrid);
        recyclerView.setHasFixedSize(true);
        recyclerView.addOnItemTouchListener(new PetsTouchListener(getApplicationContext(), new PetsTouchListener.OnItemClickListener() {
            @Override
            public void onItemClick(View view, int position) {
                //Place item click action here
                Pets currentPet=petsList.get(position);
                Log.d(msg,"send:"+currentPet.getName());
                //Toast.makeText(MainActivity.this, "You clicked:"+currentPet.getId()+":"+currentPet.getName(), Toast.LENGTH_LONG).show();

                Intent myIntent = new Intent(MainActivity.this, PetsEditActivity.class);
                myIntent.putExtra("id",currentPet.getId());
                myIntent.putExtra("name",currentPet.getName());
                myIntent.putExtra("breed",currentPet.getBreed());
                myIntent.putExtra("position",Integer.toString(position));
                startActivityForResult(myIntent, 1);

            }
        }));
        String url="https://mercury.dudewhereismy.mx/pets" ;
        HttpGet handler = new HttpGet(url,getApplicationContext(), new OnEventListener<JSONObject>() {
            @Override
            public void onSuccess(JSONObject response) {
                Log.d("INFO","onSuccess");
                Log.d("INFO",response.toString());
                if (response.has("pets")) {
                    try {
                        JSONArray jsonArray = response.getJSONArray("pets");

                        for(int i = 0; i < jsonArray.length(); i++){
                            //Log.d("INFO",jsonArray.getString(i));
                            JSONObject obj = jsonArray.getJSONObject(i);
                            String petsName =  obj.optString("name");
                            String petsBreed =  obj.optString("breed");
                            String petsId =  obj.optString("id");
                            petsList.add(new Pets(petsId,petsName,petsBreed));
                            Log.d("INFO","Name:"+petsName);
                        }
                        mAdapter = new PetsAdapter(getApplicationContext(), petsList);
                        recyclerView.setAdapter(mAdapter);
                        mAdapter.notifyDataSetChanged();
                        context=getApplicationContext();

                    }
                    catch (JSONException e) { }

                }
            }
            @Override
            public void onFailure(Exception e) {
                Log.d("INFO","onError");

            }
        });
        handler.execute();

    }

    @Override
    public void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        Log.d("INFO","Result:"+requestCode);
        switch(requestCode) {
            case (1) : {
                // Modify Activity
                if (resultCode == Activity.RESULT_OK) {
                    String petName = data.getStringExtra("name");
                    String petBreed = data.getStringExtra("breed");
                    String petId = data.getStringExtra("id");
                    petPosition = data.getStringExtra("position");
                    //Toast.makeText(MainActivity.this, "Return:"+petPosition+","+petId+","+petName+","+petBreed, Toast.LENGTH_LONG).show();

                    String url="https://mercury.dudewhereismy.mx/pets" ;
                    String postData="name="+petName+"&breed="+petBreed+"&id="+petId;
                    HttpPut handler = new HttpPut(url,postData,getApplicationContext(), new OnEventListener<JSONObject>() {
                        @Override
                        public void onSuccess(JSONObject response) {
                            Log.d("INFO","onSuccess");
                            Log.d("INFO",response.toString());
                            if (response.has("breed")) {
                                Log.d("INFO","On Success Call");
                                String petsName =  response.optString("name");
                                String petsBreed =  response.optString("breed");
                                String petsId =  response.optString("id");
                                int position=Integer.valueOf(petPosition);
                                Pets currentPet=petsList.get(position);
                                currentPet.setName(petsName);
                                currentPet.setBreed(petsBreed);
                                recyclerView.setAdapter(mAdapter);
                                mAdapter.notifyDataSetChanged();
                            }
                        }
                        @Override
                        public void onFailure(Exception e) {
                            Log.d("INFO","onError");

                        }
                    });
                    handler.execute();
                    // TODO Update your TextView.
                }
                break;
            }
            case (2) : {
                // Add Activity
                if (resultCode == Activity.RESULT_OK) {
                    String petName = data.getStringExtra("name");
                    String petBreed = data.getStringExtra("breed");
                    //Toast.makeText(MainActivity.this, "Return:"+petName+","+petBreed, Toast.LENGTH_LONG).show();
                    String url="https://mercury.dudewhereismy.mx/pets" ;
                    String postData="name="+petName+"&breed="+petBreed;;
                    HttpPost handler = new HttpPost(url,postData,getApplicationContext(), new OnEventListener<JSONObject>() {
                        @Override
                        public void onSuccess(JSONObject response) {
                            Log.d("INFO","onSuccess");
                            Log.d("INFO",response.toString());
                            if (response.has("breed")) {
                                    Log.d("INFO","On Success Call");
                                    String petsName =  response.optString("name");
                                    String petsBreed =  response.optString("breed");
                                    String petsId =  response.optString("id");
                                    petsList.add(new Pets(petsId,petsName,petsBreed));
                                    mAdapter = new PetsAdapter(getApplicationContext(), petsList);
                                    recyclerView.setAdapter(mAdapter);
                                    mAdapter.notifyDataSetChanged();
                            }
                        }
                        @Override
                        public void onFailure(Exception e) {
                            Log.d("INFO","onError");

                        }
                    });
                    handler.execute();
                    // TODO Update your TextView.
                }
                break;
            }
        }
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
            Intent myIntent = new Intent(MainActivity.this, PetsEditActivity.class);
            startActivityForResult(myIntent, 2);
            return true;
        }

        return super.onOptionsItemSelected(item);
    }
}

```

### Modify activiy_mail.xml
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

### Create a "menu" Folder inside res

Create menu_mail.xml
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

### Change in gradle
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

* Test