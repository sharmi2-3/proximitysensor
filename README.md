# Ex.No:5 Develop a simple application for proximity sensor using Sensor Manager in android studio.


## AIM:

To develop a sensor application for proximity sensor using sensor manager in Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Min.required Giraffe)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as proximitysensor and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Display process of proximitysensor in android mobile devices.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to print the process of proximitysensor in android mobile devices”.
Developed by: SHARMILA P
Registeration Number :212224220094
*/
```

**MainActivity.java**

```
package com.example.proximitysensorapp;

import android.hardware.Sensor;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;
import android.hardware.SensorManager;
import android.os.Bundle;
import android.widget.TextView;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;
import androidx.core.content.ContextCompat;

public class MainActivity extends AppCompatActivity implements SensorEventListener {

    private SensorManager sensorManager;
    private Sensor proximitySensor;
    private TextView tvStatus;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        tvStatus = findViewById(R.id.tvStatus);

        // Get the SensorManager service
        sensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);

        // Get the proximity sensor (default)
        if (sensorManager != null) {
            proximitySensor = sensorManager.getDefaultSensor(Sensor.TYPE_PROXIMITY);
        }

        // Check if the device has a proximity sensor
        if (proximitySensor == null) {
            tvStatus.setText("This device has NO proximity sensor.");

            Toast.makeText(
                    this,
                    "No proximity sensor found",
                    Toast.LENGTH_LONG
            ).show();

        } else {
            tvStatus.setText(
                    "Proximity sensor ready.\nMove your hand near the top of the phone."
            );
        }
    }

    @Override
    protected void onResume() {
        super.onResume();

        // Register the listener when app is in foreground
        if (proximitySensor != null) {
            sensorManager.registerListener(
                    this,
                    proximitySensor,
                    SensorManager.SENSOR_DELAY_NORMAL
            );
        }
    }

    @Override
    protected void onPause() {
        super.onPause();

        // Unregister to save battery when app is in background
        if (sensorManager != null) {
            sensorManager.unregisterListener(this);
        }
    }

    @Override
    public void onSensorChanged(SensorEvent event) {

        // When proximity sensor value changes
        if (event.sensor.getType() == Sensor.TYPE_PROXIMITY) {

            float distance = event.values[0];

            // Maximum range value means "far"
            float maxRange = proximitySensor.getMaximumRange();

            if (distance < maxRange) {

                // Near
                tvStatus.setText(
                        "Object is NEAR\nDistance: " + distance + " cm"
                );

                getWindow().getDecorView().setBackgroundColor(
                        ContextCompat.getColor(this, android.R.color.holo_red_dark)
                );

            } else {

                // Far
                tvStatus.setText(
                        "Object is FAR\nDistance: " + distance + " cm"
                );

                getWindow().getDecorView().setBackgroundColor(
                        ContextCompat.getColor(this, android.R.color.holo_green_dark)
                );
            }
        }
    }

    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) {
        // Not needed for this app, but required by the interface
    }
}

```

**Activity_Main.xml**

```
<?xml version="1.0" encoding="utf-8"?>

<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="16dp">

    <TextView
        android:id="@+id/tvTitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Proximity Sensor"
        android:textSize="28sp"
        android:textStyle="bold"
        android:layout_marginBottom="40dp" />

    <TextView
        android:id="@+id/tvStatus"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Waiting for sensor data..."
        android:textSize="22sp"
        android:gravity="center" />

</LinearLayout>
```
## OUTPUT

<img width="638" height="377" alt="Screenshot 2026-12-01 085830" src="https://github.com/user-attachments/assets/9b7ec814-6873-491d-b9d6-6ee4bf469ab6" />

**FAR**

<img width="1260" height="2800" alt="WhatsApp Image 2026-12-01 at 10 02 05 PM" src="https://github.com/user-attachments/assets/3bc8b861-a7aa-4dd5-bc50-eebce44ce888" />

**NEAR**

<img width="1260" height="2800" alt="WhatsApp Image 2026-12-01 at 10 02 06 PM" src="https://github.com/user-attachments/assets/1ac85331-9c9c-4d0d-83f7-742820ad7ee3" />


## RESULT
Thus a Simple Android Application to display the details of proximity sensor using sensor manager in Android Studio is developed and executed successfully.
