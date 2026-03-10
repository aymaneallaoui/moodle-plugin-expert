---
name: moodle-plugin-expert
description: >
  Expert guidance for building Moodle 5.2 plugins. Use this skill whenever the user asks about
  Moodle plugin development, creating activity modules, blocks, local plugins, custom fields,
  enrolment plugins, filters, themes, or any Moodle-specific code. Triggers on: "Moodle plugin",
  "mod_xxx", "block_xxx", "local_xxx", "frankenstyle", "db/access.php", "version.php",
  "lib.php callbacks", "Moodle hook", "Moodle capability", "install.xml", "moodle_form",
  "renderer", "mustache template", "scheduled task", "web service", "external function",
  "IOMAD", "Moodle LMS development". Always use this skill before writing any Moodle PHP code.
---

# Moodle Plugin Expert (5.2)

Source: https://moodledev.io/docs/5.2  
Reference version: **Moodle 5.2 (main branch)**

---

## 1. Core Concepts

### Frankenstyle naming
Every plugin has a **frankenstyle** name: `plugintype_pluginname` (e.g. `mod_forum`, `block_myblock`, `local_myplugin`).  
- Machine name rules: lowercase letters, numbers, underscores only; must start with a letter; no hyphens; no double underscores.
- Activity modules (`mod`) are the **exception**: their lang file is named after the plugin only (e.g. `mod/forum/lang/en/forum.php`, not `mod_forum.php`).

### Context hierarchy (Access API)
```
context_system → context_coursecat → context_course → context_module → context_block
context_user (leaf, independent)
```
Use `require_login()`, `require_capability()`, and `has_capability()` with the appropriate context.

---

## 2. Mandatory Files (every plugin)

### version.php
```php
defined('MOODLE_INTERNAL') || die();
$plugin->version   = 2024010100;   // YYYYMMDDXX
$plugin->requires  = 2024042200;   // Min Moodle version
$plugin->component = 'plugintype_pluginname';
$plugin->maturity  = MATURITY_STABLE;
$plugin->release   = '1.0';
// Optional:
$plugin->dependencies = ['mod_forum' => 2022042100];
```

### lang/en/plugintype_pluginname.php
```php
$string['pluginname'] = 'My Plugin';
// For mod_xxx: file is mod/xxx/lang/en/xxx.php (no frankenstyle filename!)
```

---

## 3. Common db/ Files

| File | Purpose | Notes |
|------|---------|-------|
| `db/install.xml` | DB schema (XMLDB) | Use XMLDB editor in Moodle admin to generate |
| `db/upgrade.php` | Upgrade steps | Called with old version; use `upgrade_mod_savepoint()` |
| `db/access.php` | Capabilities | Initial config only; changes don't affect existing installs |
| `db/install.php` | Post-install hook | Runs once on install only |
| `db/uninstall.php` | Pre-uninstall hook | Runs before tables are dropped |
| `db/events.php` | Event observers | Don't subscribe to other plugins' events without declaring dependency |
| `db/tasks.php` | Scheduled task config | Supports `R` for random minute/hour; only updates if admin hasn't customized |
| `db/services.php` | Web service functions | Follow naming convention: `plugintype_pluginname_action_noun` |
| `db/messages.php` | Message providers | Declare messages the plugin sends |
| `db/renamedclasses.php` | Renamed class map | For public API backwards compat only |

### db/access.php example
```php
$capabilities = [
    'mod/myplugin:view' => [
        'riskbitmask' => RISK_XSS,
        'captype'     => 'read',  // 'read' or 'write'
        'contextlevel'=> CONTEXT_MODULE,
        'archetypes'  => [
            'student'        => CAP_ALLOW,
            'teacher'        => CAP_ALLOW,
            'editingteacher' => CAP_ALLOW,
            'manager'        => CAP_ALLOW,
        ],
    ],
];
```

### db/tasks.php example
```php
$tasks = [
    [
        'classname'  => 'plugintype_pluginname\task\my_task',
        'blocking'   => 0,
        'minute'     => 'R',  // random
        'hour'       => '2',
        'day'        => '*',
        'month'      => '*',
        'dayofweek'  => '*',
    ],
];
```

---

## 4. PHP Class Autoloading

Place classes in `classes/` with proper namespacing:
- Namespace: `plugintype_pluginname\` (e.g. `mod_myplugin\`)
- File path maps to namespace: `classes/task/my_task.php` → `mod_myplugin\task\my_task`
- No manual `require_once` needed for autoloaded classes

```php
namespace mod_myplugin\task;
class my_task extends \core\task\scheduled_task {
    public function get_name() {
        return get_string('mytask', 'mod_myplugin');
    }
    public function execute() {
        // task logic
    }
}
```

---

## 5. lib.php Callbacks (legacy bridge)

`lib.php` is **only** for core-required callbacks. Keep it minimal — Moodle loads all `lib.php` files for a plugin type on every request. Put all internal logic in autoloaded classes.

Common callbacks by plugin type:
- `mod`: `pluginname_add_instance()`, `pluginname_update_instance()`, `pluginname_delete_instance()`, `pluginname_supports()`, `pluginname_get_coursemodule_info()`
- All types: `pluginname_extend_navigation()`, `pluginname_get_config_settings()`

---

## 6. JavaScript (AMD/ESM)

Write in ESM format under `amd/src/`:
```js
// amd/src/mymodule.js
import {get_string as getString} from 'core/str';
import Ajax from 'core/ajax';

export const init = (elementId) => {
    // ...
};
```
Build with: `grunt amd` (transpiles to `amd/build/`)

---

## 7. Output & Templates

- Use `$OUTPUT->render()` or mustache templates in `templates/`
- Template naming: `plugintype_pluginname/template_name`
- Renderer class: `classes/output/renderer.php` extending `plugin_renderer_base`
- Renderable: implement `\renderable` and `\templatable` interfaces

---

## 8. Settings

`settings.php` in plugin root — always use the format `plugintype_pluginname/settingname`:
```php
$settings->add(new admin_setting_configtext(
    'mod_myplugin/apikey',
    get_string('apikey', 'mod_myplugin'),
    get_string('apikey_desc', 'mod_myplugin'),
    ''
));
```

---

## 9. Key Development Rules

1. **Never** use `$DB->execute()` for SELECT queries — use `$DB->get_records()`, `$DB->get_record()`, etc.
2. Always call `defined('MOODLE_INTERNAL') || die();` at top of library files.
3. Use `$CFG->dirroot` not hardcoded paths.
4. Purge caches after changes to `db/` files, classes, lang strings: `php admin/cli/purge_caches.php`
5. Settings auto-stored in `config_plugins` table when named correctly.
6. Use `$PAGE->set_context()`, `$PAGE->set_title()`, `$PAGE->set_heading()` for page setup.
7. CLI scripts must define `CLI_SCRIPT` before config: `define('CLI_SCRIPT', true); require('config.php');`

---

## 10. Reference Files

For deeper details, read these reference files as needed:

- **`references/plugin-types.md`** — Full list of plugin types with their component names and doc links
- **`references/subsystems.md`** — All subsystem APIs (Access, Forms, Files, Output, Tasks, External, etc.)
- **`references/core-apis.md`** — Core APIs (DML, Hooks, Message, Navigation, Cache, etc.)
