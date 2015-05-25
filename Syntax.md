## [See LibGDX forum thread for basics.](http://www.badlogicgames.com/forum/viewtopic.php?f=17&t=18843)

Note that all attributes can be parser arguments (_${argumentId}_), preferences (_#preferenceName.preference_ / _#preferenceNameFromDefaultPreferences_), i18n bundle lines (_@bundleName.line_ / _@lineFromDefaultBundle_ / _@line|formatArgument1|argument2_) or methods (_&actionContainerId.methodName_ / _&methodName_ / _&fieldName_ / _&actorConsumerId_). When an attribute expects an action, method ID has to be passed and & operator can be omitted.

Actions can be defined by registering an ActionContainer (a class which methods - and optionally fields - will be found by name using reflection) or an ActorConsumer (an alternative that does not rely on reflection, but a separate class has to be created for each action - might be useful for actions used very often). See Lml class docs for more info.

Attribute parsing order is UNDETERMINED and colliding attributes (for example - _scale_ and _scaleX/scaleY_) should not be used; in such situations, avoid using general settings (continuing the example, use _scaleX=1.2 scaleY=1.3_ instead of _scale=1.2 scaleY=1.3_). Attribute and tag names are _case-insensitive_.

### Common tag attributes
* **id (String)** - maps the actor by the selected ID, allowing it to be retrieved by the passed string. This allows to reference a specific actor from the template, without having to create it manually.
* **style, class (String)** - specifies the look of the actor. Default style is used if attribute is missing. Note that if an action is passed, it will NOT receive the actor as attribute, as most widgets consume the style in the constructor (so they are not even created when the attribute is being parsed).
* **onClick, click (action)** - adds a ClickListener to the actor that will invoke the selected action (passing actor as argument) when the actor is clicked.
* **onChange, change (action)** - adds a ChangeListener to the actor that will invoke the selected action when actor's state is changed (for example - click on a non-disabled button, changing value of a slider).
* **onCreate, create (action)** - invokes the selected action (with the actor as argument, if the action is not non-arg method) when the actor is being built. Can be used to customize the widget in pretty much any way.
* **visible (boolean)** - see Actor#setVisible.
* **touchable (String; parsed to Touchable enum - has to match the exact name)** - see Actor#setTouchable.
* **scale (float)** - see Actor#setScale.
* **scaleX (float)** - see Actor#setScaleX.
* **scaleY (float)** - see Actor#setScaleY.
* **tooltip (String)** - adds a Tooltip widget to the actor. Tooltip will be displayed after a short delay when the cursor is hovering over the actor and follow the cursor until it exits the actor. Note: tooltips are planned to be refactored - they will no longer be tag attributes; instead, they will be created by using separate tags, attached to the first parental tag they are initiated in.
* **tooltipId (String)** - allows to customize the tooltip by mapping it by ID.
* **tooltipStyle (String)** - customizes the look of the tooltip. Style has to be present in the Skin.
* **debug (boolean)** - see Actor#setDebug.
* **userObject (Object/action)** - see Actor#setUserObject. If an action (&) is passed, it will be immediately invoked (consuming the actor) and its result will be set as the user object.

Layout - extends common tags with:
* **fillParent (boolean)**: see Layout#fillParent.

# Tags
These are the widgets that are expected and properly parsed by the LML parser. Note that the tag can have any attributes that are registered for its parents (for example, Layout is the father of List, so "fillParent" tag is available for `<list>`). "Parental" tag is opened and closed in separate entities (for example: `<tag>...</tag>`), opposed to "child" tag, closed upon opening (`<tag/>`). Parental tags decide how plain text is parsed between them and how other tags between their opening and closing entity are added.

### Empty
* **Actor:** Actor (as child)/Group (as parent).
* **Father:** common.
* **Aliases:** empty, blank, null, placeholder.
* **Child:** creates an empty Actor that can be used as placeholder in tables etc.
* **Parental:** creates a new Group actor that adds the children to itself. Plain texts are added as Labels. This widget should generally not be used as parent, as there are widgets much easier to customize.

### Image
* **Actor:** Image.
* **Father:** common.
* **Aliases:** image, icon, img.
* **Child:** creates a new image with the specified Drawable.
* **Parental:** image cannot be a parent. Strict parser throws errors for widgets or plain text between image tags.
* **Attributes:**
  * **style, class, src (String)**: instead of looking for a style, this attribute will look for a Drawable (TextureRegion) with the selected ID.
  * **imageAlign, imgAlign (String; parsed to Alignment enum - has to match exact name)**: see Image#setAlign.
  * **scaling (String; parsed to Scaling enum)**: see Image#setScaling.

### Progress bar
* **Actor:** ProgressBar.
* **Father:** layout.
* **Aliases:** progressBar, progress, loadingBar, loading.
* **Child:** creates a new ProgressBar. If values are not specified, default range will be 0-1.
* **Parental:** progress bar cannot be a parent. Strict parser throws errors for widgets or plain text between its tags.
* **Attributes:**
  * **value (float)**: initial progress bar value. Defaults to min value.
  * **disabled (boolean)**: see ProgressBar#setDisabled.
  * **stepSize (float)**: bar's step size. If not given, bar will have a total of 100 steps. If the value ends with a '%', step size will be (max - min) * valueBeforePercent. Note that min, max, step size and vertical are required upon widget initiation and if actions are referenced in these attributes, they will not receive the progress bar as argument.
  * **vertical (boolean)**: true if you want the bar to be vertical.
  * **min, max (float)**: these arguments determine the range of progress bar. Min cannot be greater than max.
  * **animateDuration (float)**: see ProgressBar#setAnimateDuration.
  * **onComplete (action)**: adds a listener that fires the selected action when the bar value reaches its max value.

### Slider
* **Actor:** Slider.
* **Father:** progress bar.
* **Aliases:** slider.
* **Child:** creates a new Slider. If values are not specified, default range will be 0-1.
* **Parental:** slider cannot be a parent. Strict parser throws errors for widgets or plain text between its tags.

### Stack
* **Actor:** Stack.
* **Father:** layout.
* **Aliases:** stack.
* **Child:** creates a new empty Stack. Not advised, there are better placeholders.
* **Parental:** adds the children to the created Stack. Plain text is added as labels. Widgets are rendered on top of each other.

### Vertical group
* **Actor:** VerticalGroup.
* **Father:** layout.
* **Aliases:** vertical, verticalGroup.
* **Child:** creates a new empty VerticalGroup. Not advised, there are better placeholders.
* **Parental:** adds the children to the created VerticalGroup (simplified, vertical Table). Plain text is added as labels.
* **Attributes:**
  * **groupAlign (String; parsed to Alignment enum - has to match exact name)**: see VerticalGroup#align.
  * **groupPad (float)**: see VerticalGroup#pad. Note that attribute name is so verbose to avoid collisions with Table child attribute (arguably more common) - pad.
  * **groupPadLeft, groupPadRight, groupPadTop, groupPadBottom (float)**: see VerticalGroup padding methods.
  * **groupFill (boolean)**: see VerticalGroup#fill.
  * **groupSpace, groupSpacing (float)**: see VerticalGroup#space.
  * **reverse (boolean)**: see VerticalGroup#reverse.

### Horizonal group
* **Actor:** HorizonalGroup.
* **Father:** layout.
* **Aliases:** horizontal, horizontalGroup.
* **Child:** creates a new empty HorizonalGroup. Not advised, there are better placeholders.
* **Parental:** adds the children to the created HorizonalGroup (simplified, horizontal Table). Plain text is added as labels.
* **Attributes:**
  * **groupAlign (String; parsed to Alignment enum - has to match exact name)**: see HorizonalGroup#align.
  * **groupPad (float)**: see HorizonalGroup#pad.
  * **groupPadLeft, groupPadRight, groupPadTop, groupPadBottom (float)**: see HorizonalGroup padding methods.
  * **groupFill (boolean)**: see HorizonalGroup#fill.
  * **groupSpace, groupSpacing (float)**: see HorizonalGroup#space.
  * **reverse (boolean)**: see HorizonalGroup#reverse.

### Label
* **Actor:** Label.
* **Father:** common.
* **Aliases:** label, text, li.
* **Child:** creates a new Label. Content should be chosen with "text" attribute. Note that plain text without any tags is often parsed as a label in most groups, including Table.
* **Parental:** creates a new Label, with will have the text appended between tags set as its content. Labels cannot widget children.
* **Attributes:**
  * **text, value (String)**: becomes the content of the label. Bundle keys (proceeded with @) are advised. Attribute is optional, especially if the label is parental - label text can be passed between tags (`<label>@someBundleKey</label>` is equivalent to `<label text="@someBundleKey"/>`).
  * **textAlign (String parsed to Alignment enum)**: see Label#setAlignment.
  * **wrap (boolean)**: see Label#setWrap.
  * **ellipsis (boolean)**: see Label#setEllipsis.
  * **multiline (any)**: if this attribute is present, parental Labels do not ignore new lines. Normally, text in multiple lines would be appended to a parental label as one line - this attribute prevents it. Note that this attribute does not have to be present if the bundle line contains a new line character, for example; this affects only how the plain text in multiple lines between label tags is handled. Multiline meta-data is kept using Actor#setUserObject.

### List
* **Actor:** List.
* **Father:** layout.
* **Aliases:** list, ul.
* **Child:** creates a new List<String> (Scene2D UI widget).
* **Parental:** creates a new List<String> which adds plain text and Label widgets as list items. Other widgets are not permitted.
* **Attributes:**
  * **selected (int)**: index of selected item, set after list parsing. Selection meta-data is kept using Actor#setUserObject.

### Split pane
* **Actor:** SplitPane.
* **Father:** layout.
* **Aliases:** splitPane, splitable, split.
* **Child:** creates a new empty SplitPane.
* **Parental:** creates a SplitPane that will add any two widgets between its tags as children. If more widgets are defined (and parser is strict), exception will be thrown. Parses plain text to Labels and adds them as children.
* **Attributes:**
  * **vertical (boolean)**: if true, pane will be vertical. Note that this needs to be parsed before the widget is created, so if an action (&) is used, it will not receive the widget as parameter.
  * **splitAmount (float)**: see SplitPane#setSplitAmount.
  * **minSplitAmount (float)**: see SplitPane#setMinSplitAmount.
  * **maxSplitAmount (float)**: see SplitPane#setMaxSplitAmount.

### Text field
* **Actor:** TextField.
* **Father:** layout.
* **Aliases:** textField, input, textInput.
* **Child:** creates a new empty TextField.
* **Parental:** creates a TextField that will append plain text to its content. New lines are ignored. Cannot have widget children.
* **Attributes:**
  * **text, value (String)**: initial content of the TextField. Preferred way to set initial text if selection methods are used.
  * **cursorPosition, cursor (int)**: see TextField#setCursorPosition.
  * **passwordMode, password (boolean)**: see TextField#setPasswordMode.
  * **passChar, passwordCharacter (char)**: see TextField#setPasswordCharacter.
  * **onlyFontChars, fontOnlyChars (boolean)**: see TextField#setOnlyFontChars.
  * **focusTraversal (boolean)**: see TextField#setFocusTraversal.
  * **textAlign (String parsed to Alignment enum)**: see TextField#setAlignment.
  * **blinkTime (float)**: see TextField#setBlinkTime.
  * **message (String)**: see TextField#setMessageText.
  * **selectAll (boolean)**: if true, invokes TextField#selectAll.
  * **selectionStart, selectionEnd (int)**: see TextField#setSelection. If only selectionStart is passed, will select (start)-(length-1); if only selectionEnd is passed, will select (0)-(end).

### Text area
* **Actor:** TextArea.
* **Father:** text field.
* **Aliases:** textArea, inputArea, area.
* **Child:** creates a new empty TextArea.
* **Parental:** creates a TextArea that will append plain text to its content. Cannot have widget children. Contrary to text field, honors new lines.

To be continued.