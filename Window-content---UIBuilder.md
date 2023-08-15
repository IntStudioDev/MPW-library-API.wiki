# Description
The MPW library has a UIBuilder for easy creation of content in windows. It can be used via MPWAPI.

# Most important methods
## CreateScrollRect(Transform parent)
Creates a scrollbar.  
**Parameters:**  
* parent - the object to which the scrollbar will be added, usually the viewport of the window.

## CreateGridLayoutGroup(Transform parent)
Creates an object that lays out its child objects into a grid. It is located in the _UIExtensions.cs_ file, as it does not use any library data.  
**Parameters:**  
* parent - the object to which the grid will be added, usually the viewport of the window.

## CreateAdvancedButton(Transform parent, string text = null, Sprite icon = null, UnityAction buttonAction)
Creates a button with text and an icon (both optional).  
**Parameters:**  
* parent - the object to which the button will be added, usually some layout group.  
* text (optional) - text that shows below the icon if there is an icon, or in the center if there is none.
* icon (optional) - icon that shows above the text if there is an text, or exactly in the center if there is none.
* buttonAction - action that is performed when the button is clicked.

### Example
Creating a normal window, scrollbar, GridLayoutGroup for buttons and 10 simple buttons for example.
```cs
(NormalWindowShell window, RectTransform viewport) = MPWAPI.CreateNormalWindow("Window name");

//creating scrollbar
ScrollRect scrollRect = MPWAPI.CreateScrollRect(viewport);

//creating GridLayoutGroup - an object, with GridLayoutGroup that lays out its child objects into a grid
(RectTransform gridTransform, GridLayoutGroup grid) = UIExtensions.CreateGridLayoutGroup(viewport);
gridTransform.SetPivotAndAnchors(new Vector2(0.5f, 1f), Vector2.up, Vector2.one); //the grid will change relative to the top edge of the viewport
gridTransform.sizeDelta = Vector2.zero; // size reset

scrollRect.content = gridTransform; //set grid to be content that will scroll

// creating simple buttons
for (int i = 0; i < 10; i++)
{
	int i2 = i; //save the index into a new variable
	(RectTransform buttonTransform, Button button) = MPWAPI.CreateAdvancedButton(gridTransform, "Button " + i2, null, () =>
	{
		ModAPI.Notify($"Button {i2} is pressed.");
	});
}
```