In your Activity/Fragment change the Modes for the _ActionMode_ object:
``` java
public class MainActivity extends AppCompatActivity implements
		ActionMode.Callback {

	/**
	 * The current activated item position.
	 */
	private static final int INVALID_POSITION = -1;
	private int mActivatedPosition = INVALID_POSITION;
	...
	private YoursAdapterClass mAdapter;
	private ActionMode mActionMode;
	...
	
	@Override
	public boolean onCreateActionMode(ActionMode mode, Menu menu) {
		mode.getMenuInflater().inflate(R.menu.menu_context, menu);
		mAdapter.setMode(YoursAdapterClass .MODE_MULTI);
		return true;
	}
	
	@Override
	public void onDestroyActionMode(ActionMode mode) {
		mAdapter.setMode(YoursAdapterClass .MODE_SINGLE);
		mAdapter.clearSelection();
		mActionMode = null;
	}
}
```
Handle the click events in your Activity/Fragment:
``` java
@Override
public boolean onListItemClick(int position) {
	if (mActionMode != null && position != INVALID_POSITION) {
		toggleSelection(position);
		return true;
	} else {
		//Notify the active callbacks interface (the activity, if the
		//fragment is attached to one) that an item has been selected.
		if (mAdapter.getItemCount() > 0) {
			if (position != mActivatedPosition) setActivatedPosition(position);
			Item item = mAdapter.getItem(position);
			//TODO: call your custom Callback, for example mCallback.onItemSelected(item.getId());
			// Or start an Activity - Or show a dialog as following:
			// EditItemDialog.newInstance(item, position).show(getFragmentManager(), EditItemDialog.TAG);
		}
		return false;
	}
}

@Override
public void onListItemLongClick(int position) {
	Log.d(TAG, "onListItemLongClick on position " + position);
	if (mActionMode == null) {
		Log.d(TAG, "onListItemLongClick actionMode activated!");
		mActionMode = startSupportActionMode(this);
	}
	toggleSelection(position);
}
```
Toggle the selection state of an item.
``` java
/**
 * Toggle the selection state of an item.<br/><br/>
 * If the item was the last one in the selection and is unselected, the selection is stopped.
 * Note that the selection must already be started (actionMode must not be null).
 *
 * @param position Position of the item to toggle the selection state
 */
private void toggleSelection(int position) {
	mAdapter.toggleSelection(position, false);

	int count = mAdapter.getSelectedItemCount();

	if (count == 0) {
		Log.d(TAG, "toggleSelection finish the actionMode");
		mActionMode.finish();
	} else {
		Log.d(TAG, "toggleSelection update title after selection count="+count);
		setContextTitle(count);
		mActionMode.invalidate(); //Only here
	}
}

private void setContextTitle(int count) {
	mActionMode.setTitle(String.valueOf(count) + " " + (count == 1 ?
			getString(R.string.action_selected_one) :
			getString(R.string.action_selected_many)));
}