**This page is not finished**
# Description
Settings are created from public, static and instance members of a non-static class.
Menu template with settings class can be found in [ModMenu Template.cs](https://github.com/Int-team/MPW-library-API/blob/1.3.4/ModMenu%20Template.cs) .

## Setting Attribute
Setting is customized using the `Setting` attribute and the tags in `Title` field.  
Сonstructor: `Setting(SettingCategory category, string title, string desc)`  
### Parameters:
* `сategory` is not used in any way, so you can set any value.
* `title` this is where the setting title and tags through the `|`.
* `desc` is optional. `"Setting description"` will be displayed below the setting when you hover over it.
```cs
[Setting(SettingCategory.General, "Setting name|tag1|tag2|", "Setting description")]
public bool Setting = false;
``` 

# Tags
### Path
Specified with `/` at the beginning of the tag. To add a setting to a category, you must specify its name after `/` (to avoid creating a category, write space). To add it to a group, write another `/` and the name of the group.

Full path:
```cs
[Setting(SettingCategory.General, "Setting name|/category/group")] // Adding a setting to a "category" category and a "group" group in that category
public bool Setting = false;
```

Path without group:
```cs
[Setting(SettingCategory.General, "Setting2 name|/category")] // Adding a setting to a "category" category ungrouped
public bool Setting = false;
```

Path without category:
```cs
[Setting(SettingCategory.General, "Setting3 name|/ /group2")] // Adding a setting a "group2" group out of category
public bool Setting = false;
```

You can also specify a category and group order using `#`:
```cs
[Setting(SettingCategory.General, "Setting name|/category#0/group#0")] // Adding a setting to a "category" category with order 0 and a "group" group with order 0 in that category
public bool Setting = false;
```

### Order
Order specifies the index of the setting in the category/group/all settings(starts from 0). It is specified as an integer number without any signs. The order is needed because the members in the class are arranged differently than in the code.

Create a setting at the top of the settings (even above categories and groups):
```cs
[Setting(SettingCategory.General, "Setting name|0")]
public bool Setting = false;
```

# Special tags
Special tags only work with certain types of settings and may have a value after `=`. Special tags should be in `<>` brackets.

```cs
[Setting(SettingCategory.General, "Setting name|<SpecialTag1=value> <SpecialTag2=value>")]
public string Setting = "Veeeeeeeeeeeery BIIIIIIIIIIIIIIG striiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiing!!!!!!!!!!!!!!!!!!";
```

### Placeholder=string
Replaces placeholder text in input field.
```cs
[Setting(SettingCategory.General, "Setting name|<Placeholder=width height>")]
public Vector2 Size = new Vector2(100f, 80f);
```

### BigInputField=bool (in progress)
The input field wiil be located below the setting, occupy its full width and be extended if necessary.
```cs
[Setting(SettingCategory.General, "Setting name|<BigInputField=true>")]
public string Setting = "Veeeeeeeeeeeery BIIIIIIIIIIIIIIG striiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiing!!!!!!!!!!!!!!!!!!";
```
