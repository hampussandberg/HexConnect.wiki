## Introduction
As the Serial Monitor will have a lot of graphical elements displayed on the screen I created a GUI library to manage all these elements.  
**FILES:** [Source](https://github.com/hampussandberg/Serial-Monitor-Project/blob/master/Software/freertos-serial-monitor/src/drivers/simple_gui.c), [Header](https://github.com/hampussandberg/Serial-Monitor-Project/blob/master/Software/freertos-serial-monitor/include/drivers/simple_gui.h), [Config](https://github.com/hampussandberg/Serial-Monitor-Project/blob/master/Software/freertos-serial-monitor/include/simple_gui_config.h)  

## Elements

### Object (GUIObject)
<p align="center">
  <img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/images/software/GUIObject.png" alt="GUIObject"/>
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

		GUIDisplayState displayState;

		/* Border */
		GUIBorder border;
		uint32_t borderThickness;
		uint16_t borderColor;
	} GUIObject;

### Button (GUIButton)
<p align="center">
  <img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/images/software/GUIButton.png" alt="GUIButton"/>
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

		GUIButtonState state;

		/* Pointer to a callback function called when a touch event has happened */
		void (*touchCallback)(GUITouchEvent);

		/* Text - Two rows of text can be displayed and it must have at least one row */
		uint8_t* text[2];
		LCDFontEnlarge textSize[2];

		uint32_t numOfChar[2];		/* These three are calculated automatically in GUI_AddButton */
		uint32_t textWidth[2];		/* --------------------------------------------------------- */
		uint32_t textHeight[2];		/* --------------------------------------------------------- */
	} GUIButton;

### Text box (GUITextBox)
<p align="center">
  <img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/images/software/GUITextBox.png" alt="GUITextBox"/>
</p>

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
	} GUITextBox;


### Container (GUIContainer)
<p align="center">
  <img src="https://raw.githubusercontent.com/hampussandberg/Serial-Monitor-Project/master/Documentation/images/software/GUIContainer.png" alt="GUIContainer"/>
</p>

	typedef struct
	{
		/* Basic information about the object */
		GUIObject object;

		GUIHideState contentHideState;

		/* Store a pointer to all the object on the page for easy access and small footprint */
		GUIButton* buttons[guiConfigNUMBER_OF_BUTTONS];
		GUITextBox* textBoxes[guiConfigNUMBER_OF_TEXT_BOXES];
	} GUIContainer;