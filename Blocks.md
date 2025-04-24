### Initialize

![Initialize](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/Initialize_Method.png?raw=true)

Initializes the data. Ensure correct structured data for each parameter.
For more information, visit: https://github.com/HB-Hridoy/th-m-l-t/wiki/Guidelines.

| Parameter | Type
| - | - |
| colorThemes | text
| fonts | text
| translations | text

### ApplyFormatting

![ApplyFormatting](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/ApplyFormatting_Method.png?raw=true)

Applies formatting to a specific layout.

Parameters:
- layout (component): The arrangement to apply formatting to.

How it works:
This block scans all text views within the provided layout. It looks for texts starting with '[' and ending with ']', containing three comma-separated values (e.g., [1,2,3]my text or [name,regular,label]).
These entries are then formatted using the active language and theme mode.

| Parameter | Type
| - | - |
| layout | component

### ApplyCustomizedFormatting

![](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/ApplyCustomizedFormatting_Method.png?raw=true)

Applies formatting to a specific layout.

Parameters:
- layout (component): The arrangement to apply formatting to.
- themeMode (String): Specifies the theme mode for the color. Must be one of the predefined values from Modes
- languageCode (String): Specifies the translation language. Must be one of the predefined values from SupportedLanguages
  How it works:
  This block scans all text views within the provided layout. It looks for texts starting with '[' and ending with ']', containing three comma-separated values (e.g., [1,2,3]my text or [name,regular,label]).
  These entries are then formatted using the themeMode and languageCode.

| Parameter | Type
| - | - |
| layout | component
| themeMode | text
| languageCode | text

### Get

![Get](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/Get_Method.png?raw=true)

Accesses keys or values from the preloaded dataset

* Return type: `list`

| Parameter | Type
| - | - |
| data | All <small><mark>(helper blocks)</mark></small>

* Enums for **All**: `PrimitiveKeys`, `SemanticKeys`, `ThemeModes`, `FontTags`, `FontShortTags`, `TranslationKeys`, `SupportedLanguages`

### GetTranslation

![GetTranslation](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/GetTranslation_Method.png?raw=true)


Retrieves the value for the given translationKey in the active translation language

Parameters:
- translationKey (String): The identifier for a specific translation entry

Returns:
- If a translation for the given translationKey is not found, returns 'Not Found'.

* Return type: `text`

| Parameter | Type
| - | - |
| translationKey | text

### GetTranslationForLanguage

![GetTranslationForLanguage](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/GetTranslationForLanguage_Method.png?raw=true)

Retrieves the value for the specified translationKey in the given language code.

Parameters:
- translationKey (String): The identifier for a specific translation entry

- languageCode (String): Specifies the translation language. Must be one of the predefined values from SupportedLanguages
  Returns:
- If a translation for the given translationKey is not found, returns 'Not Found'.
- If the provided languageCode is not in SupportedLanguages, returns 'languageCode is not supported'.

* Return type: `text`

| Parameter | Type
| - | - |
| translationKey | text
| languageCode | text

### GetPrimitiveColor

![GetPrimitiveColor](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/GetPrimitiveColor_Method.png?raw=true)

This method retrieves the integer value of a primitive color for a given key from the Primitive Colors.

Parameters:

- key (String): The identifier for the desired primitive color.
  Returns:

- The resolved integer color value if the key exists in the Primitive Colors.
- '-1' if the key does not exist, indicating an error.

* Return type: `number`

| Parameter | Type
| - | - |
| key | text

### GetSemanticColorSource

![GetSemanticColorSource](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/GetSemanticColorSource_Method.png?raw=true)

This method retrieves the source reference of a semantic color as a String for a given key in the currently active theme mode.

Parameters:

- key (String): The identifier for the desired semantic color.
  Returns:

- A String containing the source reference of the semantic color if found.
- A descriptive error message if the active theme mode or the key does not exist.

* Return type: `text`

| Parameter | Type
| - | - |
| key | text

