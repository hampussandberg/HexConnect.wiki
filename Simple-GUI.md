## Index
**[Introduction](#introduction)**  

**[Elements](#elements)**
- [Object (GUIObject)](#object-guiobject)
- [Button (GUIButton)](#button-guibutton)
- [Label (GUILabel)](#label-guilabel)
- [Static Text Box (GUIStaticTextBox)](#static-text-box-guistatictextbox)
- [Alert Box (GUIAlertBox)](#alert-box-guialertbox)
- [Container (GUIContainer)](#container-guicontainer)  

**[Layer management](#layer-management)**
- [Hardware](#hardware)
- [Memory and blending](#memory-and-blending)
- [Dirty zones](#dirty-zones)

**[Fonts and anti-aliasing](#fonts-and-anti-aliasing)**

***

## Introduction
**TODO:** Update with newest version of the files  

As the Serial Monitor will have a lot of graphical elements displayed on the screen I created a GUI library to manage all these elements.  
**FILES:** [Source](https://github.com/hampussandberg/Serial-Monitor-Project/blob/master/Software/freertos-serial-monitor/src/drivers/simple_gui.c), [Header](https://github.com/hampussandberg/Serial-Monitor-Project/blob/master/Software/freertos-serial-monitor/include/drivers/simple_gui.h), [Config](https://github.com/hampussandberg/Serial-Monitor-Project/blob/master/Software/freertos-serial-monitor/include/simple_gui_config.h)  

The basic principle behind **Simple GUI** is that each element has an unique ID that is used when the element is changed or accessed in some way. To make things simple Simple GUI includes a config file that you have to create where all the ID's are defined. An example of such a file can be found [here](https://github.com/hampussandberg/Serial-Monitor-Project/blob/master/Software/freertos-serial-monitor/include/simple_gui_config.h)

## Elements

### Object (GUIObject)
<p align="center">
  <img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/version-2/images/simple-gui/simple-gui-guiobject.png" alt="GUIObject"/>
</p>

The **GUIObject** is declared as a struct seen below. This is the basic building block of Simple GUI which all other elements have an instance of. It's here the ID is located as well as basic position and size of the object. There's also a layer parameter that controls which layer the object is part of.  

```c
/*
 * @name	GUIObject
 * @brief	-	The basic object i Simple GUI. All other elements have a
 * 				GUIObject in them.
 * 			-	The GUIObject manages the position and size of the object
 * 				and it's border.
 */
typedef struct
{
	/* Unique ID set in simple_gui_config.h for each GUI object */
	uint32_t id;

	/* Position and size */
	uint16_t xPos;
	uint16_t yPos;
	uint16_t width;
	uint16_t height;

	/* Layer where the object is */
	GUILayer layer;

	/* The display state of the object */
	GUIDisplayState displayState;

	/* Border */
	GUIBorder border;
	uint32_t borderThickness;
	guiColor borderColor;

	/* Which page in the container the object should be on */
	GUIContainerPage containerPage;
} GUIObject;
```


### Button (GUIButton)
<p align="center">
  <img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/version-2/images/simple-gui/simple-gui-guibutton.png" alt="GUIButton"/>
</p>

A **GUIButton** is a button that can be pressed by the user and result in an action. Each button can have a callback function that will be called whenever a touch event on that button has happened.  

```c
/*
 * @name	GUIButton
 * @brief	- 	A button with a callback function which are called when running
 * 				the function GUI_CheckAllActiveButtonsForTouchEventAt() with
 * 				appropriate arguments.
 * 			- 	A button can have either one or two rows of text. No check is
 * 				done to make sure the text will fit inside the button so the
 * 				user has to make sure the button is big enough.
 * 			- 	The maximum length of the text is determined by the text
 * 				variable you send when calling the GUI_AddButton function. You
 * 				have to make sure you don't send any bigger text than this
 * 				using the GUI_SetButtonTextForRow function as that will
 * 				probably corrupt data! Think of it as static from when
 * 				compiling.
 */
typedef struct
{
	/* Basic information about the object */
	GUIObject object;

	/* Colors */
	guiColor state1TextColor;
	guiColor state1BackgroundColor;
	guiColor state2TextColor;
	guiColor state2BackgroundColor;
	guiColor pressedTextColor;
	guiColor pressedBackgroundColor;

	/* The state of the button */
	GUIButtonState buttonState;
	GUIButtonState lastButtonState;

	/* Pointer to a callback function called when a touch event has happened */
	void (*touchCallback)(GUITouchEvent, uint32_t);

	/* Two rows of text can be displayed and it must have at least one row */
	char* text[2];
	FONT* font;

	uint32_t numOfChar[2];		/* These three are calculated automatically */
	uint32_t textWidth[2];		/* ---------------------------------------- */
	uint32_t textHeight[2];		/* ---------------------------------------- */
} GUIButton;
```

### Label (GUILabel)

A **GUILabel** is a rectangle which can display two rows of text with different color for each row. Texts, colors, fonts in labels can be changed.

```c
/*
 * @name	GUILabel
 * @brief	- 	A rectangle which can display two rows of text with different
 * 				color for each row.
 * 			-	Texts, colors, fonts in labels can be changed
 */
typedef struct
{
	/* Basic information about the object */
	GUIObject object;

	/* Colors */
	guiColor backgroundColor;
	guiColor textColor[2];

	/* Two rows of text can be displayed and it must have at least one row */
	char* text[2];
	FONT* font;

	uint32_t numOfChar[2];		/* These three are calculated automatically */
	uint32_t textWidth[2];		/* ---------------------------------------- */
	uint32_t textHeight[2];		/* ---------------------------------------- */
} GUILabel;
```

### Static Text Box (GUIStaticTextBox)

A **GUIStaticTextBox** 

```c
/*
 * @name	GUIStaticTextBox
 * @brief	-	Used to display a simple static text in a box, i.e. something
 * 				that doesn't need to updated that often and is more aimed
 * 				towards informational text
 * 			-	The position and dimensions can be set using the object
 * 			-	Background and text color can be set independently
 * 			-	A font should be set for the text
 * 			-	Text can be aligned vertically to left, center or right using
 * 				textAlignment
 * 			-	The text string will automatically switch rows when needed,
 * 				this is done by looking for space characters and cutting the
 * 				string there
 * 			-	If there is a word in the text string that is longer than text
 * 				box an error will be generated
 * 			-	If the text string is longer than what will fit in the whole
 * 				text box, the end will be cut off
 */
typedef struct
{
	/* Basic information about the object */
	GUIObject object;

	/* Colors */
	guiColor backgroundColor;
	guiColor textColor;

	/* Pointer to the text and a font. Vertical text alignment */
	char* text;
	FONT* font;
	GUITextAlignment textAlignment;
} GUIStaticTextBox;
```

### Alert Box (GUIAlertBox)

A **GUIAlertBox**  
Has to be enabled by defining **GUI_ALERT_BOX_ENABLED** in the config file.

```c
#ifdef GUI_ALERT_BOX_ENABLED
/* ========================================================================= */
/*
 * GUIAlertBoxCallbackButton - used by the callback function to tell which
 * button was pressed.
 */
typedef enum
{
	GUIAlertBoxCallbackButton_Close,
	GUIAlertBoxCallbackButton_Left,
	GUIAlertBoxCallbackButton_Right,
} GUIAlertBoxCallbackButton;

/*
 * @name	GUIAlertBox
 * @brief	-	A rectangular box with a title, close button, info text and two
 * 				buttons.
 * 			-	When one of the buttons are pressed the corresponding callback
 * 				function will be called.
 * 			-	The position and dimensions can be set using the object.
 * 			-	There are various color choices for flexibility.
 * 			-	The left and right button can have two rows of text.
 * 			-	The font is used for all elements of the alert box.
 * 			-	titleHeight sets the height of the title bar and also the
 * 				height of the close button.
 * 			-	leftRightButtonHeight sets the height of the left and right
 * 				button.
 * 			-	padding controls the padding of the info text and left/right
 * 				button.
 * 			-	Dimension for the info text is calculated automatically based
 * 				on the other dimension. This means you have to for example
 * 				increase the object width/height if you can't fit all of the
 * 				info text you want.
 * 			-	The text in the info is center-aligned.
 * 			-	The GUI objects should not be touched by the user, but are also
 * 				reset in case they were. (Better safe than sorry).
 */
typedef struct
{
	/* Basic information about the object */
	GUIObject object;

	/* Colors */
	guiColor backgroundColor;
	guiColor titleBackgroundColor;
	guiColor titleTextColor;
	guiColor infoTextColor;
	guiColor buttonTextColor;
	guiColor leftButtonColor;
	guiColor rightButtonColor;

	/*
	 * Pointer to callback functions that are called when a button has been
	 * pressed
	 */
	void (*actionButtonPressed)(GUIAlertBoxCallbackButton);

	/* Title, info text and button texts */
	char* title;
	char* infoText;
	char* leftButtonText[2];
	char* rightButtonText[2];
	FONT* font;

	/* Dimensions and Padding */
	uint16_t titleHeight;
	uint16_t leftRightButtonHeight;
	GUIPadding padding;

	/* Internal stuff - Do not touch! */
	GUILabel titleLabel;
	GUIStaticTextBox infoTextBox;
	GUIButton closeButton;
	GUIButton leftButton;
	GUIButton rightButton;
} GUIAlertBox;
#endif
```


### Button Grid Box (GUIButtonGridBox)

A **GUIButtonGridBox**  
Has to be enabled by defining **GUI_BUTTON_GRID_BOX_ENABLED** in the config file.

```c
#ifdef GUI_BUTTON_GRID_BOX_ENABLED
/* ========================================================================= */
/*
 * @name	GUIButtonGridBox
 * @brief	-	A rectangular box with a title, close button, optional label
 * 				column and a grid of buttons.
 * 			-	When a button is pressed actionButtonPressed will be called
 * 				with the row and column for the pressed button as parameters.
 * 			-	The position and dimensions can be set using the object
 * 			-	There are various color choices for flexibility.
 * 			-	The buttons in the grid can have one row of text.
 * 			-	If a certain position in the grid should be empty, just don't
 * 				set that button's text to anything, or set it to 0.
 * 			-	The font is used for all elements of the button grid box.
 * 			-	titleHeight sets the height of the title bar and also the
 * 				height of the close button.
 * 			-	Dimensions for the button grid and optional label column are
 * 				calculated automatically according to the dimension of the box
 * 				and it's padding.
 */
typedef struct
{
	/* Basic information about the object */
	GUIObject object;

	/* Colors */
	guiColor backgroundColor;
	guiColor titleBackgroundColor;
	guiColor titleTextColor;
	guiColor labelsBackgroundColor;
	guiColor labelsTextColor;
	guiColor buttonsState1TextColor;
	guiColor buttonsState1BackgroundColor;
	guiColor buttonsState2TextColor;
	guiColor buttonsState2BackgroundColor;
	guiColor buttonsPressedTextColor;
	guiColor buttonsPressedBackgroundColor;

	/*
	 * Pointer to callback functions that are called when a button has been
	 * pressed
	 * Parameters: Row, Column
	 */
	void (*actionButtonPressed)(uint32_t, uint32_t);

	/* Title, info text and button texts */
	char* title;
	char* labelText[GUI_BUTTON_GRID_MAX_ROWS];
	/* A button with the text set to 0 will not be used */
	char* buttonText[GUI_BUTTON_GRID_MAX_ROWS][GUI_BUTTON_GRID_MAX_COLUMNS];
	FONT* font;

	/* Dimensions and Padding */
	uint16_t titleHeight;
	bool labelColumnEnabled;
	uint32_t numOfRows;
	uint32_t numOfColumns;
	GUIPadding padding;

	/*
	 * Internal stuff - Do not touch!
	 * The memory for these objects are allocated static to make things more
	 * deterministic.
	 * This of course increase the total memory usage.
	 * TODO: Switch to dynamic memory allocation?
	 */
	GUILabel titleLabel;
	GUIButton closeButton;
	GUILabel label[GUI_BUTTON_GRID_MAX_ROWS];
	GUIButton button[GUI_BUTTON_GRID_MAX_ROWS][GUI_BUTTON_GRID_MAX_COLUMNS];
} GUIButtonGridBox;
#endif
```

### Button List (GUIButtonList)
A **GUIButtonList**  
Has to be enabled by defining **GUI_BUTTON_LIST_ENABLED** in the config file.

```c
#ifdef GUI_BUTTON_LIST_ENABLED
/* ========================================================================= */
/*
 * @name	GUIButtonList
 * @brief	-	TODO
 */
typedef struct
{
	/* Basic information about the object */
	GUIObject object;

	/* Colors */
	guiColor backgroundColor;
	guiColor titleBackgroundColor;
	guiColor titleTextColor[2];
	guiColor buttonsState1TextColor;
	guiColor buttonsState1BackgroundColor;
	guiColor buttonsState2TextColor;
	guiColor buttonsState2BackgroundColor;
	guiColor buttonsPressedTextColor;
	guiColor buttonsPressedBackgroundColor;

	/*
	 * Pointer to callback functions that are called when a button has been
	 * pressed
	 * Parameters: uint32_t ButtonListId, uint32_t ButtonIndex
	 */
	void (*actionButtonPressed)(uint32_t, uint32_t);

	/* Title text, one for each page */
	char* title[GUI_BUTTON_LIST_MAX_PAGES][2];
	bool titleEnabled;
	FONT* titleFont;
	/* A button with the text set to 0 will be considered empty in the list */
	char* buttonText[GUI_BUTTON_LIST_MAX_BUTTONS][2];
	bool buttonIsStaticText[GUI_BUTTON_LIST_MAX_BUTTONS];
	FONT* buttonFont;

	/* Pages and item per page */
	uint16_t numOfPages;
	uint16_t numOfButtonsPerPage;

	/*
	 * Internal stuff - Do not touch!
	 * The memory for these objects are allocated static to make things more
	 * deterministic.
	 * This of course increase the total memory usage.
	 * TODO: Switch to dynamic memory allocation?
	 */
	GUILabel titleLabel;
	GUIButton button[GUI_BUTTON_LIST_MAX_BUTTONS_PER_PAGE];
	GUIButton previousPageButton;
	GUIButton nextPageButton;
	uint16_t activePage;
	uint16_t listItemHeight;
} GUIButtonList;
#endif
```

### Container (GUIContainer)
<p align="center">
  <img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/version-2/images/simple-gui/simple-gui-guicontainer.png" alt="GUIContainer"/>
</p>

A **GUIContainer** is a container that can hold other GUI elements, including other containers. This is to make it easier to display or hide many element with a single function call.  

A container can have different pages where each page can have different or the same elements on it. This can be used to create a multipage sidebar for example in order to display more items in small part of the screen. To change between different pages in the container one can add two buttons to the interface which will call the _ GUI_ChangePageOfContainer_ function with appropriate arguments.  

	typedef struct GUIContainer GUIContainer;	/* We need to typedef here because a GUIContainer can contain other GUIContainers */
	struct GUIContainer
	{
		/* Basic information about the object */
		GUIObject object;

		GUIHideState contentHideState;

		/* Colors */
		uint16_t backgroundColor;

		/* Store a pointer to all the object on the page for easy access and small footprint */
		GUIButton* buttons[guiConfigNUMBER_OF_BUTTONS];
		GUITextBox* textBoxes[guiConfigNUMBER_OF_TEXT_BOXES];
		GUIContainer* containers[guiConfigNUMBER_OF_CONTAINERS];

		/* The active page of the container, starts at GUIContainerPage_None */
		GUIContainerPage activePage;

		/* Pointer to a callback function called when a touch event has happened */
		void (*touchCallback)(GUITouchEvent, uint16_t, uint16_t);
	};

***

## Layer management

### Hardware
With the move to the STM32F429 processor I decided to rethink the layer management which was non-existent in the previous version. The LTDC-controller in the STM32F429 has hardware support for two layers that can be switched between however you want but I wanted something more flexible with more layers and blending. Fortunately there is another great hardware in the STM32F429 called Chrom‑ART Accelerator or DMA2D. This is a 2-dimensional DMA unit which can blend pixels together and convert between different color formats and it is really simple to use. ST provides a couple of examples on how to use the DMA2D which can be found when downloading the standard libraries.  

<p align="center">
  <img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/version-2/images/simple-gui/simple-gui-layer-management-hardware.png" alt="Layer Management Hardware"/>
</p>

There are some things that are needed to make this layer management work. First is a place to store the data for the different layers. This is preferably done using the SDRAM-controller connected to a SDRAM at a decent size. The [STM32F429 Discovery Board](http://www.st.com/web/catalog/tools/FM116/SC959/SS1532/PF259090) that I'm using has 64 Mbits of SDRAM which is plenty. The memory is also used by the LTDC-controller as a buffer for the screen which means that to display something on the screen all you have to do is write data at the correct place in the SDRAM.  

### Memory and blending
Each layer has it's own space in the memory and can be written to without affecting the other layers at all, which is what we want. When we want to refresh the screen we basically just copy the data from one layer at a time (start with the one at the bottom) to the buffer and blend everything together each time. This means that we need transparency in the pixel data besides the color, this is done using ARGB8888 color format for each layer. When all layers have been moved to the temporary buffer we can move this buffer to the active screen buffer. The reason to do this extra step is to avoid flickering on the screen. By doing the blending of each layer and saving the result in a temporary place it can be done behind the scenes so to say and only the result will be viewable on the screen. If we were to write to the active screen buffer immediately we would see the screen flickering and some times we would see object half-drawn which would be ugly.

<p align="center">
  <img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/version-2/images/simple-gui/simple-gui-layer-management-memory-and-blending.png" alt="Memory and blending"/>
</p>

A program testing the layer capabilities can be seen below. Here there are 3 active layers shown on the screen. Layer 1 contains the tall green square and a black background. Layer 2 contains the red square and layer 3 has the semi-transparent blue square and the small green square.

<p align="center">
  <img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/version-2/images/simple-gui/simple-gui-layer-test.jpg" alt="Test program for layer management"/>
</p>

### Dirty zones
One problem we have now is that if something is changed on a layer we need to do this copy and blending for the whole screen and with all layers. A better way of dealing with this is what I call "dirty zones". Whenever Simple GUI updates an object, let's say a button is pressed and the color should change, it will check what parts of the screen are contaminated, i.e. dirty. The screen is divided into a coarse grid (size can be adjusted depending on the application) where each square is a zone. When an object is updated a function checks which zones the object is part of and mark them as dirty. At a later point when it's time to refresh the screen we only need to check which zones are dirty and then to the copy and blending for those smaller squared zones. This improved the speed quite a lot even on the 320x240 screen used on the STM32F420 Discovery Board, which implies that on the HexMon serial monitor with it's 800x480 screen there should be a significant improvement as well.

**TODO: Image explaining dirty zones**

Below is a photo showing the dirty zone redrawing in action (this is usually not visible but can be activated in the code for easier debugging). The green square has not been fully drawn yet as it takes care of one zone at a time.
<p align="center">
  <img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/version-2/images/simple-gui/simple-gui-dirty-zone-test.jpg" alt="Dirty zone test"/>
</p>

***

## Fonts and anti-aliasing

<p align="center">
  <img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/version-2/images/simple-gui/simple-gui-font-large.jpg" alt="GUI Font Large"/>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/version-2/images/simple-gui/simple-gui-font-small.jpg" alt="GUI Font small"/>
</p>