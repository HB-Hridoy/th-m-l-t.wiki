# 📝 Guidelines

## ✨ Text Formatting
- [Text Formatting](https://github.com/HB-Hridoy/th-m-l-t/wiki#-ThMLT-Text-Formatting-Guide)

---

## 📁 Data Configuration Guide

The ThMLT Extension uses structured JSON to manage three main aspects:

- [Color themes](https://github.com/HB-Hridoy/th-m-l-t/wiki/Guidelines#-color-themes-json-schema)
- [Fonts](https://github.com/HB-Hridoy/th-m-l-t/wiki/Guidelines#-fonts-json-schema)
- [Translations](https://github.com/HB-Hridoy/th-m-l-t/wiki/Guidelines#-translation-json-schema)

---

# ✨ ThMLT Text Formatting Guide

This guide explains how to format text in your app to enable dynamic translation and styling with the **ThMLT** extension for AI2.

---

## 📌 Overview

ThMLT enables smart formatting of text views by scanning for special syntax patterns inside your layout. These patterns are interpreted as formatting instructions based on the active language and theme mode.

---

## 🧠 Format Pattern Syntax

To format a text view using ThMLT, structure your text like this:

```
[tag1,tag2,tag3]Your Visible Text Here
```

### ✅ Example

```
[name,regular,label]Welcome Back!
```

Here’s how it breaks down:
- `name` → Translation key
- `regular` → Font tag (must match the shortFontTag from Fonts JSON)
- `label` → Color key (must exist in the Semantic color map)
- `Welcome Back!` → The fallback/default visible text

---

## 🛠️ How the Formatting Works

1. The `ApplyFormattingTo` block looks inside the layout for any text views.
2. It parses each view’s text for the bracketed format.
3. It replaces the text using values from your translation, font, and theme configuration.

---

## 🔍 Behavior Notes

- If translation for `name` isn’t found, the visible text fallback is used.
- If the font tag is invalid or not found, the default font will be applied.
- If the color key isn’t found in the current theme mode, no color will be applied.

---

## ⚠️ Tips for Reliable Formatting

- Make sure the `Translation`, `Fonts` and `Color Theme` JSON files are properly initialized and valid.
- Avoid using reserved tags or malformed bracket syntax.

---

## 🧪 Debugging

If you don’t see the correct formatting:
- Check if the screen has been initialized with the ThMLT `Initialize` block.
- Inspect your text formatting for correct bracket syntax.

---

# 🎨 Color Themes JSON Schema

---

## 📦 Example Configuration

```json
{
  "ProjectName": "exTest",
  "Version": "1.0",
  "Author": "Hridoy",
  "Modes": ["Light", "Dark"],
  "DefaultMode": "Light",
  "Primitives": {
    "black": "#000000",
    "white": "#FFFFFF",
    "pink": "#FE00FF"
  },
  "Semantic": {
    "Light": {
      "surface-primary": "white",
      "label": "black"
    },
    "Dark": {
      "surface-primary": "black",
      "label": "white"
    }
  }
}
```

---

## ✅ Required Fields

| Field         | Type    | Description                          |
|---------------|---------|--------------------------------------|
| Modes         | Array   | List of visual modes (e.g. Light/Dark) |
| DefaultMode   | String  | The default mode, must be in `Modes` |
| Primitives    | Object  | Key-value map of named colors        |
| Semantic      | Object  | Mapping of modes to color references |

---

## 🎯 Validation Rules

- **Modes** must be a list of **unique strings**.
- **DefaultMode** must match one of the values in `Modes`.
- **Primitives** must contain keys with valid **hex color codes** (`#RRGGBB`).
- **Semantic** keys must match the values in `Modes`.
- Every **semantic color** must match a key in `Primitives`.
- All **semantic modes** must contain the same keys.

---

## ⚠️ Auto-fix Behavior

- Missing fields are added with default values.
- Invalid colors are replaced with `#FFFFFF`.
- Missing semantic entries are created with fallback values.
- Invalid semantic references are replaced with the first primitive key.

---

# 🔤 Fonts JSON Schema

## 📌 Basic Structure

```json
{
  "ProjectName": "ThMLT",
  "Author": "Hridoy",
  "Version": "1.0",
  "Fonts": {
    "regular": {
      "shortFontTag": "r",
      "fontName": "regular.ttf"
    },
    "bold": {
      "shortFontTag": "b",
      "fontName": "bold.otf"
    }
  }
}
```

---

## ✅ Required Field

- The JSON **must include** a top-level `Fonts` object.
- Each key inside `Fonts` (e.g., `regular`, `bold`) must be **unique** and represent a font style.

---

## 📦 Each Font Object Must Include:

| Property       | Type   | Description                                                             |
|----------------|--------|-------------------------------------------------------------------------|
| `shortFontTag` | String | A short alias/tag for the font (used in tools and references).         |
| `fontName`     | String | Font file name with `.ttf` or `.otf` extension.                        |

---

## 🔤 shortFontTag Rules

- ✅ Must consist only of **letters** and **underscores**: `[a-zA-Z_]`
- ✅ Length must be **between 1 and 6 characters**
- ❌ Cannot be one of the **reserved keywords**:
    - `default`
    - `null`
    - `thmlt`
- ⚠️ Duplicate `shortFontTag` values are **not allowed**
- If any of these rules are broken, a fallback like `f1`, `f2`, ... will be used

---

## 📁 fontName Rules

- Must be a valid string ending in:
    - `.ttf`
    - `.otf`
- File extension is **case-sensitive**
- Duplicates are allowed, but extension must be valid

---

## 💡 Example with All Rules Applied

```json
{
  "Fonts": {
    "regular": {
      "shortFontTag": "r",
      "fontName": "regular.ttf"
    },
    "display": {
      "shortFontTag": "disp_1",
      "fontName": "display.otf"
    },
    "caps": {
      "shortFontTag": "CAP",
      "fontName": "caps.ttf"
    }
  }
}
```

---

## ❌ Invalid Example (will be auto-corrected)

```json
{
  "Fonts": {
    "regular": {
      "fontName": "regular.otf"
    },
    "default": {
      "shortFontTag": "default",
      "fontName": "xyz.woff"
    },
    "caps": "notAnObject"
  }
}
```

➡ Will be corrected to:

```json
{
  "Fonts": {
    "regular": {
      "shortFontTag": "f1",
      "fontName": "regular.otf"
    },
    "default": {
      "shortFontTag": "f2",
      "fontName": "default.ttf"
    },
    "caps": {
      "shortFontTag": "f3",
      "fontName": "default.ttf"
    }
  }
}
```

---

## ✅ Best Practices

- Keep shortFontTags **short and descriptive**
- Use consistent naming for keys and font files


---

# 🌐 Translation JSON Schema

## ✅ Required Fields

| Field              | Type     | Description                                                         |
|--------------------|----------|---------------------------------------------------------------------|
| `SupportedLanguages` | Array    | List of supported language codes (e.g. `"en"`, `"bn"`, `"fr"`)     |
| `DefaultLanguage`   | String   | The default language, must exist in `SupportedLanguages`           |
| `Translations`      | Object   | Contains keys and translations for each language                   |

---

## 📄 Full Example

```json
{
  "ProjectName": "MyProject",
  "Author": "Jane Doe",
  "Version": "1.0",
  "SupportedLanguages": ["en", "bn", "es", "fr", "de"],
  "DefaultLanguage": "en",
  "Translations": {
    "home": {
      "en": "Home",
      "bn": "বাড়ি",
      "es": "Inicio",
      "fr": "Accueil",
      "de": "Startseite"
    },
    "discover": {
      "en": "Discover",
      "bn": "আবিষ্কার করুন",
      "es": "Descubrir",
      "fr": "Découvrir",
      "de": "Entdecken"
    }
  }
}
```

---

## ⚠️ Validation Rules

### 1. `SupportedLanguages`
- Must be a **non-empty array** of **unique language codes**.
- Example:  
  ✅ `["en", "bn", "fr"]`  
  ❌ `["en", "en", "fr"]` _(duplicate)_

### 2. `DefaultLanguage`
- Must be one of the languages listed in `SupportedLanguages`.
- ❌ Invalid:
  ```json
  "SupportedLanguages": ["en", "fr"],
  "DefaultLanguage": "de" // invalid
  ```

### 3. `Translations`
- Each key in `Translations` must be an object containing translations for **all supported languages**.
- Missing languages will be auto-filled with `"Not Found"` (and a warning will be generated).
- ✅ Good:
  ```json
  "Translations": {
    "title": {
      "en": "Title",
      "bn": "শিরোনাম",
      "fr": "Titre"
    }
  }
  ```
- ❌ Bad:
  ```json
  "Translations": {
    "title": {
      "en": "Title"
    }
  }
  ```

---

## 🧪 Validation Behavior

When you run the validator:
- Duplicates in `SupportedLanguages` will be removed.
- Missing translations will be filled with `"Not Found"`.
- Critical issues will appear under `errors`, and patches under `warnings`.
- The corrected JSON will be available for saving or use.

