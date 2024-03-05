**This page is not finished**
# Description
Settings are created from public, static and instance members of a non-static class.
Menu template with settings class can be found in [ModMenu Template.cs](https://github.com/Int-team/MPW-library-API/blob/1.3.4/ModMenu%20Template.cs) .

# Setting Attribute
Setting is customized using the `Setting` attribute and the tags in it. `SettingCategory` is not used in any way, so you can set any value.
```cs
[Setting(SettingCategory.General, "Setting name|tag|tag", "Setting description")]
public bool Setting = false;
``` 

## Tags
### Path
Specified with `/` at the beginning of the tag. To add a setting to a category, you must specify its name after `/` (to avoid creating a category, write space). To add it to a group, write another `/` and the name of the group.

Full path:
```cs
[Setting(SettingCategory.General, "Setting name|/category/group", "Setting description")] // Adding a setting to a "category2 category and a "group" group in that category
public bool Setting = false;
```

Path without group:
```cs
[Setting(SettingCategory.General, "Setting2 name|/category", "Setting description")] // Adding a setting to a "category" category ungrouped
public bool Setting = false;
```

Path without category:
```cs
[Setting(SettingCategory.General, "Setting3 name|/ /group2", "Setting description")] // Adding a setting a "group2" group out of category
public bool Setting = false;
```
