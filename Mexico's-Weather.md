### Mexico's weather

### 1. Modify AndroidManifest.xml below package:
```
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

### 2. Create Request Class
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

//https://developer.android.com/reference/android/os/AsyncTask

public class Requests extends AsyncTask<Void, Void, String> {
    private OnEventListener<JSONObject> mCallBack;
    Context mContext;
    public String urldata;
    public Exception mException;

    public Requests(String urlparam,Context context, OnEventListener callback) {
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

### 3. Create OnEventListener Class
```
public interface OnEventListener<T> {
    public void onSuccess(T object);
    public void onFailure(Exception e);
}
```

### 4. Modify MainActivity
```
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.util.Log;
import android.view.View;
import android.widget.ProgressBar;
import android.widget.TextView;
import org.json.JSONException;
import org.json.JSONObject;

public class MainActivity extends AppCompatActivity {
    TextView temperature;
    private ProgressBar spinner;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        temperature = (TextView) findViewById(R.id.temperature);
        spinner = (ProgressBar)findViewById(R.id.progressBar1);
        spinner.setVisibility(View.VISIBLE);
        String url="http://api.openweathermap.org/data/2.5/weather?q=Mexico,mx&mode=json&units=metric&cnt=7&appid=d0aa2d3106f2aa9e95523348582e2d6c" ;
        Requests handler = new Requests(url,getApplicationContext(), new OnEventListener<JSONObject>() {
            @Override
            public void onSuccess(JSONObject response) {
                Log.d("INFO","onSuccess");
                Log.d("INFO",response.toString());
                if (response.has("main")) {
                    try {
                    JSONObject main = response.getJSONObject("main");
                        String temp =  main.optString("temp");
                        Log.d("INFO","Temp:"+temp);
                        spinner.setVisibility(View.GONE);
                        temperature.setText("Temperature: "+temp);
                    }
                    catch (JSONException e) { }

                }
            }
            @Override
            public void onFailure(Exception e) {
                Log.d("INFO","onError");
                spinner.setVisibility(View.GONE);
                temperature.setText("Error ");

            }
        });
        handler.execute();
    }
}
```
### 5. Modify activity_main.xml
```
<?xml version="1.0" encoding="utf-8"?>
<android.support.constraint.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">
    <ProgressBar
        android:id="@+id/progressBar1"
        style="?android:attr/progressBarStyleLarge"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_centerHorizontal="true" />
    <ImageView
        android:id="@+id/imageView"
        android:layout_width="146dp"
        android:layout_height="132dp"
        android:layout_marginStart="8dp"
        android:layout_marginLeft="8dp"
        android:layout_marginTop="8dp"
        android:layout_marginEnd="8dp"
        android:layout_marginRight="8dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:srcCompat="@drawable/weather" />

    <TextView
        android:id="@+id/temperature"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="148dp"
        android:layout_marginLeft="148dp"
        android:layout_marginTop="68dp"
        android:layout_marginBottom="8dp"
        android:text="Temperature"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/imageView"
        app:layout_constraintVertical_bias="0.008" />

</android.support.constraint.ConstraintLayout>
```

### 6. Copy wather.pnp to res/drawable