# LibGDX Markup Language
This is the wiki page dedicated to `gdx-lml` and `gdx-lml-vis` libraries.

## Tutorial
***Note:*** *examples are using `1.6` version syntax, with `:` as macro marker. Older version feature `@` as macro sign.*

LML is a HTML-inspired markup language designed to be parsed to `Scene2D` widgets, allowing you to quickly create your views. Thanks to powerful macros, you this is not just a simple data format (like Android UI) - you can use loops, conditionals, iterations and other tools to easily customize your templates.

LML uses a XML-like structure. While LML templates can be valid XML, the parser is much more forgiving. Your file does not have to use a single root tag or quotations in attributes. In all examples below, the default syntax characters from version `1.6+` are going to be used.

In LML, you work on tags and its attributes. This is a simple tag example:
```
<tag attribute=value>
```
Quotations in assignments are optional, but if you really want to pass these, you can:
```
<tag attribute="value">
<tag attribute='value'>
```
These two will evaluate to the same result as the tag in the first example.

Each tag is converted to a `Scene2D` actor, usually with the same name (although there are many alliases - and you can assign your own as you see fit). You create LML views by constructing structures of tags. Each tag can be parental or a child:
```
<parent>...</parent>
<child/>
```
Child tags are simple actors that can be fully constructed and customized with their tag attributes. They do not depend on any children or need them to work properly. An example might be a slider:
```
<slider min=0 max=100 value=50 stepSize=0.1 animateDuration=0.2 />
```
Sliders do not extend `Group`, so they cannot append any actors, and there is no reason for sliders to parse plain text between their tags.

Widgets like sliders are usually in child tags. As you might guess, attributes are either values used to create the widget (constructor arguments) or simple properties (set through public setter methods). Note that there are ***no*** attributes required to create ***any*** widget: default values will be used instead. For example:
```
<slider/>
<label/>
<textButton/>
```
These tags would create a slider with default min, max and step size, label with no text and empty text button, all using default skin and styles. Default LML tags will never fail to create an actor because of lack of an attribute.

Parent tags, on the other hand, are prepared to parse text or children actors. Or both.

Parental tags decide how plain text and other tags inside them are parsed and appended. Note that overlapping parental tags throw exceptions - LML follows XML rules about closing tags - the last tag that was opened has to be closed first. Since the parser expects that you will close the last tag you opened, this cannot be done:
```
<!-- Throws exception! -->
<label><button>This is not OK.</label></button>
```

Some widgets (for example: our slider) cannot have nested tags or text simply because they cannot do anything with them - a strict parser (default setting) will throw an exception. Others, like label, can only parse plain text:
```
<label>Content.</label>

<!-- Throws exception! -->
<label><button/></label>
```
The first label tag will be converted to a Label with "Content." text. The second will throw an exception, since `Label` actor is not a `Group` and cannot add other widgets.

Most of the other widgets, however, have a way of appending others. The most commonly used group actor is, of course, `Table` (which is also extended by all buttons and windows):
```
<table>
  <label>Some label</label>
  Plain text
  <textButton>Some button</textButton>
</table>
```
As one might expect, `Table` will append children tags to its cells (`Table#add(Actor)`). It also converts plain text to `Label` actors with default style and adds them like to itself, which is also common behavior for most other group tags. Parents can add additional attributes to their children:
```
<label pad=10>Will not work, not in a table</label>
<table>
  <label pad=10>Will be padded</label>
</table>
```
If the actor has no direct `Table` parent (or one of its extensions), including "pad" attribute will most likely cause an exception, as the attribute will be unknown. If the actor is in a table, "pad" will be properly parsed and call `Cell#pad(Value)` method. Having a `Table` parent adds a number of additional attributes that can be used to customize the look of your view.

As a rule of thumb: if there is a setter for a property in an actor class, its tag will be able to parse attribute with a similar name (stripping "set"). For example, since Group has `#setTransform(boolean)` method, all `Group`-extending actor tags can have "transform" attribute that expect a boolean.

