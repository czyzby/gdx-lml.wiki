# LibGDX Markup Language
This is the wiki page dedicated to `gdx-lml` and `gdx-lml-vis` libraries.


### 6. Views


### 7. Macros.
Macros are based on a powerful mechanism provided by the LML. Their syntax is similar to regular tags, but they start with the `:` marker. Macros do not manage or create actors: instead, macros modify the structure of the LML template itself. Macros include conditionals, loops, array iterations, argument assignments, method invocations, syntax modifications (new tags, attributes, macros), imports of other templates and even meta-macros, allowing you to define your own macros in LML templates. It is a big topic that I already covered in macro Javadocs: check `com.github.czyzby.lml.parser.impl.tag.macro` package for all macro classes and (hopefully good) usage examples in their docs. `gdx-lml-tests` and `gdx-lml-vis-tests` projects feature all macro tags in action and are probably the best way to learn them in practice.

Here I will go only through the basics by showing you some macro invocations. Most macros support both unnamed (for prototyping and less boilerplate code) and named parameters (for valid XML and readability). Unnamed attributes have to follow a specific order, while named attributes can be passed in any order.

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

# Summary

To sum up: creation of `Scene2D` actors in Java is time-consuming. While your code is not strongly typed in LML (unless you use DTD), it's a lot easier to imagine a table of actors in XML-structured file as opposed to looking through 100 Java code lines. Even considering you'll probably make some typos here and there that you'll have to spot in runtime, it will most likely take you less time to build views due to how easy it is to write LML templates. And it eventually leads to cleaner Java code, as you don't have to manage styles, i18n, preferences and widget creation on your own. This is what LML is supposed to be: it takes the "view" part out of your code and lets you focus on "model" and "service".

If you have any problems (weird exceptions, unclear syntax, anything), try posting a new issue.