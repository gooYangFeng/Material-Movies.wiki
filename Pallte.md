Android Material Design新增了一个新的库，可以从bitmap位图取出几个关键色． [Styling Android](https://blog.stylingandroid.com/)博客有一个４篇博文的系列专门讲这个新的调色板Palette库．

[Part 1](https://blog.stylingandroid.com/palette-part-1/)

[Part 2](https://blog.stylingandroid.com/palette-part-2/)

[Part 3](https://blog.stylingandroid.com/palette-part-3/)

[Part 4](https://blog.stylingandroid.com/palette-part-4/)

[Palette – the new API for Android](http://www.willowtreeapps.com/blog/palette-the-new-api-for-android/)

Palette is incredibly easy to use (which is understandable considering it was written by Chris Banes who is superb at API design) and we’ll write a simple app which will extract key colours from images and display them over the selected image.

Before we begin, one word of warning: Palette is packaged within a support library which will provide backwards compatibility to API 7. However, at the time of working, out is still a Release Candidate build within the Android-L developer preview, and requires minSdkVersion 'L' in order to run. Once it is fully released I expect this restriction to be removed.

Warning out of the way, let’s move on to the code. First the layout we’ll use which consists of an ImageView and then a table of View objects which will display the various colours:

Within the Java code we’ll use a typical onCreate() method which inflates the layout and obtains references to the Views, and we also create and handle an ActionBar menu containing a single action to open an image.

`public class PaletteActivity extends Activity {`
    `private static final int SELECT_IMAGE = 1;`
    `public static final String IMAGE_MIME_TYPE = "image/*";`

    `private ImageView imageView;`
    `private View paletteOverlay;`
    `private View normalVibrant;`
    `private View lightVibrant;`
    `private View darkVibrant;`
    `private View normalMuted;`
    `private View lightMuted;`
    `private View darkMuted;`

    `@Override`
    `protected void onCreate(Bundle savedInstanceState) {`
        `super.onCreate(savedInstanceState);`
        `setContentView(R.layout.activity_palette);`
        `imageView = (ImageView) findViewById(R.id.image);`
        `paletteOverlay = findViewById(R.id.palette_overlay);`
        `normalVibrant = findViewById(R.id.normal_vibrant);`
        `lightVibrant = findViewById(R.id.light_vibrant);`
        `darkVibrant = findViewById(R.id.dark_vibrant);`
        `normalMuted = findViewById(R.id.normal_muted);`
        `lightMuted = findViewById(R.id.light_muted);`
        `darkMuted = findViewById(R.id.dark_muted);`
    `}`

    `@Override`
    `public boolean onCreateOptionsMenu(Menu menu) {`
        `getMenuInflater().inflate(R.menu.palette, menu);`
        `return true;`
    `}`

    `@Override`
    `public boolean onOptionsItemSelected(MenuItem item) {`
        `int id = item.getItemId();`
        `if (id == R.id.action_open) {`
            `Intent intent = new Intent();`
            `intent.setType(IMAGE_MIME_TYPE);`
            `intent.setAction(Intent.ACTION_GET_CONTENT);`
            `startActivityForResult(Intent.createChooser(intent,`
                    `getString(R.string.select_image)), SELECT_IMAGE);`
            `return true;`
        `}`
        `return super.onOptionsItemSelected(item);`
    `}`

    `public void onActivityResult(int requestCode, int resultCode, Intent data) {`
        `if (resultCode == RESULT_OK && requestCode == SELECT_IMAGE) {`
            `Uri selectedImageUri = data.getData();`
            `loadBitmap(selectedImageUri);`
        `}`
    `}`
    `.`
    `.`
    `.`
`}`

