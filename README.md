# Ex.No: 6 Develop a application to add animations to ImageView,Move,blink,fade,clockwise,zoom,slide operations are perform in android studio.


## AIM:

To develop a application to add animation to imageview,move,blink,fade,clockwise,zoom,slide operation using Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Latest Version)

## ALGORITHM:
1. Design the UI: Create the layout with an ImageView and action buttons (Move, Blink, Fade, Rotate, Zoom, Slide, Stop).
2. Define Animations: Create animation XML files in res/anim/ defining property transformations (alpha, rotate, translate, scale).
3. Initialize Views: Link the UI components to Java objects in  MainActivity.java using findViewById().
4. Execute Animation: On clicking an animation button, load the XML animation via AnimationUtils and start it on the ImageView.
5. Stop Animation: On clicking the Stop button, clear all active transformations from the ImageView using clearAnimation().


## PROGRAM:
```
/*
Program to display animation operation”.
Developed by: K MONISHWAR
Registeration Number : 212225230188
*/
```
## Mainactivity.java
```
package com.example.animation;

import android.os.Bundle;
import android.view.View;
import android.view.animation.Animation;
import android.view.animation.AnimationUtils;
import android.widget.Button;
import android.widget.ImageView;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.content.ContextCompat;

public class MainActivity extends AppCompatActivity {

    // Declare variables for ImageView and Root Layout
    private ImageView imageView;
    private View rootLayout;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // Initialize Root Layout, ImageView and Buttons using their IDs
        rootLayout = findViewById(R.id.main_layout);
        imageView = findViewById(R.id.imageview);
        Button blink = findViewById(R.id.blink);
        Button rotate = findViewById(R.id.rotate);
        Button fade = findViewById(R.id.fade);
        Button move = findViewById(R.id.move);
        Button slide = findViewById(R.id.slide);
        Button zoom = findViewById(R.id.zoom);
        Button stop = findViewById(R.id.stop);

        // Set up click listeners for each button to start corresponding animations and update background color
        createAnimation(blink, R.anim.blink, R.color.btn_blink);
        createAnimation(rotate, R.anim.rotate, R.color.btn_rotate);
        createAnimation(fade, R.anim.fade, R.color.btn_fade);
        createAnimation(move, R.anim.move, R.color.btn_move);
        createAnimation(slide, R.anim.slide, R.color.btn_slide);
        createAnimation(zoom, R.anim.zoom, R.color.btn_zoom);

        // Set up click listener for stop button to clear any ongoing animation and update background color
        stop.setOnClickListener(v -> {
            rootLayout.setBackgroundColor(ContextCompat.getColor(MainActivity.this, R.color.btn_stop));
            imageView.clearAnimation();
        });
    }

    // Function to set up an animation for a given view, animation resource ID, and background color resource ID
    private void createAnimation(View view, int animResId, int colorResId) {
        view.setOnClickListener(v -> {
            // Change screen background color to match the button's color
            rootLayout.setBackgroundColor(ContextCompat.getColor(MainActivity.this, colorResId));
            // Load the animation from the specified resource ID
            Animation animation = AnimationUtils.loadAnimation(MainActivity.this, animResId);
            // Start the animation on the ImageView
            imageView.startAnimation(animation);
        });
    }
}

```
## activity_main.xml
```
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main_layout"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center_horizontal"
    android:background="@color/screen_background"
    tools:context=".MainActivity">

    <TextView
        android:id="@+id/tv_title"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="24dp"
        android:text="@string/title_animation"
        android:textSize="28sp"
        android:textStyle="bold"
        android:textColor="@color/black" />

    <ImageView
        android:id="@+id/imageview"
        android:layout_width="200dp"
        android:layout_height="200dp"
        android:layout_marginTop="20dp"
        android:contentDescription="@string/app_name"
        android:src="@drawable/img" />

    <LinearLayout
        android:id="@+id/linear1"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="30dp"
        android:orientation="horizontal"
        android:weightSum="3">

        <!--To start the blink animation of the image-->
        <Button
            android:id="@+id/blink"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_margin="5dp"
            android:layout_weight="1"
            android:padding="3dp"
            android:text="@string/blink"
            android:textColor="@color/white"
            android:backgroundTint="@color/btn_blink" />

        <!--To start the rotate animation of the image-->
        <Button
            android:id="@+id/rotate"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_margin="5dp"
            android:layout_weight="1"
            android:padding="3dp"
            android:text="@string/clockwise"
            android:textColor="@color/white"
            android:backgroundTint="@color/btn_rotate" />

        <!--To start the fading animation of the image-->
        <Button
            android:id="@+id/fade"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_margin="5dp"
            android:layout_weight="1"
            android:padding="3dp"
            android:text="@string/fade"
            android:textColor="@color/white"
            android:backgroundTint="@color/btn_fade" />

    </LinearLayout>

    <LinearLayout
        android:id="@+id/linear2"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="30dp"
        android:orientation="horizontal"
        android:weightSum="3">

        <!--To start the move animation of the image-->
        <Button
            android:id="@+id/move"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_margin="5dp"
            android:layout_weight="1"
            android:padding="3dp"
            android:text="@string/move"
            android:textColor="@color/white"
            android:backgroundTint="@color/btn_move" />

        <!--To start the slide animation of the image-->
        <Button
            android:id="@+id/slide"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_margin="5dp"
            android:layout_weight="1"
            android:padding="3dp"
            android:text="@string/slide"
            android:textColor="@color/white"
            android:backgroundTint="@color/btn_slide" />

        <!--To start the zoom animation of the image-->
        <Button
            android:id="@+id/zoom"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_margin="5dp"
            android:layout_weight="1"
            android:padding="3dp"
            android:text="@string/zoom"
            android:textColor="@color/white"
            android:backgroundTint="@color/btn_zoom" />

    </LinearLayout>

    <!--To stop the animation of the image-->
    <Button
        android:id="@+id/stop"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginLeft="30dp"
        android:layout_marginTop="30dp"
        android:layout_marginRight="30dp"
        android:text="@string/stop_animation"
        android:textColor="@color/white"
        android:backgroundTint="@color/btn_stop" />

</LinearLayout>


```
## blink.xml
```
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android">
    <alpha android:fromAlpha="0.0"
        android:toAlpha="1.0"
        android:interpolator="@android:anim/accelerate_interpolator"
        android:duration="500"
        android:repeatMode="reverse"
        android:repeatCount="infinite"/>
</set>
```
## rotate.xml
```
<?xml version="1.0" encoding="utf-8"?>
<set
    xmlns:android="http://schemas.android.com/apk/res/android">
    <rotate
        android:duration="6000"
        android:fromDegrees="0"
        android:pivotX="50%"
        android:pivotY="50%"
        android:toDegrees="360" />

    <rotate
        android:duration="6000"
        android:fromDegrees="360"
        android:pivotX="50%"
        android:pivotY="50%"
        android:startOffset="5000"
        android:toDegrees="0" />

</set>

```
## fade.xml
```
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android"
    android:interpolator="@android:anim/accelerate_interpolator">

    <!-- duration is the time for which animation will work-->
    <alpha
        android:duration="1000"
        android:fromAlpha="0"
        android:toAlpha="1" />

    <alpha
        android:duration="1000"
        android:fromAlpha="1"
        android:startOffset="2000"
        android:toAlpha="0" />

</set>

```
## move.xml
```
<?xml version="1.0" encoding="utf-8"?>
<set
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:interpolator="@android:anim/linear_interpolator"
    android:fillAfter="true">

    <translate
        android:fromXDelta="0%p"
        android:toXDelta="75%p"
        android:duration="700" />
</set>

```
## slide.xml
```
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android"
    android:fillAfter="true" >
    <scale
        android:duration="500"
        android:fromXScale="1.0"
        android:fromYScale="1.0"
        android:interpolator="@android:anim/linear_interpolator"
        android:toXScale="1.0"
        android:toYScale="0.0" />
</set>
```
## zoom.xml
```
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android"
    android:fillAfter="true" >

    <scale
        android:interpolator="@android:anim/linear_interpolator"
        android:duration = "1000"
        android:fromXScale = "1"
        android:fromYScale = "1"
        android:pivotX = "50%"
        android:pivotY = "50%"
        android:toXScale = "2"
        android:toYScale = "2"/>
</set>
```
## strings.xml
```
<resources>
    <string name="app_name">GFG App</string>
    <string name="title_animation">Animation</string>
    <string name="blink">BLINK</string>
    <string name="clockwise">ROTATE</string>
    <string name="fade">FADE</string>
    <string name="move">MOVE</string>
    <string name="slide">SLIDE</string>
    <string name="zoom">ZOOM</string>
    <string name="stop_animation">STOP ANIMATION</string>
    <string name="course_rating">Course Rating</string>
    <string name="course_name">Course Name</string>
</resources>

```


