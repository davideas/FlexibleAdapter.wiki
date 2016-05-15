### Welcome to the FlexibleAdapter wiki!

#### Tutorial of the functionalities

###### 4.2.0

- [Simple item selection](./4.x-%7C-Simple-item-selection)

- [SINGLE selection mode](./4.x-%7C-SINGLE-selection-mode)

- [MULTI selection mode](./4.x-%7C-MULTI-selection-mode)

- [Undo deleted items](./4.x-%7C-Undo)

###### 5.0.0 (coming soon)

- **[Library structure](./5.x-%7C-library-structure)**<br/>
The library has been rebuilt and classes refactored in order to have the following functionalities.<br/>
Thanks to the _item interfaces_, which internally hold some precious flags, the Adapter can distinguish the status of each item and performs actions on each item keeping synchronized the main list.
<p>The ViewHolders handle the events from the users and allow or disallow an action depending the current situation with the ActionMode and the item selection status.
<p>_Adapter_ and _ViewHolders_, have some configuration where the developer can customize the behaviors. Description of the setters are in the respective wiki pages.<br/>
Important thing to mention is that, the Adapter works on the list you pass, therefore, always create a copy by passing `new ArrayList<T>(originalList);` (this can change in the future if requested).

- [How to use](./5.x-%7C-How-to-use)<br/>
Short step-by-step for Adapter creation and initialization

- [Item interfaces](./5.x-%7C-item-interfaces)<br/>
`IFlexible` `IExpandable` `IHeader` `IHolder` `ISectionable` `IFilterable` `IAnimable`

- [ViewHolders]<br/>
`FlexibleViewHolder` `ExpandableViewHolder`

- [Selection modes]<br/>
`IDLE` `SINGLE` `MULTI`

- [Restore deleted items]

- [FastScroller]

- [Search Filter]

- [Headers and Sections](5.x-%7C-Headers-and-Sections)

- [Expandable methods]

- [Drag&Drop and Swipe](5.x-%7C-Drag&Drop-and-Swipe)

- [Adapter Animations]

###### Helpers for 5.x (coming soon)

- [ActionModeHelper]

- [UndoHelper]

- [AnimatorHelper]