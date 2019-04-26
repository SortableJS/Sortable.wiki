## This feature is currently only available on the [next-version branch](https://github.com/SortableJS/Sortable/blob/next-version/Sortable.js)
Multi dragging is a powerful tool allowing users to select multiple items at a time within a Sortable list, and drag them as one item across multiple lists or within the same list. This page will go over the behavior of the multi-dragging functionality within SortableJS. It will also cover how to implement it into you project, and customize it to your project’s requirements.

## Behavior
### Selection
For multi-dragging to be possible, there must be a way for the user to select multiple items within the sortable before dragging begins. These items will all be dragged together once the user starts dragging any one of them. For an item to be selected, the user need only click it. If he wishes to deselect a selected item, clicking it again will deselect it.

<img alt="selection-normal" src="https://user-images.githubusercontent.com/30704531/56776976-0866ec00-679d-11e9-9570-1efac5b34353.gif" width="500">

Sortable also allows for the user to select multiple items at a time. If the `SHIFT` key is held down, and an item in the list is clicked, every item in the list from the last selected item to the clicked item will be selected. This emulates the `SHIFT` key functionality in the "add-to-selection" function (selection with `CTRL` key down) in UI systems such as the Windows File Explorer.

<img alt="selection-modified" src="https://user-images.githubusercontent.com/30704531/56777044-47953d00-679d-11e9-94e1-5eff47ee3bfb.gif" width="500">


### Dragging
For the dragging of all the selected items to begin, the user must drag one of the selected items. All the selected items will then disappear (if animation is enabled, they will “fold” into the one selected item that the user is dragging) until the item is dropped.

<img alt="dragstart" src="https://user-images.githubusercontent.com/30704531/56838060-baa8bd00-684a-11e9-91c6-02439b96d1ba.gif" width="500">


### Dropping
Lastly, when the item is dropped in a list, all the selected items that were dragged with it will be “unfolded” into their original orders beside each other at the position the item was dropped. Which specific item the user chose to drag will not affect the final order of the items.

<img alt="drop" src="https://user-images.githubusercontent.com/30704531/56840241-7de1c380-6854-11e9-9e72-6ce559e00ec2.gif" width="500">

## Implementation
### Enable multi-drag
Enabling drag and drop is simple. All you must do is set `multiDrag: true` in the options. However, it is impossible to use multi-dragging in production if a `selectedClass` is not set (see below).
### Selected class
The selected class is the HTML class that will be applied to the selected elements in the list. Set this using the `selectedClass` option.
### onSelect Event
The onSelect event is fired by Sortable when the user selects an item.

### onDeselect Event
The onDeselect event is fired by Sortable when the user deselects an item.


