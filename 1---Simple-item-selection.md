Simple selection (with ripple API>=21) is managed very simply, but we need some basic files and configuration (valid for all projects!). In your Activity/Fragment creation **don't** set any Mode and in `onListItemClick` **don't** call `toggleSelection`:
``` java
public class MainActivity extends AppCompatActivity {

	private YoursAdapterClass mAdapter;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		...
		mAdapter = new YoursAdapterClass(..., ..., ...);
		...
	}

	@Override
	public boolean onListItemClick(int position) {
		
	}
}
```
Create the tap selection with a State Drawable for API < 21 (**drawable**/selector_item_light.xml). I've used `activated` but with `selected` should work too (but you need to use `setSelected` in the ViewHolder):
``` xml
<?xml version="1.0" encoding="utf-8"?>
<selector android:exitFadeDuration="@android:integer/config_longAnimTime"
	xmlns:android="http://schemas.android.com/apk/res/android">
	
	<item android:state_focused="true" android:drawable="@color/list_choice_pressed_bg_light"/>
	<item android:state_pressed="true" android:drawable="@color/list_choice_pressed_bg_light"/>
	<item android:state_activated="true" android:drawable="@color/list_choice_pressed_bg_light"/>
	<item android:drawable="@android:color/transparent"/>

</selector>
```
And for API >= 21 (**drawable-v21**/selector_item_light.xml)
``` xml
<?xml version="1.0" encoding="utf-8"?>
<ripple xmlns:android="http://schemas.android.com/apk/res/android"
		android:exitFadeDuration="@android:integer/config_shortAnimTime"
		android:color="?android:attr/colorControlHighlight">

	<item android:id="@android:id/mask"
		  android:drawable="@color/list_choice_pressed_bg_light" />
	<item>
		<selector>
			<item android:state_activated="true" android:drawable="@color/list_choice_pressed_bg_light"/>
		</selector>
	</item>

</ripple>
```
Override the `selectableItemBackground` attribute _only_ in (**values**/style.xml):
``` xml
<style name="AppTheme.Base" parent="Theme.AppCompat.Light.DarkActionBar">
<!-- For selection -->
	<item name="selectableItemBackground">@drawable/selector_item_light</item>
	<item name="primaryTextSelector">@drawable/primary_text_selector_light</item>
</style>
```
Finally use the referenced style in your Item view (**layout**/recycler_row.xml):
``` xml
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
	xmlns:tools="http://schemas.android.com/tools"
	android:layout_width="match_parent"
	android:layout_height="?android:attr/listPreferredItemHeightLarge"
	...
	android:background="?attr/selectableItemBackground">
...
</RelativeLayout>
```
**Note**: By using the above configuration, don't use `?android:attr` prefix or selection will not be visible.