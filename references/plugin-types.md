# Moodle Plugin Types Reference
Source: https://moodledev.io/docs/5.2/apis/plugintypes

## Plugin Type List

| Plugin Type | Frankenstyle Prefix | Location | Notes |
|-------------|-------------------|----------|-------|
| Activity modules | `mod_` | `/mod/` | Most common; no underscore in machine name |
| Blocks | `block_` | `/blocks/` | Sidebar blocks |
| Local plugins | `local_` | `/local/` | General purpose, no strict API |
| Themes | `theme_` | `/theme/` | |
| Authentication | `auth_` | `/auth/` | |
| Enrolment | `enrol_` | `/enrol/` | |
| Course formats | `format_` | `/course/format/` | |
| Admin tools | `tool_` | `/admin/tool/` | |
| Text filters | `filter_` | `/filter/` | |
| Editors | `editor_` | `/lib/editor/` | |
| Atto plugins | `atto_` | `/lib/editor/atto/plugins/` | |
| Repository | `repository_` | `/repository/` | |
| Assignment submission | `assignsubmission_` | `/mod/assign/submission/` | Subplugin of mod_assign |
| Assignment feedback | `assignfeedback_` | `/mod/assign/feedback/` | Subplugin of mod_assign |
| Question types | `qtype_` | `/question/type/` | |
| Question behaviours | `qbehaviour_` | `/question/behaviour/` | |
| Question bank plugins | `qbank_` | `/question/bank/` | |
| Gradebook reports | `gradereport_` | `/grade/report/` | |
| Gradebook import | `gradeimport_` | `/grade/import/` | |
| Gradebook export | `gradeexport_` | `/grade/export/` | |
| Reports | `report_` | `/report/` | Site-level reports |
| Course reports | `coursereport_` | `/course/report/` | |
| Log stores | `logstore_` | `/admin/tool/log/store/` | |
| Availability conditions | `availability_` | `/availability/condition/` | |
| Calendar types | `calendartype_` | `/calendar/type/` | |
| Data formats | `dataformat_` | `/dataformat/` | |
| Webservice protocols | `webservice_` | `/webservice/` | |
| Cache stores | `cachestore_` | `/cache/stores/` | |
| Machine learning backends | `mlbackend_` | `/lib/mlbackend/` | |
| Content bank types | `contenttype_` | `/contentbank/contenttype/` | |
| File converters | `fileconverter_` | `/files/converter/` | |
| Antivirus plugins | `antivirus_` | `/lib/antivirus/` | |
| Custom fields | `customfield_` | `/customfield/field/` | |

## Getting All Plugin Types Programmatically

```php
define('CLI_SCRIPT', true);
require('config.php');
$pluginman = core_plugin_manager::instance();
foreach ($pluginman->get_plugin_types() as $type => $dir) {
    $dir = substr($dir, strlen($CFG->dirroot));
    printf("%-20s %s\n", $type, $dir);
}
```

## Naming Rules

- Lowercase letters, numbers, underscores only
- Must start with a lowercase letter
- Must end with a letter or number
- No hyphens, no double underscores
- Regex: `/^[a-z](?:[a-z0-9_](?!__))*[a-z0-9]+$/`
- Activity modules (`mod`) cannot use underscores in their plugin name (legacy reason)

## Plugin Type Deprecation (5.x)

Deprecated plugin types are excluded from hooks, callbacks, and events.  
Stages: `deprecatedplugintypes` → `deletedplugintypes` → removed from `lib/components.json`.  
A version bump is required for each stage.

## Most Common Plugin Types for EdTech/LMS Work

### mod_ (Activity Module)
Full docs: https://moodledev.io/docs/5.2/apis/plugintypes/mod  
Required callbacks in lib.php:
- `modname_add_instance($data, $mform)` — called on create
- `modname_update_instance($data, $mform)` — called on edit
- `modname_delete_instance($id)` — called on delete
- `modname_supports($feature)` — declare supported features (FEATURE_GRADE_HAS_GRADE, etc.)

### block_ (Block)
Full docs: https://moodledev.io/docs/5.2/apis/plugintypes/blocks  
Extend `block_base` class. Override `init()` and `get_content()`.

### local_ (Local Plugin)
Full docs: https://moodledev.io/docs/5.2/apis/plugintypes/local  
Most flexible plugin type. No required callbacks. Good for:
- Adding hooks/observers
- Custom admin pages
- Custom APIs
- Extending navigation

### enrol_ (Enrolment)
Full docs: https://moodledev.io/docs/5.2/apis/plugintypes/enrol  
Extend `enrol_plugin` class.

### filter_ (Text Filter)
Full docs: https://moodledev.io/docs/5.2/apis/plugintypes/filter  
Extend `moodle_text_filter`. Override `filter($text, $options)`.

### format_ (Course Format)
Full docs: https://moodledev.io/docs/5.2/apis/plugintypes/format  
Extend `core_courseformat\base`.
