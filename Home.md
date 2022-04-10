[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://standwithukraine.pp.ua)

# Welcome to the _FlexibleAdapter_ Wiki

The library has been completely rebuilt, deeply optimized and classes refactored in order to have a multitude of functionalities inside an <u>unique library</u>, without the need to adapt the code among not compatible third libraries.

Thanks to the new concept of _item interfaces_, which internally hold some precious flags, the Adapter can distinguish the status of each item and performs actions on them keeping synchronized the main list.

The ViewHolders receive the events from the users and allow or disallow an action depending the current situation with the ActionMode and the item selection status.

_Adapter_ and _ViewHolders_, have some configuration where the developer can customize the behaviors for the own use case.

<div align="center">

![Layout Linear](https://github.com/davideas/FlexibleAdapter/blob/master/screenshots/wiki_layout_linear.png)
![Layout Grid](https://github.com/davideas/FlexibleAdapter/blob/master/screenshots/wiki_layout_grid.png)
![Layout Staggered Grid](https://github.com/davideas/FlexibleAdapter/blob/master/screenshots/wiki_layout_staggered_grid.png)

</div>

## Tutorial of the functionalities

### The basics

- [Library structure](./5.x-%7C-Library-Structure)<br>
Classes and package organization

- [Setting Up](./5.x-%7C-Setting-Up)<br>
Short step-by-step for Adapter creation and initialization

- [Setting Up Advanced](./5.x-%7C-Setting-Up-Advanced)<br>
More advanced configuration and how _FlexibleAdapter_ can be extended and customized

- [Item interfaces](./5.x-%7C-Item-Interfaces)<br>
`IFlexible` `IExpandable` `IHeader` `ISectionable` `IFilterable` `IHolder`

- [ViewHolders](./5.x-%7C-ViewHolders)<br>
`FlexibleViewHolder` `ExpandableViewHolder` `AnimatedViewHolder`

- [Callbacks](./5.x-%7C-Callbacks)<br>
Events generated from the Adapter and from the ViewHolders

- _[Migrations](./Migrations)_<br>
If you early adopted a beta version and want to upgrade to the most recent release


### More deep into the functionalities

- [Update Data Set](5.x-%7C-Update-Data-Set)<br>
How to update the data set when a new list is fetched

- [Selection modes](./5.x-%7C-Selection-Modes)<br>
`IDLE` `SINGLE` `MULTI`

- [Headers and Sections](5.x-%7C-Headers-and-Sections)<br>
The most searched functionality<br>
Here 2 use cases are presented to create sections with _clickable sticky_ headers

- [Scrollable Headers and Footers](5.x-%7C-Scrollable-Headers-and-Footers)<br>
Special items that lay at first and last positions, but scroll along with main items

- [Expandable items](5.x-%7C-Expandable-items)<br>
Discover the functionalities around the expandable item that have been implemented

- [Drag&Drop and Swipe](5.x-%7C-Drag&Drop-and-Swipe)<br>
Pre-implemented `ItemTouchHelperCallback`

- [EndlessScroll / On Load More](5.x-%7C-On-Load-More)<br>
How to automatically load more items on the top OR on the bottom of the list (with custom limits)

- [Search Filter](5.x-%7C-Search-Filter)<br>
Asynchronous process with synchronization animations

- [FastScroller](5.x-%7C-FastScroller)<br>
Imported library, but improved a lot in order to fit into _FlexibleAdapter_

- [Adapter Animations](5.x-%7C-Adapter-Animations)<br>
Fully customizable entry and scrolling animations<br>
Item animation coherent with scrolling animations

- [Third party Layout Managers](5.x-%7C-Third-party-Layout-Managers)<br>
Allow thirds Layout Managers to work with FlexibleAdapter

- [Payload](5.x-%7C-Payload)<br>
Predefined events in an Enumeration


### UI extension :eyeglasses:

- [Smooth Layout Managers](5.x-%7C-Smooth-Layout-Managers)<br>
Layout Managers that support Smooth scrolling

- [Flexible Item Decoration](5.x-%7C-Flexible-Item-Decoration)<br>
Advanced item decoration that can display the Section gaps, item offsets and custom dividers

- [Utils](5.x-%7C-Utils)<br>
Highlight text, accent color fetching and Dynamic background colors with ripple

- [ActionModeHelper](5.x-%7C-ActionModeHelper)<br>
It's now very easy to add the `ActionMode` and manage multiple selections with _FlexibleAdapter_

- [AnimatorHelper](5.x-%7C-AnimatorHelper)<br>
Simplify the way to add animators for scroll animations

- [EmptyViewHelper](5.x-%7C-EmptyViewHelper)<br>
Simplify the handling of empty views.

- [UndoHelper](5.x-%7C-UndoHelper)<br>
A new way to restore deleted items


### Others _experimental_ extensions

- [LiveData](Extensions-%7C-LiveData)<br>
Independent extension library to transform LiveData into Adapter items

- [Databinding](Extensions-%7C-Databinding)*<br>
Independent extension library for Databinding


### Demo App

- [MainActivity & Fragments](5.x-%7C-Demo-App)<br>
How the demo app is organized

<br>\* = _Under revision!_

_<div align="right">[Start the Tutorial >](./5.x-%7C-library-structure)</div>_