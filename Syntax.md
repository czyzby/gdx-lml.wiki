## [See LibGDX forum thread for basics.](http://www.badlogicgames.com/forum/viewtopic.php?f=17&t=18843)

Note that all attributes can be parser arguments (_${argumentId}_), preferences (_#preferenceName.preference_ / _#preferenceNameFromDefaultPreferences_), i18n bundle lines (_@bundleName.line_ / _@lineFromDefaultBundle_ / _@line|formatArgument1|argument2_) or methods (_&actionContainerId.methodName_ / _&methodName_ / _&fieldName_ / _&actorConsumerId_). When an attribute expects an action, method ID has to be passed and & operator can be omitted.

Actions can be defined by registering an ActionContainer (a class which methods - and optionally fields - will be found by name using reflection) or an ActorConsumer (an alternative that does not rely on reflection, but a separate class has to be created for each action - might be useful for actions used very often). See Lml class docs for more info.

Attribute parsing order is UNDETERMINED and colliding attributes (for example - _scale_ and _scaleX/scaleY_) should not be used; in such situations, avoid using general settings (continuing the example, use _scaleX=1.2 scaleY=1.3_ instead of _scale=1.2 scaleY=1.3_). Attribute names are case-insensitive.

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

# Tags
These are the widgets that are expected and properly parsed by the LML parser. Note that the tag can have any attributes that are registered for its parent. "Parental" tag is opened and closed in separate entities (for example: `<tag>...</tag>`), opposed to "child" tag, closed upon opening (`<tag/>`). Parental tags decide how plain text is parsed between them and how other tags between their opening and closing entity are added.

### Empty
* **Father:** common.
* **Aliases:** empty, blank, null, placeholder.
* **Actor:** Actor (as child)/Group (as parent).
* **Child:** creates an empty Actor that can be used as placeholder in tables etc.
* **Parental:** creates a new Group actor that adds the children to itself. Plain texts are added as Labels. This widget should generally not be used as parent, as there are widgets much easier to customize.

### Image
* **Father:** common.
* **Aliases:** image, icon, img.
* **Actor:** Image.
* **Child:** creates a new image with the specified Drawable.
* **Parental:** image cannot be a parent. Strict parser throws errors for widgets or plain text between image tags.
* **Attributes:**
  * **style, class, src (String)**: instead of looking for a style, this attribute will look for a Drawable (TextureRegion) with the selected ID.
  * **imageAlign, imgAlign (String; parsed to Alignment enum - has to match exact name)**: see Image#setAlign.
  * **scaling (String; parsed to Scaling enum)**: see Image#setScaling.

To be continued.