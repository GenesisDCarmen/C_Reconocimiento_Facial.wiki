En **MainActivity.java** agregar
Copian dentro de       public class MainActivity extends AppCompatActivity { ...............  }
```
    private static int RESULT_LOAD_IMG = 1;
    String imgDecodableString;

    public void loadImagefromGallery(View view) {
        // Create intent to Open Image applications like Gallery, Google Photos
        Intent galleryIntent = new Intent(Intent.ACTION_PICK,
                android.provider.MediaStore.Images.Media.EXTERNAL_CONTENT_URI);
        // Start the Intent
        startActivityForResult(galleryIntent, RESULT_LOAD_IMG);
    }
```

En **activity_main.xml**
Agregar esto en el botón id="@+id/btnOpenFromGalery" esta acción:
```
android:onClick="loadImagefromGallery"
```