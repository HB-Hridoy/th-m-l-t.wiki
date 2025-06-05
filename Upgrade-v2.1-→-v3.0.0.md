# ThMLT Extension Upgrade Guide: v2.1 → v3.0.0

## 🚨 Important Notice
Version 3.0.0 introduces significant breaking changes. Please follow this guide carefully to avoid project breaking issues.

## Overview of Changes

### Removed Blocks (v2.1)
- `Initialize` → Updated with `Initialize`
- `GetString` → Replaced with `GetTranslation`
- `GetStringForLanguage` → Replaced with `GetTranslationForLanguage`
- `GetColor` → Split into multiple specialized methods

### New Blocks (v3.0.0)
- `Initialize` (simplified initialization)
- `GetTranslation` (improved translation retrieval)
- `GetTranslationForLanguage` (language-specific translation)
- `GetPrimitiveColor` (basic color retrieval)
- `GetSemanticColor` (semantic color retrieval)
- `GetSemanticColorSource` (color source information)
- `GetSemanticColorByThemeMode` (theme-aware colors)
- `ApplyFormatting` (format-text-views)
- `ApplyCustomizedFormatting` (customize-text-views)

---

## Step-by-Step Upgrade Process

### Phase 1: Install Beta Version (3.0.0-beta.1)

1. **Download** the `ThMLT-3.0.0-beta.1.aix` file
2. **Import** the beta extension in App Inventor:
   - Go to Extensions → Import extension
   - Upload the beta .aix file
   - The beta version contains both old and new blocks

### Phase 2: Update Your Blocks

#### 2.1 Replace Initialization Block

<img width="840" alt="1" src="https://github.com/user-attachments/assets/ee4f7b56-3db0-4afc-8926-ffb695fca2eb" />

**OLD (v2.1):**
```
call ThMLT1.Initialize
  colorScheme: [your_color_scheme]
  fonts: [your_fonts]
  translationFiles: [your_translation_files]
  defaultLanguage: [your_default_language]
```

**NEW (v3.0.0):**
```
call ThMLT1.Initialize
  colorThemes: [your_color_themes]
  fonts: [your_fonts]
  translations: [your_translation_file]
```

**Migration Notes:**
- `colorScheme` parameter is now `colorThemes`
- `translationFiles` is now `translations` (single file)
- `defaultLanguage` parameter is removed (handled automatically)

#### 2.2 Replace Translation Blocks


<img width="680" alt="4" src="https://github.com/user-attachments/assets/977db054-62d4-4ad6-a955-fdbd914ef1c5" />

**OLD (v2.1):**
```
call ThMLT1.GetString
  translationText: [your_translation_key]
```

**NEW (v3.0.0):**
```
call ThMLT1.GetTranslation
  translationKey: [your_translation_key]
```

---

<img width="797" alt="5" src="https://github.com/user-attachments/assets/783bd544-9f82-4365-9638-dc31b90159a9" />


**OLD (v2.1):**
```
call ThMLT1.GetStringForLanguage
  translationText: [your_translation_key]
  language: [target_language]
```

**NEW (v3.0.0):**
```
call ThMLT1.GetTranslationForLanguage
  translationKey: [your_translation_key]
  languageCode: [target_language_code]
```

**Migration Notes:**
- Parameter names changed: `translationText` → `translationKey`
- Parameter names changed: `language` → `languageCode`

#### 2.3 Replace Color Blocks


<img width="837" alt="6" src="https://github.com/user-attachments/assets/96485348-333c-4083-aa50-6f40e1d6e721" />

**OLD (v2.1):**
```
call ThMLT1.GetColor
  color: [color_key]
```

**NEW (v3.0.0):** Choose the appropriate replacement:

For basic colors:
```
call ThMLT1.GetPrimitiveColor
  key: [color_key]
```

For semantic colors:
```
call ThMLT1.GetSemanticColor
  key: [color_key]
```

For theme-aware colors:
```
call ThMLT1.GetSemanticColorByThemeMode
  key: [color_key]
  themeMode: [light/dark]
```

#### 2.4 Update Language Management


<img width="755" alt="7" src="https://github.com/user-attachments/assets/9031d07b-a01e-4910-83d4-9c450b874213" />

**OLD (v2.1):**
```
call ThMLT1.UpdateLanguage
  language: [new_language]
```

**NEW (v3.0.0):**
```
set ThMLT1.Language to [new_language]
```

---

<img width="636" alt="8" src="https://github.com/user-attachments/assets/d521ebfd-e068-4a39-a4de-4efaa427321a" />


**OLD (v2.1):**
```
call ThMLT1.GetLanguage
```

#### 2.5 Update Formatting block

<img width="735" alt="2" src="https://github.com/user-attachments/assets/50f765cd-b9ba-4abe-a473-355ddc75e043" />

**OLD (v2.1):**
```
call ThMLT1.TranslateApp
  layout: [target_layout]
```

**NEW (v3.0.0):**
```
call ThMLT1.ApplyFormatting
  layout: [target_layout]
```

---

<img width="780" alt="3" src="https://github.com/user-attachments/assets/879251c2-0937-4fd2-a452-5022976bdb2a" />


**OLD (v2.1):**
```
call ThMLT1.TranslateAppForLanguage
  layout: [target_layout]
  language: [target_language]
```

**NEW (v3.0.0):**
```
call ThMLT1.ApplyCustomizedFormatting
  layout: [target_layout]
  themeMode: [target_theme_mode]
  languageCode: [target_language]
```

**Migration Notes:**
- Language management now uses properties instead of methods
- Simpler syntax with direct property access

### Phase 3: Test Your Changes

1. **Test each functionality** that uses the extension
2. **Verify translations** are working correctly
3. **Check color theming** is applied properly
4. **Test language switching** functionality

### Phase 4: Final Upgrade

Once all blocks are updated and tested:

1. **Import** the final version (3.0.0)
2. **Final test** to ensure everything works

---

## Migration Checklist

- [ ] Downloaded ThMLT1-3.0.0-beta.1.aix
- [ ] Imported beta extension
- [ ] Updated `InitializeV2_1` to `Initialize`
- [ ] Replaced `GetString` with `GetTranslation`
- [ ] Replaced `GetStringForLanguage` with `GetTranslationForLanguage`
- [ ] Updated `GetColor` blocks with appropriate new methods
- [ ] Replaced `UpdateLanguage`/`GetLanguage` with `Language` property
- [ ] Tested all functionality
- [ ] Imported final v3.0.0 extension
- [ ] Performed final testing

---

## Troubleshooting

### Common Issues

**Issue:** "Block not found" error after upgrade
**Solution:** Make sure you're using the beta version first, then migrate blocks gradually

**Issue:** Translation not working
**Solution:** Check that your translation file format matches the new structure

**Issue:** Colors not displaying correctly
**Solution:** Verify you're using the correct color method (Primitive/Semantic/ThemeMode)

### Support

If you encounter issues during migration:
1. Double-check you're following the steps in order
2. Verify all old blocks are replaced before final upgrade
3. Test with a backup copy of your project first

---

## Benefits of v3.0.0

- **Simplified API** with more intuitive method names
- **Better color management** with specialized methods
- **Improved performance** with optimized translation handling
- **Enhanced theming support** with theme-aware colors
- **Cleaner property-based** language management

---

*Always backup your project before starting the upgrade process!*