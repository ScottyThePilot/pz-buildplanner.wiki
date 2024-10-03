# Adding Custom Mods
Eventually, I will be adding support for adding custom mods to the build planner.
Below the mod menu, there will be an "Inject Custom" button. It will prompt you to provide a link or upload a file.
Custom mods must conform to the JSON schema, otherwise they may cause the build planner to break.

If you ever make your own custom mods, feel free to create a PR with your changes
(or send them to me on Discord if you don't know how) so that they may be added properly for everyone using the application.

You can look through the data folder in the source for examples of this JSON schema in action.

## The JSON schema

### `Mod` type
A Project Zomboid mod.

Must be an object/table with the following fields:
| Property                     | Type                      | Default    | Description                                                                           |
|------------------------------|---------------------------|------------|---------------------------------------------------------------------------------------|
| `id`                         | `String`                  |            | ID of the mod (should match file name).                                               |
| `name`                       | `String`                  |            | Name of the mod to be shown to the user.                                              |
| `author`                     | `String`                  |            | Name of the mod's author/authors.                                                     |
| `requires`                   | `Array<String>`           | `[]`       | Array of mod IDs for mods that must also be loaded alongside this mod.                |
| `incompatible`               | `Array<String>`           | `[]`       | Array of mod IDs for mods that cannot be loaded alongside this mod.                   |
| `workshop_id`                | `Integer`                 | *optional* | Workshop ID to which this mod belongs. Without this, a workshop link will not appear. |
| `remove_default_professions` | `Boolean`                 | *optional* | Whether vanilla professions should be disabled when this mod is loaded.               |
| `shortcut`                   | `Integer`                 |            | Shortcut ID, a unique number used in place of the mod ID for generated links.         |
| `traits`                     | `Map<String, Trait>`      |            | Table of traits included/overwritten by this mod.                                     |
| `professions`                | `Map<String, Profession>` |            | Table of professions included/overwritten by this mod.                                |
| `mutual_exclusives`          | `Array<[String, String]>` |            | Array of trait ID pairs which are mutually-exclusive.                                 |
| `lang`                       | `Map<String, String>`     |            | Table of lang keys and their associated text.                                         |

### `Trait` type
A Project Zomboid trait.

Must be an object/table with the following fields:
| Property              | Type                   | Default    | Description                                                                                               |
|-----------------------|------------------------|------------|-----------------------------------------------------------------------------------------------------------|
| `name_key`            | `String`               |            | The lang key for this trait's name.                                                                       |
| `description_key`     | `String`               |            | The lang key for this trait's description.                                                                |
| `shortcut`            | `Integer`              |            | Shortcut ID, a unique number used in place of the trait ID for generated links.                           |
| `icon_path`           | `String`               | *optional* | The path/url to the icon for this trait. Paths starting with `#` are relative to the site root.           |
| `cost`                | `Integer`              |            | The point cost of this trait. Positive numbers are positive traits, negative numbers are negative traits. |
| `is_profession_trait` | `Boolean`              | `false`    | Whether this trait is locked to a profession and hidden from the list.                                    |
| `is_sleep_trait`      | `Boolean`              | `false`    | Whether this trait should be disabled when sleep is disabled.                                             |
| `is_disabled_in_mp`   | `Boolean`              | `false`    | Whether this trait should be disabled in multiplayer.                                                     |
| `xp_boosts`           | `Map<String, Integer>` | `{}`       | Table of skills and XP boosts associated with them.                                                       |
| `free_recipes`        | `Array<String>`        | `[]`       | Array of names of recipes that this trait grants. Currently not used in the build planner.                |
| `condition`           | `Condition`            | *optional* | Optional condition defining when this trait should appear.                                                |

### `Profession` type
A Project Zomboid occupation, also known as a 'profession' internally.

Must be an object/table with the following fields:
| Property          | Type                   | Default    | Description                                                                                          |
|-------------------|------------------------|------------|------------------------------------------------------------------------------------------------------|
| `name_key`        | `String`               |            | The lang key for this occupation's name.                                                             |
| `description_key` | `String`               |            | The lang key for this occupation's description.                                                      |
| `shortcut`        | `Integer`              |            | Shortcut ID, a unique number used in place of the occupation ID for generated links.                 |
| `icon_path`       | `String`               | *optional* | The path/url to the icon for this occupation. Paths starting with `#` are relative to the site root. |
| `points`          | `Integer`              |            | The base points given when picking this occupation.                                                  |
| `xp_boosts`       | `Map<String, Integer>` | `{}`       | Table of skills and XP boosts associated with them.                                                  |
| `free_recipes`    | `Array<String>`        | `[]`       | Array of names of recipes that this trait grants. Currently not used in the build planner.           |
| `free_traits`     | `Array<String>`        | `[]`       | Array of trait IDs of traits that this occupation gets for free.                                     |
| `condition`       | `Condition`            | *optional* | Optional condition defining when this trait should appear.                                           |

Strangely enough, professions are allowed to specify free traits that are not defined as 'profession traits'.
When selecting a profession that gives you regular traits in-game, you will then be allowed to de-select these traits from the list.
Whether this is a bug or not, it is the current behavior until the Build 42 update embargo is lifted, and as such, this 'feature' is replicated in the build planner.

It should go without saying that if you are a mod developer, you should avoid creating professions that do this.

### `Condition` type
A condition that is evaluated to determine whether a trait should be hidden or shown.
Zomboid traits and professions have no way to attach a 'condition' to them in reality, but many
mod authors write `if` statements in their code to include or omit traits based on certain conditions.

Must be an object/table with only one field out of the following possibilities:
| Property         | Type               | Description                                            |
|------------------|--------------------|--------------------------------------------------------|
| `any`            | `Array<Condition>` | Array of conditions, at least one of which must pass.  |
| `all`            | `Array<Condition>` | Array of conditions, all of which must pass.           |
| `mod_is_present` | `String`           | A mod which must be present for the condition to pass. |
| `mod_is_absent`  | `String`           | A mod which must be absent for the condition to pass.  |

A `Condition` may also be a boolean (`true` / `false`) indicating always true or always false, but those are rarely useful.

### Shortcuts
Shortcut numbers are used in place of other IDs when generating links.
If you are making a mod, you *must* ensure that all of your shortcut numbers of each type are globally unique.
This means that two traits may not have the same shortcut number, but a trait and a profession can, since they are not the same type.

When selecting shortcut numbers, you should pick a very high random number and increment from there.
This ensures that future updates do not create shortcut numbers that collide with and break your own shortcut numbers.
