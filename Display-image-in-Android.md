### Create an empty project and name it whatever you want

### Modify Android Manifest
```
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

### Create OnEventListener
```
public interface OnEventListener<T> {
    public void onSuccess(T object);
    public void onFailure(Exception e);
}
```

### Create HttpPost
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
### Modify MainActivity.java
```
import android.content.Context;
import android.graphics.Bitmap;
import android.graphics.BitmapFactory;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.util.Base64;
import android.util.Log;
import android.widget.ImageView;


import org.json.JSONObject;

import java.io.ByteArrayOutputStream;
import java.io.UnsupportedEncodingException;
import java.net.URLEncoder;

public class MainActivity extends AppCompatActivity {
    ImageView image;
    Context context;
    String imageString;
    String achar,other;
    String postData;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        image =(ImageView)findViewById(R.id.image);
        ByteArrayOutputStream baos = new ByteArrayOutputStream();
        Bitmap bitmap = BitmapFactory.decodeResource(getResources(), R.drawable.photocamera);
        bitmap.compress(Bitmap.CompressFormat.JPEG, 100, baos);
        byte[] imageBytes = baos.toByteArray();
        imageString = Base64.encodeToString(imageBytes, Base64.DEFAULT);
        Log.d("INFO","Len of base64 string:"+imageString.length());
        String url="https://mercury.dudewhereismy.mx/images" ;
        try {
          postData="id=2&data="+ URLEncoder.encode(imageString,"UTF-8");
        } catch (UnsupportedEncodingException e) {
            e.printStackTrace();
        } finally{
        }
        HttpPost handler = new HttpPost(url,postData,this, new OnEventListener<JSONObject>() {
            @Override
            public void onSuccess(JSONObject response) {
                Log.d("INFO","onSuccess");
                Log.d("INFO",response.toString());
                if (response.has("data")) {
                    String server_response=response.optString("data");
                    Log.d("INFO","Server response lenght:"+server_response.length());
                    Log.d("INFO","On Success Call");
                    byte[] imageBytes = Base64.decode(imageString, Base64.DEFAULT);
                    Bitmap decodedImage = BitmapFactory.decodeByteArray(imageBytes, 0, imageBytes.length);
                    image.setImageBitmap(decodedImage);
                }
            }
            @Override
            public void onFailure(Exception e) {
                Log.d("INFO","onError");

            }
        });
        handler.execute();
    }
}
```
### Edit activity_main.xml
```
<?xml version="1.0" encoding="utf-8"?>
<android.support.constraint.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <ImageView
        android:id="@+id/image"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginLeft="8dp"
        android:layout_marginTop="8dp"
        android:layout_marginEnd="8dp"
        android:layout_marginRight="8dp"
        android:layout_marginBottom="8dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:srcCompat="@mipmap/ic_launcher" />
</android.support.constraint.ConstraintLayout>
```