### GetSemanticColor

![GetSemanticColor](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/GetSemanticColor_Method.png?raw=true)

This method retrieves the resolved integer value of a semantic color from primitive colors for a given key in the currently active theme mode.

Parameters:

- key (String): The name or identifier of the semantic color to retrieve from primitive colors .
  Returns:

- The resolved color value as an int if the key exists in the active theme mode.
- '-1' if:
  - The active theme mode does not exist in the Semantic Colors.
  - The specified Semantic Color does not exist in the Theme Mode.

* Return type: `number`

| Parameter | Type
| - | - |
| key | text

### GetSemanticColorByThemeMode

![GetSemanticColorByThemeMode](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/GetSemanticColorByThemeMode_Method.png?raw=true)

This method retrieves the resolved integer value of a semantic color from primitive colors for a given key and theme mode.

Parameters:

- key (String): The name or identifier of the semantic color to retrieve from primitive colors.
- themeMode (String): Specifies the theme mode for the color. Must be one of the predefined values from Modes
  Returns:

- The resolved color value as an int if the key exists in the active theme mode.
- '-1' if:
  - The theme mode does not exist in the Semantic Colors.
  - The specified Semantic Color does not exist in the Theme Mode.

* Return type: `number`

| Parameter | Type
| - | - |
| key | text
| themeMode | text


## <kbd>Setters:</kbd>
**ThMLT** has total 8 setter properties.

### FontRegular

![FontRegular](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/FontRegular_Set_Property.png?raw=true)

The regular font style

* Input type: `text`

### FontBold

![FontBold](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/FontBold_Set_Property.png?raw=true)

The bold font style

* Input type: `text`

### FontMaterial

![FontMaterial](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/FontMaterial_Set_Property.png?raw=true)

The material font style

* Input type: `text`

### ColorPrimary

![ColorPrimary](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/ColorPrimary_Set_Property.png?raw=true)

The primary color

* Input type: `number`

### ColorSecondary

![ColorSecondary](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/ColorSecondary_Set_Property.png?raw=true)

The secondary color

* Input type: `number`

### ColorAccent

![ColorAccent](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/ColorAccent_Set_Property.png?raw=true)

The accent color

* Input type: `number`

### Language

![GetTranslation](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/Language_Set_Property.png?raw=true)

Returns the language code of the translation

* Input type: `text`

### ThemeMode

![ThemeMode](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/ThemeMode_Set_Property.png?raw=true)

Returns the active theme mode (e.g., light or dark)

* Input type: `text`

## <kbd>Getters:</kbd>

### FontRegular

![FontRegular](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/FontRegular_Get_Property.png?raw=true)

The regular font style

* Return type: `text`

### FontBold

![FontBold](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/FontBold_Get_Property.png?raw=true)

The bold font style

* Return type: `text`

### FontMaterial

![FontMaterial](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/FontMaterial_Get_Property.png?raw=true)

The material font style

* Return type: `text`

### ColorPrimary

![ColorPrimary](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/ColorPrimary_Get_Property.png?raw=true)

The primary color

* Return type: `number`

### ColorSecondary

![ColorSecondary](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/ColorSecondary_Get_Property.png?raw=true)

The secondary color

* Return type: `number`

### ColorAccent

![ColorAccent](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/ColorAccent_Get_Property.png?raw=true)

The accent color

* Return type: `number`

### Language

![Language](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/Language_Get_Property.png?raw=true)

Returns the language code of the translation

* Return type: `text`

### ThemeMode

![ThemeMode](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/ThemeMode_Get_Property.png?raw=true)

Returns the active theme mode (e.g., light or dark)

* Return type: `text`


### ErrorOccurred

![ErrorOccurred Event](https://github.com/HB-Hridoy/th-m-l-t/blob/dev/out/blocks/ErrorOccurred_Event.png?raw=true)

Occurs when an error happens

| Parameter | Type
| - | - |
| errorFrom | text
| error | text
