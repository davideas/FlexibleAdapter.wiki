### Welcome to the FlexibleAdapter wiki!

#### Tutorial of the functionalities

###### 5.0.0 (coming soon)

- **[Library structure](./5.x-%7C-library-structure)**<br/>
The library has been rebuilt and classes refactored in order to have the following functionalities.<br/>
Thanks to the new concept of _item interfaces_, which internally hold some precious flags, the Adapter can distinguish the status of each item and performs actions on each item keeping synchronized the main list.
<p>The ViewHolders handle the events from the users and allow or disallow an action depending the current situation with the ActionMode and the item selection status.
<p>_Adapter_ and _ViewHolders_, have some configuration where the developer can customize the behaviors. Description of the setters are in the respective wiki pages.<br/>
Important thing to mention is that, <u>the Adapter manipulates the list you pass</u>, therefore, always pass a copy by with `new ArrayList<T>(originalList)`.

- [Setting up](./5.x-%7C-setting-up)<br/>
Short step-by-step for Adapter creation and initialization

- [Item interfaces](./5.x-%7C-item-interfaces)<br/>
`IFlexible` `IExpandable` `IHeader` `ISectionable` `IFilterable` `IHolder` `IAnimable`

- [ViewHolders](./5.x-%7C-viewholders)<br/>
`FlexibleViewHolder` `ExpandableViewHolder`

- [Selection modes](./5.x-%7C-selection-modes)<br/>
`IDLE` `SINGLE` `MULTI`

- [Headers and Sections](5.x-%7C-Headers-and-Sections)<br/>
2 use cases are presented to create sections with (sticky) headers

- [Expandable methods]<br/>

- [Drag&Drop and Swipe](5.x-%7C-Drag&Drop-and-Swipe)<br/>
Pre-implemented `ItemTouchHelperCallback`

- [Restore deleted items]<br/>

- [FastScroller]<br/>

- [Search Filter]<br/>

- [Divider Item Decoration]<br/>

- [Adapter Animations]<br/>

- [Utils]<br/>
Highlight text and Dynamic background colors with ripple.

###### Helpers for 5.x (coming soon)

- [ActionModeHelper]<br/>

- [UndoHelper]<br/>

- [AnimatorHelper]<br/>
(Not yet analyzed)