If an actor contains component actors of a different type, it can also access its attributes. For example, both `TextButton` and `Window` manage an internal `Label` - if you pass `Label` attributes to their tags, they will be recognized and used to modify the internal `Label` that they use.

There are some exceptions to the naming convention, however. If the setter method name collides with an attribute name that can be given by a parent, these methods are usually assigned to different attributes. For example, both `Table` and `Cell` have `#pad(Value)` method - and since we want to be able to use all `Table` methods even if it is nested inside another table, "tablePad" attribute is used for `Table#pad(Value)` method instead:
```
<table>
  <table tablePad=4 pad=4>...</table>
</table>
```
In this example, the first attribute will set `Table`'s padding and the second with set the padding of table's `Cell` object (of its parent).

You can use spaces in tags and attributes, but they need to be in quotations, as spaces are normally used to separate tag entities. For example, "title" will be properly parsed as one attribute in this template:
```
<dialog title="Some complex title"/>
```
There are some additional attributes that can be parsed by all actors, but are not normally available through Scene2D API. These include (but are not limited to):
- `id`: sets actor's unique ID using `Actor#setName(String)` method. Normally, default parsing method returns an array of actors that were roots (had no parent tags). However, you might want to access some specific child actor and that's when this attribute comes in. IDs can be used to access (or inject) actors after the parsing: you can name the actor in the LML template and get direct reference to its constructed object by invoking `LmlParser#getActorsMappedByIds()` after parsing. By default, IDs are compared ignoring case, so make sure not to set colliding IDs. (The returned map also ignores case - "KEY" will return same value as "key".)
- `style`, `class`: chooses the name of the style defined in the `Skin` which will be used to construct the actor. 
- `skin`: allows to choose the ID of Skin used to create the widget. LML parser supports multiple skins at once and you can choose which one to apply. If not specified, default registered skin is used.

For example:
```
<table id=root>
  <label id=someId skin=custom style=big>Special label.</label>
</table>
```
Normally, `LmlParser#parseTemplate(String)` would return an array containing only the `Table` widget (with `root` ID), as it is the only root tag in this template. However, `Label` can be accessed by getting the ID-to-actor map (`LmlParser#getActorsMappedByIds()`) and using `#get(String)` method with `"someId"` argument. The label will be constructed with `LabelStyle` named "big", present in `Skin` mapped to "custom".

