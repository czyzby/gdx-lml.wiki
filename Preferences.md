# Preferences

Similarly to `I18NBundle`, `Preferences` objects can be also passed to LML templates. Preference values are accessible with `#` marker. For example:
```
#vSync
#sound.volume
```

The first line will look for `"vSync"` preference in the default registered `Preferences` object. The second will look for `"volume"` preference in `Preferences` mapped to `"sound"` key.

Registration:
```Java
Lml.parser().preferences(Gdx.app.getPreferences("myPreferences"))
    // TODO Other parser settings.
    .build();
```