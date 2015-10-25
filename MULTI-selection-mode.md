## [Home](../) / Usage for MULTI selection
In your activity/fragment change the Modes for the _ActionMode_ object.
``` java
public class MainActivity extends AppCompatActivity implements
		ActionMode.Callback {
	...
	
	@Override
	public boolean onCreateActionMode(ActionMode mode, Menu menu) {
		mode.getMenuInflater().inflate(R.menu.menu_context, menu);
		mAdapter.setMode(YourAdapterClass.MODE_MULTI);
		return true;
	}
	
	@Override
	public void onDestroyActionMode(ActionMode mode) {
		mAdapter.setMode(YourAdapterClass.MODE_SINGLE);
		mAdapter.clearSelection();
		mActionMode = null;
	}
}
```