You can go through all LML attributes and tags in the source of `DefaultLmlSyntax` or by checking docs of attributes (they end with `-LmlAttribute`) and tags (ending with `-LmlTag`). [DTD support](https://github.com/czyzby/gdx-lml/tree/master/lml/dtd) is also provided.

The above examples and informations allow you to create most views that you would normally construct in Java (with a lot more code, by the way), but this is not all. Here are some unique features of LML that might make you want to forget about creating `Scene2D` UI any other way:

### 1. I18n.
There is a `LmlData` interface, which basically contains methods that return and set data needed to construct LML views. `DefaultLmlData` (standard implementation) allows you to register - among others - `I18NBundle` objects, which will be used for localized text. Basically, anywhere a value is being parsed (even if a `String` is not the needed type), you can proceed it with `@` and it will be extracted from a i18n bundle.

For example, given this `bundle.properties` file:
```
label=Some content.
maybe=true
```
...this template:
```
<table>
  <label expand=@maybe>@label</label>
</table>
```
...would be processed like this:
```
<table>
  <label expand=true>Some content.</label>
</table>
```
This allows you not only to have your game fully localized with little effort, but also have different settings chosen based on the language. For example, you can extract some padding values from i18n bundle, with each language having unique paddings that work best with the lengths of text in this particular translation.

You can easily register I18NBundle with:
```
Lml.parser().i18nBundle(I18NBundle.createBundle(Gdx.files.internal("bundle")))
    // TODO Other parser settings.
    .build();
```

Multiple bundles are supported. To access a particular i18n bundle that you registered, proceed bundle line key with its name and a dot. For example:
```
@thisWillBeExtractedFromDefaultBundle
@custom.thisWillBeExtractedFromBundleMappedToCustomKey
```
The second line, quite obviously, will look for "thisWillBeExtractedFromBundleMappedToCustomKey" in i18n bundle mapped to "custom".

You can also pass arguments to bundle lines. Arguments can even be i18n bundle lines themselves! (Or preferences, or methods). Given this default bundle:
```
key=This is {0} for {1}
arg=show
```
...this:
```
@key|only|@arg
```
...will be converted to: "This is only for show". Note that nesting i18n bundle lines with arguments as arguments for other lines is forbidden. This shouldn't be much of an issue anyway, as I don't imagine anyone would ever need to nest even simple bundle lines - but it does work.

### 2. Preferences.
Similarly to `I18NBundle`, `Preferences` objects can be also passed to LML templates. Preference values are accessible with '#' marker. For example:
```
#vSync
#sound.volume
```

The first line will look for "vSync" preference in default Preferences object. The second will look for "volume" in Preferences mapped to "sound" key.

Registration:
```
Lml.parser().preferences(Gdx.app.getPreferences("myPreferences"))
    // TODO Other parser settings.
    .build();
```

### 3. Arguments.
You can pass any arguments from Java to `LmlData` using `#addArgument(String, Object)`. Arguments can be used in LML templates, effectively replacing the LML content with the data that you set in Java. (Note: arguments also supports arrays and iterables, which will be converted to LML arrays; more on LML arrays later.)

Arguments are accessible `{likeThat}`. For example, by registering these attributes:
```
lmlParser.getData().addArgument("defPad", 3);
lmlParser.getData().addArgument("title", "MyGame:v1.3");

<!-- This: -->
<window title={title}>
  <label pad={defPad}>(...)</label>
</window>

<!-- ...will be converted to: -->
<window title=MyGame:v1.3>
  <label pad=3>(...)</label>
</window>
```
Arguments can be changed and assigned during parsing - thanks to macros. More on macros later.

Quick argument registration during parser building:
```
Lml.parser().argument("argumentId", argumentValue)
    // TODO Other parser settings.
    .build();
```

### 4. Methods.
Any value can also be extracted from a method result. By registering a `ActorConsumer` (handles single action, not based on reflection) or `ActionContainer` (its methods are scanned and can be invoked by their names), you can access your regular Java code in LML templates. For example, by registering this consumer:
```
  lmlData.addActorConsumer("labelPadding", new ActorConsumer<Integer, Label>() {
    @Override
    public Integer consume(Label actor) {
      return actor.getText().length;
    }
  });
```
...you can assign padding value like this:
```
<table>
  <label pad=$labelPadding>Label</label>
</table>
```
As you can see, default method invocation marker is `$`. This will look for a method mapped to "labelPadding", invoke it with the `Label` as its argument, and assign the returned value to the argument. (Method result is not assigned directly in most cases; it's converted to a String and then into the required type - in this case: a float.)

Hovewer, this syntax in pre-Java 8 (lambdas) gets tiring fast. Instead, you might want to create a class implementing `ActionContainer` interface and have its methods invoked by reflection (don't worry; it's not nearly as heavy as you might think on modern CPUs):
```
public class ExampleContainer implements ActionContainer {
  public int getLabelPadding(Label label) {
    return label.getText().length;
  }
  
  public float getPadding() {
    return 8f;
  }
}
(...)
lmlData.addActionContainer("paddingHandler", new ExampleContainer());
```
Now you can use access "getLabelPadding" (for labels only) and "getPadding" (for any widget) methods: they will be mapped to keys matching their names. If the method has one argument, it will be invoked with the actor that contains the method reference; if the method has no arguments, it will be simply invoked.

Note that there can be multiple action containers with the same method name; if you don't specify action container ID, the method will be extracted, but from an undetermined container. Following the previous example, both action references result in `getPadding()` invocation, but the second one always gets the correct container:
```
<table>
  <button padding=$getPadding/>
  <button padding=$paddingHandler.getPadding/>
</table>
```
You can also assign a single method to a different name - or even multiple names - by using `@LmlAction` annotation. For example:
```
@LmlAction({ "pad", "padding", "defaultPad" })
public float getPadding() {
  return 4f;
}
```
`getPadding()` method will be available through "pad", "padding", "defaultPad" and "getPadding" keys (with or without their container key). It is actually advised to annotate your methods with `@LmlAction`, as it speeds up method look-up (important if multiple actors reference the same action) and lets you refactor/obfuscate your code without breaking your templates, which would normally occur upon method name changing.

Fields can be also used as actions and referenced by their names (and annotated with `@LmlAction`). Instead of invoking an actual action, field's current value will be extracted and returned as "method" result. This is not advised to use if you plan to cover GWT platform, as GWT reflection causes problems on fields look-up. (Instead of throwing exceptions or returning `null`, some kind of junk objects seem to be returned; hard to tell, GWT debugging is... yeah.) If you want field extraction, you have to globally turn it on by setting `Lml.EXTRACT_FIELDS_AS_METHODS` to `true`.

Action marker (`$`) is optional if the attribute expects an action. There are some default attributes available for all widgets that expect a method ID:

- `onClick`: creates a `ClickListener` for the actor; method is invoked each time actor is clicked.
- `onChange`: creates a `ChangeListener` for the actor; method is invoked each time actor is changed.
- `onCreate`: invoked after actor object is created and all its attributes are parsed. Since the action can consume the actor, this allows to set custom, complex widget properties that could not have been set directly in LML for some reason.
- `onClose`: this is similar to` onCreate`, except it invokes the method after actor's tag is closed. At this point, the actor will have all its children and plain text parsed and will be fully created. Use `onClose` if you need access to actor's children or you need it fully created; use `onCreate` if you want to set actor's properties before its children are parsed or simply if you do not care.
- `onResult`: this is a `Dialog` utility; if a child of `Dialog` has this attribute, the actor will be added to button table and the referenced action will be invoked when the actor is clicked. If the action returns boolean "true" (`ReflectedLmlDialog#CANCEL_HIDING`), dialog closing will be canceled.
- `onShow`: invokes found method, expecting an `Action` result. Uses `Actor#addAction(Action)` to add an initial action that will be processed just after the stage is shown and updated.

All these attributes have aliases that you will find in their docs or `DefaultLmlSyntax` class.

Method references fill the gaps created by the limitations of a markup language. Basically: if you want to attach a listener or do something more than LML was meant to do, use an action. If all you want is creating actors and modifying their properties, use tags and attributes. If you need to modify the structure of LML templates itself (conditionals, loops, etc.), use macros.

### 5. Arrays.
LML supports array types required by some attributes. Currently, only complex multi-argument methods (like `ScrollPane#setupOverscroll`) and macros actually need array types (more on macros later), but its still good to know how they work.

Array values are separated by `;` marker. The simplest LML array would look like this: `text0;text1;text2`.

Arrays support method elements (proceeded with `$`). If the method element returns a Java non-primitive array or iterable, its elements will be converted to string and added to the LML array. For example, if the method with "key" ID returns `new Object[] { 1, "value" }`, this array: "someValue;$key" will be parsed as "someValue;1;value" array.

There are also ranges, which can be a part of the array. Range iterates from start to end, adding each number to the base text. Ranges are very useful for multi-line bundle texts. For example, `@menuPrompt[0,2]` will match `@menuPrompt0;@menuPrompt1;@menuPrompt2` array. An example of more complex array with ranges: `[0,2];value;text[-3,-1]` matches: `0;1;2;value;text-3;text-2;text-1`.

Arrays can be passed in LML arguments (see: **3. Arguments**) - if argument object turns out to be any non-primitive Java array or `Iterable`, it will be converted to a LML array, allowing you to iterate over Java collection directly in your LML templates.

### 6. Views: actor injection.
Array of actors returned by `LmlParser#parseTemplate(FileHandle)` is OK, if all you want to do is creating some actors; `LmlParser#fillStage(FileHandle, Stage)` is fine, if you just want the root actors on a `Stage`. But most views require some kind of access to specific actors. Accessing ID-mapped actors with `LmlParser#getActorsMappedByIds()` after parsing is an option, but it does require some magic strings (or a ton of constants) and casting, so it might not be an option in the long run. However, there's an alternative.

There are a few `LmlParser#createView` methods that consume view class or view object as an argument. The view can - but does not have to - implement `LmlView` interface. If it does, `LmlView#getStage()` method will be called after parsing and root actors will be appended to the view's `Stage`.

`LmlView` can also be an `ActionContainer`. There is even an abstract base prepared for this kind of situation: `AbstractLmlView` (you just have to pass a `Stage` to the constuctor, choose a unique view ID and that's it). If a view passed to the `LmlParser` implements `ActionContainer` interface, it will be added as an action container with ID returned by LmlView#getViewId() before parsing. The action container will be removed after parsing, so it is not available for other views.

The biggest advantage of using a `#createView` method is the fact that passing the ID-mapped actors to Java is handled for you. For example, you consider this template:
```
<table id=root>
  <button id=main>@main</button>
  <button id=credits>@credits</button>
  <button id=exit>@exit</button>
</table>
```
Let's say you need a reference to your root table - to add actions changing the look of the whole structure - and a collection with your buttons for some fancy effects when you change screens. If you let the LML parser create your view, it will look for annotated fields and inject the actors that you need:
```
@LmlActor("root")
private Table table;
@LmlActor({ "main", "credits", "exit" })
private Array<Button> buttons;
```
These fields will be filled after parsing of the LML template. As you probably already noticed, multiple actors injection is supported with LibGDX collections. If you pass 1 actor ID to the annotation, the field's type has to match a superclass/interface/actual type of the actor (to avoid `ClassCastException` during injection); if multiple actor IDs are passed, you can use either of this collections:

- `Array`: adds actors in the same order as their IDs were specified in the annotations. If an actor with the selected ID is unavailable, adds `null` to the array. Duplicates are not removed.
- `ObjectSet`: order is not preserved. If actor with the selected ID is missing, `null` is ignored - only present actors will be added. Duplicates are removed.
- `ObjectMap`: has to use `String` as keys. Will map actors by their IDs. If an actor with the selected ID is missing, will map `null` value to the ID.

There is no point in initiating collection fields yourself - they will be created for you.

`@LmlActor` annotation is also accepts LML arrays, so the second field could look like this:
```
@LmlActor("main;credits;exit")
private ObjectSet<Button> buttons;
```
This is especially useful when injecting actors created with for-each loop thanks to using the same arrays.

There is also `@OnChange` annotation that you can use on your fields. They will find the actor with the ID specified in the annotation and add a `ChangeListener` that will update field value according to actor's state each time it changes. This feature is supported for: buttons (`boolean`; checked status), progress bars (`float`; current value), text fields (`String`; current text) and lists/select boxes (`String/ArraySelection`; current selected value or current array selection).

Custom change processors can be easily added to `LmlData` with `#addOnChangeProcessor(OnChangeProcessor)`. See `AbstractOnChangeProcessor` for a decent `OnChangeProcessor` base.

An example of your typical view with some mock-up functionalities:
```
public class MyView extends AbstractLmlView {
  @LmlActor("button")
  private Button someButton;
  @LmlActor({ "title0", "title1", "title2" })
  private Array<Label> titleLabels;
  @OnChange("loadingBar")
  private float loadingProgress;

  public MyView() {
    super(StageProvider.newStage());
  }
  
  @Override
  public String getViewId() {
    return "myView";
  }

  @LmlAction("randomTitle")
  public String getRandomTitleLabelStyle() {
    return ImmutableArray.of("red", "green", "blue").random();
  }
  
  @Override
  public void render() {
    MyAssetManager.update();
    super.render();
  }
  
  public float getLoadingProgress() {
    return loadingProgress;
  }
}

(...)

// Manual creation:
MyView myView = new MyView();
Array<Actor> rootActors = lmlParser.createView(myView, Gdx.files.internal("someTemplate.lml"));
// Do something with rootActors if you need them; this method is mainly
// meant to support views not implementing LmlView

// Using reflection:
MyView myView = lmlParser.createView(MyView.class, Gdx.files.internal("someTemplate.lml"));

// General usage of AbstractLmlView:
myView.resize(width, height); // viewport update
myView.render(); // stage: act() + draw()
myView.dispose() // stage: dispose()
```
Methods and fields are also extracted from and filled in superclasses, so you can use `@LmlActor`, `@OnChange` and `@LmlAction` annotations in your own abstract views - they should work. If they don't, blame me (and let me know). 

### 7. Macros.
Macros are a powerful mechanism supported by LML. Their syntax is similar to regular tags, but they start with the `:` marker. Macros do not manage or create actors: instead, macros modify the structure of the LML template itself. Macros include conditionals, loops, array iterations, argument assignments, method invocations, syntax modifications (new tags, attributes, macros), imports of other templates and even meta-macros, allowing you to define your own macros in LML templates. It is a big topic that I already covered in macro Javadocs: check `com.github.czyzby.lml.parser.impl.tag.macro` package for all macro classes and (hopefully good) usage examples in their docs. Here I will go only through the basics by showing you some macro invocations. Most macros support both unnamed parameters (for prototyping and less boilerplate code) or named parameters (for valid XML and readability). Unnamed attributes have to follow a specific order, while named attributes can be passed in any order.

Imports:
```
<:import someOtherTemplate.lml />
<:import path="someOtherTemplate.lml" />
Finds internal file "someOtherTemplate.lml" and includes its content in the place of invocation.

<:import someTemplateWithArguments.lml argumentName>Text between tags</:import>
<:import path="someTemplateWithArguments.lml" replace="argumentName">Text between tags</:import>
Finds internal file "someTemplateWithArguments.lml" and replaces all {argumentName} in the imported template with "Text between tags".

<:localImport someLocalFile.lml/>
Imports a local file instead of internal. Similar macros exists for classpath, external and absolute files.
```
Arguments:
```
<:assign argumentKey argumentValue/>
<:assign key="argumentKey" value="argumentValue"/>
Assigns "argumentValue" to {argumentKey} argument. All arguments mapped to "argumentKey" after this macro will be replaced with "argumentValue" (unless the argument is reassigned again).

<:assign argumentKey><actor/></:assign>
<:assign key="argumentKey"><actor/></:assign>
Assigns "<actor/>" to {argumentKey} argument.

<:replace argumentKey="localArg">
  {argumentKey}
</:replace>
Allows to assign local argument, that won't be available outside of the macro. All {argumentKey} arguments inside the macro will be converted to "localArg", ignoring global argument mapped to this key.

<label>
  <:evaluate methodId argumentKey/>
</label>
<label>
  <:evaluate method="methodId" id="argumentKey" />
</label>
Invokes a method (consuming the label parent) mapped to "methodId" and assigns it to {argumentKey}.

<:evaluate methodId argumentKey>
  Method argument
</:evaluate>
<:evaluate method="methodId" id="argumentKey">
  Method argument
</:evaluate>
Looks for a method consuming String, invokes it with "Method argument" argument and assigns its result to {argumentKey}.
```
Iteration:
```
<:each element="array0;array1 range=range[0,2]">
  {each:index}: {element} {range}
</:each>
Iterates over all passed arrays at once (be it 1 or 10). Will evaluate to:
0: array0 range0
1: array1 range1
2: null range2

<:nested element="array0;array1" range="range[0,2]">
  {nested:index}: {element} {range}
</:nested>
Equivalent to nesting each macros, but manages a common index. Will evaluate to:
0: array0 range0
1: array0 range1
2: array0 range2
3: array1 range0
4: array1 range1
5: array1 range2

<:loop 4>
  value{loop:index}
</:loop>
<:loop times="4">
  value{loop:index}
</:loop>
Repeats template part N times. Expects an int. Will evaluate to:
value0
value1
value2
value3
```

Null checks:
```
This might seem uncommon in LML templates, where everything is a plain string, but such macros have their uses. One of them being validation of LML arguments and method results.

<:notNull {argument}>
  <label>{argument}</label>
</:notNull>
<:notNull test="{argument}">
  <label>{argument}</label>
</:notNull>
Shows label only if {argument} is not null or false.

<:notNull $method>
  <textButton text=$method/>
<:notNull:else/>
  <:throwException>Method should never return null.</:throwException>
</:notNull>
Checks if result of action mapped to "method" is not null or false. If it is not, adds a button with initial text got from method result converted to string. If it is null, data after "else" tag is evaluated and parser throws an exception with custom reason message: "Method should never return null.".

<:anyExists {name} {middle} {surname}>
  <label>{name} {middle} {surname}</label>
</:anyExists>
<:anyExists test="{name} {middle} {surname}">
  <label>{name} {middle} {surname}</label>
</:anyExists>
Shows label only if any of the arguments is present.

Any conditional or null check macro can include an "else" value following this syntax: <:tagUsedToOpenMacro:else/>
```
Conditionals:
```
<:if {loop:index}%4=0>
  <label row=true/>
</:if>
<:if test="{loop:index}%4=0">
  <label row=true/>
</:if>
This macro appends label tag only if "loop:index" argument modulo 4 equals 0.

<:if @bundleLine>100>
  <textButton text=@bundleLine width=256 expandX=true/>
<:if:else/>
  <textButton text=@bundleLine width=128/>
</:if>
This macro finds i18n bundle line mapped to "bundleLine" and checks if its longer than 100 chars. If it is, it creates a bigger, expanding button. Otherwise, creates a smaller button.

<:if ($action = (--{for:index})) || ({marker} = continue)>
<:if test="($action = (--{for:index})) || ({marker} = continue)">
This condition evaluates to true if result of method mapped to "action" equals decremented "for:index" argument value or if the "marker" argument equals ignore case "continue" string. As you can see, parenthesis support is available.
```
Calculations, data manipulation:
```
<:calculate argumentName text + (5^3 / --(-2 + 1 * 28)) />
<:calculate key="argumentName" value="text + (5^3 / --(-2 + 1 * 28))" />

<:calculate argumentName>text + (5^3 / --(-2 + 1 * 28))</:calculate>
<:calculate key="argumentName">text + (5^3 / --(-2 + 1 * 28))</:calculate>

Both of these macros assign "text5" to {argumentName} LML argument (5^3=125, -2+1*28=26, --26=25, 125/25=5, concat(text,5)=text5). Equations can work on booleans, ints, floats and `Strings (types determined at runtime). Equation mechanism is shared with conditional macro. Check ConditionalLmlMacroTag and CalculationLmlMacroTag docs.

<table>
  <:loop 4>
    <:calculate makeRow {loop:index}%2==1/>
    <label row={makeRow}>@bundleLine{loop:index}</label>
  </:loop>
</table>

This makes 4 labels (with text extracted from i18n bundle lines: bundleLine0-bundleLine3). Since the calculation result is a boolean, it can be easily used as an actor attribute. In this example, when loop index is not even (1, 3), it adds a table row thanks to "row=true" attribute. {makeRow} will take these values: false (0 iteration), true (1), false (2), true (3).
```
Comments:
```
Normally, HTML comment syntax is used:

<!-- This is a comment. -->

While nested comments can be turned on (by default, they are off - just like in HTML), they cause all kinds of funny problems, like having to keep comments valid in your commented-out code for nesting to work properly. If you need to comment out a large portion of your template (possibly one that includes regular comments), there's an alternative: comment macro ignores the text between its tags. Its data never gets parsed and while it does have a slight parsing overhead over regular comment, you really shouldn't worry about a few extra objects getting created here and there. Especially since most templates are parsed once.

<:comment This is also a comment/>
<:todo>
  <!-- Handles this and that: -->
  <someUnfinishedActor pad=32 onClick=this>
  We are in a comment
</:todo>
```
Custom macros:

You can make your own macro parsers in Java, but I doubt there will be many people trying to modify the parsers and processors themselves. (If anyone is willing, I can make some tutorial.) There is a much more convenient way: using the meta-macro that allows you to register new macro parsers from within the templates. The text below is a copy from my meta-macro docs, as this is a pretty important part of the macro world.

Meta macro tag allows to create custom macros from within LML templates. It basically modifies LML syntax to include new macro tags, parsed from the data it receives. First attribute is an LML array of macro aliases. The second (optional) attribute is the name of the data between tags argument in evaluated macro. The rest are custom attributes expected by the macro. For example:
```
 <:macro newActor><actor/></:macro>
 <:macro alias="newActor"><actor/></:macro>

 <:newActor/>
```
 
This is a very simple macro that adds a single tag on evaluation. It is not prepared to handle content between tags and does not have any extra arguments. After invoking (second line in the example), it will spawn a single tag: `<actor/>`.

```
 <:macro newActor "" id><actor id={id}/></:macro>
 <:macro alias="newActor" replace="" id><actor id={id}/></:macro>

 <:newActor id=actorId/>
 <:newActor actorId/>
 <:newActor/>
```
 
In this updated example, we added two arguments: empty quotation (as we still don't want to parse data between macro tags) and id attribute. Value assigned to "id" will replace all `{id}` arguments in the macro. First and second evaluation will produce `<actor id=actorId/>` attribute: note that both named ("id=actorId") and unnamed ("actorId") attribute passing is valid, as long as named and unnamed attributes are not mixed. If you use named attributes, you can pass attributes in any other; if you use unnamed attributes, their passing order must match declaration order. The third evaluation example will produce an actor with a null ID, as we didn't pass the attribute and it was replaced by null.

```
 <:macro newActor "" id=defaultId><actor id={id}/></:macro>
 <:macro alias="newActor" replace="" id="defaultId">
   <actor id={id}/>
 </:macro>

 <:newActor id=actorId/>
 <:newActor/>
```
 
In this example, we added a default value to the "id" attribute. Now, if macro is evaluated without "id" attribute set, `{id}` will be replaced with default value. First invocation will produce `<actor id=actorId/>`, second - `<actor id=defaultId/>`. Note that quotations on default value - as well as on any attribute - are optional.

```
 <:macro newActor content><actor id={content}/></:macro>
 <:macro alias="newActor" replace="content">
   <actor id={content}/>
 </:macro>

 <:newActor>actorId</:newActor>
``` 

In this example, we replaced second attribute with "content", allowing us to use data between macro tags to be used inside our defined macro. Macro invocation will produce `<actor id=actorId/>` tag, replacing `{content}` with data passed between tags.

```
<:macro alias="dialog" replace="content" title includeCloseButton="true">
  <dialog title={title} defaultPad=4>
    {content}
    <:if {includeCloseButton}>
      <textButton expandX="true" fillX="true" onResult="close">
        @closeButton
      </textButton>
    </:if>
  </dialog>
</:macro>

  <!-- This: -->

<:dialog title=@error>
  <label style=big>@someWarning</label>
</:dialog>

  <!-- ...evaluates to: -->

<dialog title=@error defaultPad=4>
  <label style=big>@someWarning</label>
  <textButton expandX=true fillX=true onResult=close>@closeButton</textButton>
</dialog>
```

This is an example of more complex macro that might be used to quickly construct simple message dialogs.

To sum up: creation of `Scene2D` actors in Java is time-consuming. While your code is not strongly typed in LML (unless you use DTD), it's a lot easier to imagine a table of actors in XML-structured file as opposed to looking through 100 Java code lines. Even considering you'll probably make some typos here and there that you'll have to spot in runtime, it will most likely take you less time to build views due to how easy it is to write LML templates. And it eventually leads to cleaner Java code, as you don't have to manage styles, i18n, preferences and widget creation on your own. This is what LML is supposed to be: it takes the "view" part out of your code and lets you focus on "model" and "service".

If you have any problems (weird exceptions, unclear syntax, anything), try posting a new issue.