# Using Autumn with Proguard

In order to use Proguard along with Autumn, you must make sure that component classes are not pruned or obfuscated.

```
# Keep constructors for automatic component initiation:
-keepclassmembers class com.your.company.** {
    public <init>(...);
}

# Keep all members with Autumn annotations:
-keepclassmembers,allowobfuscation class * {
    @com.github.czyzby.** *;
}

# Required LibGDX config changes:
-keepclassmembers enum com.badlogic.gdx.*$* { <fields>; }
```

See [#61](https://github.com/czyzby/gdx-lml/issues/61).
