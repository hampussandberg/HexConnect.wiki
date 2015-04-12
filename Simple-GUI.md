## Index
**[Introduction](#introduction)**  

**[Elements](#elements)**
- [Object (GUIObject)](#object-guiobject)
- [Button (GUIButton)](#button-guibutton)
- [Label (GUILabel)](#label-guilabel)
- [Text box (GUITextBox)](#text-box-guitextbox)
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
		uint16_t borderColor;

		/* Which page in the container the object should be on */
		GUIContainerPage containerPage;
	} GUIObject;

### Button (GUIButton)
<p align="center">
  <img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/version-2/images/simple-gui/simple-gui-guibutton.png" alt="GUIButton"/>
</p>

A **GUIButton** is a button that can be pressed by the user and result in an action. Each button can have a callback function that will be called whenever a touch event on that button has happened.  

In order for the user to see if the button is pressed or not one can set the different colors for enabled, disabled and pressed. The difference between enabled and disabled is basically that you can have two different colors depending on the GUIButtonState the button is in. This is useful if for example you want the button to have different colors if something is on or off.  

Each button can have up to two rows of text. No control is done to make sure the text rows will fit inside the button so care must be taken so that this does not happen.

	typedef struct
	{
		/* Basic information about the object */
		GUIObject object;

		/* Colors */
		uint16_t enabledTextColor;
		uint16_t enabledBackgroundColor;
		uint16_t disabledTextColor;
		uint16_t disabledBackgroundColor;
		uint16_t pressedTextColor;
		uint16_t pressedBackgroundColor;

		/* The state which the button is in */
		GUIButtonState state;

		/* Pointer to a callback function called when a touch event has happened */
		void (*touchCallback)(GUITouchEvent, uint32_t);

		/* Text - Two rows of text can be displayed and it must have at least one row */
		uint8_t* text[2];
		LCDFontEnlarge textSize[2];

		uint32_t numOfChar[2];		/* These three are calculated automatically in GUI_AddButton */
		uint32_t textWidth[2];		/* --------------------------------------------------------- */
		uint32_t textHeight[2];		/* --------------------------------------------------------- */
	} GUIButton;

### Text box (GUITextBox)
<p align="center">
  <img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/version-2/images/simple-gui/simple-gui-guitextBox.png" alt="GUITextBox"/>
</p>

A **GUITextBox** is a box where a lot of or just a bit of text can be displayed. It can either be set as a static text box by setting the _staticText_ variable during initialization or as a dynamic box by not setting that variable.  

Both the color of the text and the background can be set. There is no transparent background so if a text box should be displayed on top of some other gui element (like a container with blue background) the background color has to be set to the same color.  

	typedef struct
	{
		/* Basic information about the object */
		GUIObject object;

		/* Colors */
		uint16_t textColor;
		uint16_t backgroundColor;

		/* Text */
		uint8_t* staticText;
		LCDFontEnlarge textSize;

		uint32_t staticTextNumOfChar;	/* These three are calculated automatically in GUI_AddTextBox */
		uint32_t staticTextWidth;		/* --------------------------------------------------------- */
		uint32_t staticTextHeight;		/* --------------------------------------------------------- */

		/* Position where the next character will be written. Referenced from the objects origin (xPos, yPos) */
		uint16_t xWritePos;
		uint16_t yWritePos;

		/* Pointer to a callback function called when a touch event has happened */
		void (*touchCallback)(GUITouchEvent, uint16_t, uint16_t);
	} GUITextBox;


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