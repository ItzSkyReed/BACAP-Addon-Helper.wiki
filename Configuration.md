# Configuration Specification

This page provides a reference for the project configuration file (`config.yml`). The configuration engine manages validation routines, localization workflows, interactive checklists, and release packaging across multiple datapacks.

---

## 1. Global Settings

Top-level paths define root directories used during execution.

```yaml
registry_base_path: "./registries"
release_path: "./releases"
```

| Key | Type | Description |
| :--- | :--- | :--- |
| `registry_base_path` | `string` | Path to extracted Minecraft registry JSON files (generated via [registry-dumper](https://github.com/ItzSkyReed/registry-dumper)). Used to validate entity types, items, blocks etc. |
| `release_path` | `string` | Output directory where built release archives (`.zip`) are saved. |

---

## 2. Templates

Templates allow defining reusable presets for validation rules, language generation, and checklists. Datapacks inherit these configurations using `template: <name>`, with support for deep property merging (explicit local values override template defaults).

### 2.1. Validation (`templates.validation.<name>`)

Controls advancement integrity checks, code style conventions, and dependency resolution.

```yaml
templates:
  validation:
    default:
      enabled: true
      title_case_formatting:
        enabled: true
        severity: info
        use_default_minor_words: true
        minor_words: [ "a", "an", "the", "and", "but", "or", "for", "of", "in", "to", "with", "vs" ]
        allowed_titles:
          - "Say NO to Campfires"
      whitespace_trimming:
        enabled: true
        severity: error
      plain_text_usage:
        enabled: true
        severity: error
        include_default_strings: true
        allowed_strings:
          - "/trigger bacaped_mob_universe"
      reward_paths:
        enabled: true
        severity: error
      parent_references:
        enabled: true
        severity: error
```

#### Properties

* **`enabled`** (`boolean`): Master toggle for all validators inheriting from this template.
* **`title_case_formatting`**: Ensures advancement titles follow standard English Title Case conventions.
  * `enabled` (`boolean`): Enables title case linting.
  * `severity` (`info` | `warning` | `error`): Log severity level when violations are caught.
  * `use_default_minor_words` (`boolean`): Loads built-in lowercase conjunctions/prepositions.
  * `minor_words` (`list<string>`): Custom words that remain lowercase unless placed at the beginning or end of a title.
  * `allowed_titles` (`list<string>`): Exact titles exempted from Title Case rules (e.g., acronyms, intentional stylization).
* **`whitespace_trimming`**:
  * `enabled` (`boolean`): Flags accidental leading or trailing whitespace in titles and descriptions.
  * `severity` (`info` | `warning` | `error`): Logging level (recommended: `error`).
* **`plain_text_usage`**:
  * `enabled` (`boolean`): Disallows raw strings in text components to enforce translation keys (`translate`).
  * `severity` (`info` | `warning` | `error`): Logging level.
  * `include_default_strings` (`boolean`): Automatically allows built-in intended plain text strings, like `/trigger bac_timers` etc.
  * `allowed_strings` (`list<string>`): Whitelist of literal strings permitted in raw text components.
* **`reward_paths`**:
  * `enabled` (`boolean`): Verifies that referenced `.mcfunction` reward files exist in the file tree and follow standard naming schemes.
  * `severity` (`info` | `warning` | `error`): Logging level.
* **`parent_references`**:
  * `enabled` (`boolean`): Resolves parent advancement IDs across all loaded packs and checks for circular dependencies.
  * `severity` (`info` | `warning` | `error`): Logging level.

---

### 2.2. Language Pack (`templates.language_pack.<name>`)

Configures automatic extraction and synchronization of translation files.

```yaml
templates:
  language_pack:
    default:
      use_default_ignored_keys: true
      exclude_vanilla_keys: true
      remove_unused_keys: true
      ignored_keys:
        - "DonationAlerts"
        - "Patreon"
      base_translation_header: |-
        Enhanced Discoveries Language File
        Language: Your Language
        Author: Names
```

| Property | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `use_default_ignored_keys` | `boolean` | `true` | Excludes words that are already translated in BACAP Language Pack. |
| `exclude_vanilla_keys` | `boolean` | `true` | Ignores native Minecraft translation keys (`entity.minecraft.*`, `item.minecraft.*`). |
| `remove_unused_keys` | `boolean` | `true` | Automatically prunes orphaned keys from existing translation files during synchronization. |
| `ignored_keys` | `list<string>` | `[]` | Explicit keys or literals to exclude from discovery. |
| `base_translation_header` | `string` | `""` | Multiline comment prepended to `base_translation.json`. Use `\|-` in YAML to preserve line breaks without adding a trailing empty newline. |

---

### 2.3. Checklist (`templates.checklist.<name>`)

Defines layout, formatting, and detection defaults for in-game interactive entity tracker (for example `/trigger bacaped_mob_universe`).

```yaml
templates:
  checklist:
    default:
      distance: 64
      style:
        complete_color: "#00a523"
        incomplete_color: "#c2c2c2"
        separator_color: "#c2c2c2"
        divider_color: "dark_gray"
```

* **`distance`** (`integer`): Default entity search radius (in blocks) centered on the executing player.
* **`style.complete_color`** (`string`): Hex code or named color applied to verified/found targets.
* **`style.incomplete_color`** (`string`): Color applied to unverified/missing targets.
* **`style.separator_color`** (`string`): Color applied to punctuation and connectors (commas, spaces).
* **`style.divider_color`** (`string`): Color applied to top and bottom horizontal dividers.
<img width="895" height="300" alt="image" src="https://github.com/user-attachments/assets/e365a761-f67c-42a8-863b-e598d03b9d49" />

---

## 3. Datapacks (`datapacks.<id>`)

Each root key under `datapacks` defines an isolated pack configuration.

### 3.1. Datapack Types

The behavior of each pack is governed by its `type`:

* **`reference`**: Read-only base pack (e.g., base BACAP). Used exclusively for resolving parent advancements and cross-pack namespace dependencies. Never modified on disk.
* **`addon`**: Primary functional datapack containing advancements, milestones, functions, and interactive checklists.
* **`compatibility_addon`**: Dependent sub-pack (e.g., Hardcore variant) linked to a parent addon pack to conditionally override rewards.

---

### 3.2. Addon Configuration (`bacaped` example)

```yaml
datapacks:
  bacaped:
    path: "./datapacks/bacaped_datapack"
    main_namespace: "bacaped"
    reward_namespace: "bacaped_rewards"
    fanpacks_namespace: "bacaped_fanpacks"
    type: "addon"
    release_name: "Enhanced Discoveries"

    advancement_legend_mc_path: "bacaped:bacap/enhanced_legend"
    milestone_mc_paths:
      adventure: "bacaped:bacap/enhanced_adventure_milestone"
      animal: "bacaped:bacap/enhanced_animal_milestone"

    validation:
      template: default

    language_pack:
      template: default
      path: "./resourcepacks/Enhanced_Discoveries_Language_Pack"

    checklists: [...]
```

#### Core Properties

* **`path`** (`string`): Local file path to the datapack root folder.
* **`main_namespace`** (`string`): Primary data namespace for advancements and core functions.
* **`reward_namespace`** (`string`): Namespace where reward functions reside.
* **`fanpacks_namespace`** (`string`): Namespace reserved for third-party addon hooks.
* **`type`** (`string`): Set to `addon`.
* **`release_name`** (`string`): Base filename used when packing release archives.
* **`advancement_legend_mc_path`** (`string`): Namespaced path to the overarching completion function.
* **`milestone_mc_paths`** (`map<string, string>`): Key-value map pairing milestone tabs (`adventure`, `monsters`, etc.) to their respective completion callback functions.

---

### 3.3. Checklists (`datapacks.<id>.checklists[]`)

Checklists generate `/trigger` scoreboard callbacks, command storage registries, and `*_check.mcfunction` files that inspect targets around the player and render interactive chat readouts via `tellraw`.

```yaml
checklists:
  - id: "mob_universe"
    template: default
    storage_name: "bacaped_mob_universe_storage"
    trigger_scoreboard: "bacaped_mob_universe"
    distance: 128
    check_subfolder: "mob_universe"
    trigger_filename: "mob_universe_trigger.mcfunction"
    header_translate_key: "Mob list for the current dimension of the Mob Universe Advancement"
    categories:
      - name: "overworld"
        advancement: "bacaped:challenges/mob_universe overworld"
        dimension_requirement: "minecraft:overworld"
        prefix_text: "Overworld: "
        prefix_color: "green"
        entities:
          - "@all_overworld"
```
#### Checklist Fields

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `id` | `string` | Yes | Unique checklist identifier. |
| `template` | `string` | No | Inherits distance and styling from `templates.checklist`. |
| `storage_name` | `string` | Yes | Namespaced command storage target used for runtime NBT manipulation. |
| `trigger_scoreboard` | `string` | Yes | Scoreboard objective name listened to and reset on execution. |
| `distance` | `integer` | No | Overrides the template search radius. |
| `extra_selector` | `string` | No | Additional selector arguments appended to `@e[...]` queries (e.g., `predicate=bacaped:is_baby`). Omit leading commas. |
| `check_subfolder` | `string` | No | Output subfolder under `data/<namespace>/function/`. If omitted, files are written directly into `function/`. |
| `trigger_filename` | `string` | Yes | Target entrypoint function generated under `function/triggers_callback/`. |
| `header_translate_key` | `string` | Yes | Translation key rendered as the chat header. |
| `categories` | `list<object>` | Yes | Category and dimension sub-group definitions. |

#### Category Fields

* **`name`** (`string`): Unique category identifier.
* **`advancement`** (`string`): Associated advancement ID required or updated by this category.
* **`dimension_requirement`** (`string`): Optional dimension identifier (`minecraft:overworld`, `minecraft:the_nether`, `minecraft:the_end`). If specified, this section only executes if the player is in that dimension.
* **`prefix_text`** (`string`): Label prefix displayed before entity list output.
* **`prefix_color`** (`string`): Color of the prefix label.
* **`entities`** (`list<string>`): List of entity IDs. Supports presets prefixed with `@` (e.g., `@all_overworld`, `@all_nether`, `@baby_zoo`).

---

### 3.4. Compatibility Addon Configuration (`bacaped_hardcore`)

Used when building variant distributions that adjust rewards without duplicating advancement logic.

```yaml
datapacks:
  bacaped_hardcore:
    path: "./datapacks/bacaped_hardcore_datapack"
    main_namespace: "bacaped"
    reward_namespace: "bacaped_rewards"
    type: "compatibility_addon"
    parent_datapack_id: "bacaped"
    release_name: "Enhanced Discoveries Hardcore"

    compatibility_addon_settings:
      override_msg: true
      override_exp_rewards: false
      override_item_rewards: false
      override_trophy_rewards: false

    validation:
      template: default

    language_pack:
      template: default
      path: "./resourcepacks/Enhanced_Discoveries_Language_Pack"
```

#### Settings Reference

* **`parent_datapack_id`** (`string`): Must match an existing pack key under `datapacks` (`bacaped`).
* **`compatibility_addon_settings`**:
  * `override_msg` (`boolean`): Replaces advancement announcement messages with variant-specific strings.
  * `override_exp_rewards` (`boolean`): Overwrites experience grant commands in reward functions.
  * `override_item_rewards` (`boolean`): Overwrites item giveaway loot tables or functions.
  * `override_trophy_rewards` (`boolean`): Replaces cosmetic or physical trophy rewards.