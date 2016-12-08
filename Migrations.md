- [From any 5.0.0 beta -> 5.0.0 Release candidate 1](#to-rc1)

***

## To rc1
This pre-release brings:
- A new big feature: [**Scrollable Headers** and **Footers**](./5.x-%7C-Scrollable-Headers-and-Footers).
- A new [**EndlessScrolling / LoadingMore**](./5.x-%7C-On-Load-More):
  - The progressItem is now a scrollable footer.
  - A new callback in the listener: `noMoreLoad(int newItemsSize)`,
  - The `onLoadMore` callback has now 2 new parameters `(int lastPosition, int currentPage)`. The old method has been removed already!
- **OnUpdateListener**: The parameter "size" now represents ONLY the main items count. Scrollable Headers and Footers are not counted if present.
- Many functions have been **Refactored and deprecated**. The old code will be removed in the final release. You should upgrade your code before that deadline. For an accurate migration -> read issue [#200](../issues/200).
``` java
// Deprecated
enableStickyHeader();
disableStickyHeaders();
getStickySectionHeadersHolder();
getStickyHeaderContainer();
setStickyHeaderContainer(ViewGroup stickyContainer);

// New
setStickyHeaders(boolean sticky);
setStickyHeaders(boolean sticky, ViewGroup stickyContainer);
```
- **Elevation on headers** is back! Sticky Header elevation is taken from the header item elevation (that is now visible again). If elevation on the item is not configured in the layout, then you have 2 new methods to obtain: _header item flat + sticky header elevated_.
``` java
getStickyHeaderElevation();
setStickyHeaderElevation(float stickyElevation);
```
- Reduced XML **Configuration** for sticky headers: Now we can remove the import of the mini layout from ours XMLs: The `sticky_header_layout` is generated at runtime, this is particularly useful in ViewPager use case. A custom layout can still be added.
However, we still need a `FrameLayout` to wrap the `RecyclerView` in case of sticky headers: _Refresh Circle_ and _FastScroller_ views need to stay on the top of the sticky header, the wrapping resolves that issue:
``` xml
<!-- SwipeRefreshLayout is optional.
     And if you need to drag items, this layout must be disabled! -->
<android.support.v4.widget.SwipeRefreshLayout
	android:id="@+id/swipeRefreshLayout"
	android:layout_width="match_parent"
	android:layout_height="match_parent"
	android:enabled="true/false">

	<!-- This FrameLayout is still mandatory ONLY IF sticky header is enabled. This
		 layout will help to receive the inflated layout at runtime and to display the
		 Refresh circle AND the FastScroll on the top of sticky_header_layout. -->
	<FrameLayout
		android:layout_width="match_parent"
		android:layout_height="match_parent">

		<android.support.v7.widget.RecyclerView
			android:id="@+id/recycler_view"
			android:layout_width="match_parent"
			android:layout_height="match_parent"
			tools:listitem="@layout/recycler_adapter_item"/>

		<!-- NOT NEEDED ANYMORE!! This layout is generated at runtime when
			 sticky are enabled. So you can safely remove it. -->
		<!--<include layout="@layout/sticky_header_layout"/>-->

	</FrameLayout>

</android.support.v4.widget.SwipeRefreshLayout>
```
- Fixes and others changes can be read in [rc1 pre-release page](../releases/tag/5.0.0-rc1).