## OUTPUT
## 1. activity_main.xml
<img width="1917" height="1023" alt="image" src="https://github.com/user-attachments/assets/d3bc237f-12ed-45b3-b221-7eccd1e36c73" />

## 2. Blink
<img width="1917" height="1021" alt="image" src="https://github.com/user-attachments/assets/64fd99a6-1b83-48dc-836c-f86fc549f1e6" />

## 3. Rotate
<img width="1917" height="1020" alt="image" src="https://github.com/user-attachments/assets/e9ed9b33-a5b5-4852-96dd-7396b129106b" />

## 4. Fade
<img width="1917" height="1018" alt="image" src="https://github.com/user-attachments/assets/e10256f3-9de8-45aa-b2ce-1423c8881fed" />

## 5. Move
<img width="1917" height="1017" alt="image" src="https://github.com/user-attachments/assets/9d1e8bbc-55de-415e-bcf9-8743069bba26" />

## 6. slide
<img width="1917" height="1016" alt="image" src="https://github.com/user-attachments/assets/27481d0c-eb79-41bd-80c2-65b2673e0d9d" />

## 7. zoom
<img width="1917" height="1021" alt="image" src="https://github.com/user-attachments/assets/52c54a6d-b963-4bb3-88c4-4d088edacae6" />




## RESULT

The Android application for ImageView animations was successfully implemented, tested, and uploaded to the GitHub repository along with source code and UI output screenshots. All six animation operations (Move, Blink, Fade, Rotate, Zoom, and Slide) execute smoothly on the ImageView upon user interaction, with full support to clear animations via the Stop button.
