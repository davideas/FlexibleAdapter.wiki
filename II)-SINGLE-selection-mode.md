In your Activity/Fragment creation set the Mode SINGLE.
In onListItemClick, call *toggleSeletion* to register the selection on that position:
``` java
public class MainActivity extends AppCompatActivity {

	private YoursAdapterClass mAdapter;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		...
		mAdapter = new YoursAdapterClass(..., ..., ...);
		mAdapter.setMode(YoursAdapterClass.MODE_SINGLE);
		...
	}

	@Override
	public boolean onListItemClick(int position) {
		mAdapter.toggleSelection(position);
	}
}
```
When user scrolls or clicks on another item, we need to rebind the correct selection status of the previous selected items, otherwise the recycled View desynchronize the selection(!):
``` java
@Override
public void onBindViewHolder(final ViewHolder holder, int position) {
	...
	//Adjust current selection status
	holder.itemView.setActivated(isSelected(position));
	...
}
```
Perform the selection in the ViewHolder:
```java
static final class ViewHolder extends SimpleViewHolder implements View.OnClickListener,
			View.OnLongClickListener {
	...
	
	/**
	 * Perform animation and selection on the current ItemView.<br/>
	 * This must be called after the listener consumed the event.<br/>
	 * Adapter must have a reference to its instance to check selection state.
	 */
	private void toggleActivation() {
		itemView.setActivated(mAdapter.isSelected(getAdapterPosition()));
		//Now you can execute the animation on the inner Object of this row.
		//mCustomView.animate();
	}

	@Override
	public void onClick(View view) {
		if (mAdapter.mClickListener.onListItemClick(getAdapterPosition(), mSymbolView))
			toggleActivation();
	}

	@Override
	public boolean onLongClick(View view) {
		mAdapter.mClickListener.onListItemLongClick(getAdapterPosition());
		toggleActivation();
		return true;
	}
}
```