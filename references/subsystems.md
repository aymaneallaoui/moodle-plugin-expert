# Moodle Subsystems Reference
Source: https://moodledev.io/docs/5.2/category/subsystems

## Quick Index

| Subsystem | Doc Link | Key Use |
|-----------|----------|---------|
| Access API | /docs/5.2/apis/subsystems/access | Capabilities & permissions |
| Admin Settings | /docs/5.2/apis/subsystems/admin | Plugin config pages |
| AI Subsystem | /docs/5.2/apis/subsystems/ai | AI provider integration |
| Analytics API | /docs/5.2/apis/subsystems/analytics | ML predictions |
| Availability API | /docs/5.2/apis/subsystems/availability | Conditional activities |
| Backup API | /docs/5.2/apis/subsystems/backup | Backup/restore/duplicate |
| Badges API | /docs/5.2/apis/subsystems/badges | Open Badges |
| Check API | /docs/5.2/apis/subsystems/check | Runtime health checks |
| Communication API | /docs/5.2/apis/subsystems/communication | Matrix & messaging providers |
| Editor API | /docs/5.2/apis/subsystems/editor | Text editors (TinyMCE, Atto) |
| Enrolment API | /docs/5.2/apis/subsystems/enrol | Enrolment methods |
| External Services | /docs/5.2/apis/subsystems/external | Web services & mobile API |
| Favourites API | /docs/5.2/apis/subsystems/favourites | User favourites |
| File API | /docs/5.2/apis/subsystems/files | File storage & serving |
| Forms API | /docs/5.2/apis/subsystems/form | Moodle forms (moodleform) |
| Groups API | /docs/5.2/apis/subsystems/group | Groups & groupings |
| Cache API (MUC) | /docs/5.2/apis/subsystems/muc | Moodle Universal Cache |
| Output API | /docs/5.2/apis/subsystems/output | Renderers & mustache |
| Plagiarism API | /docs/5.2/apis/subsystems/plagiarism | Plagiarism detection |
| Privacy API | /docs/5.2/apis/subsystems/privacy | GDPR compliance |
| Questions API | /docs/5.2/apis/subsystems/question | Question bank |
| Roles API | /docs/5.2/apis/subsystems/roles | Role assignments |
| Routing | /docs/5.2/apis/subsystems/routing | URL routing (5.x new) |
| SMS API | /docs/5.2/apis/subsystems/sms | SMS sending |
| Tag API | /docs/5.2/apis/subsystems/tag | Tags & labels |
| Task API | /docs/5.2/apis/subsystems/task | Scheduled & adhoc tasks |
| Time API | /docs/5.2/apis/subsystems/time | Timezone-safe time |
| xAPI | /docs/5.2/apis/subsystems/xapi | Experience API |

---

## Access API

```php
// Check capability (throws exception if not allowed)
require_capability('mod/myplugin:view', $context);

// Check without throwing
if (has_capability('mod/myplugin:view', $context)) { ... }

// Get context
$context = context_module::instance($cm->id);
$context = context_course::instance($courseid);
$context = context_system::instance();

// Require login
require_login($course, true, $cm);
```

Risk bitmasks: `RISK_SPAM`, `RISK_XSS`, `RISK_PERSONAL`, `RISK_CONFIG`, `RISK_DATALOSS`  
Captypes: `'read'` or `'write'`

---

## Forms API (moodleform)

```php
// classes/form/myform.php
namespace mod_myplugin\form;
class myform extends \moodleform {
    public function definition() {
        $mform = $this->_form;
        $mform->addElement('text', 'name', get_string('name', 'mod_myplugin'));
        $mform->setType('name', PARAM_TEXT);
        $mform->addRule('name', null, 'required');
        $this->add_action_buttons();
    }
    public function validation($data, $files) {
        $errors = parent::validation($data, $files);
        // custom validation
        return $errors;
    }
}

// In your page:
$form = new \mod_myplugin\form\myform($PAGE->url);
if ($form->is_cancelled()) {
    redirect($returnurl);
} elseif ($data = $form->get_data()) {
    // process $data
} else {
    echo $OUTPUT->header();
    $form->display();
    echo $OUTPUT->footer();
}
```

---

## File API

```php
// Get file storage
$fs = get_file_storage();

// Store a file
$fileinfo = [
    'contextid' => $context->id,
    'component' => 'mod_myplugin',
    'filearea'  => 'content',
    'itemid'    => $instanceid,
    'filepath'  => '/',
    'filename'  => 'myfile.pdf',
];
$fs->create_file_from_pathname($fileinfo, '/path/to/local/file.pdf');

// Retrieve files
$files = $fs->get_area_files($context->id, 'mod_myplugin', 'content', $itemid);

// Serve a file (in pluginfile.php callback)
function mod_myplugin_pluginfile($course, $cm, $context, $filearea, $args, $forcedownload) {
    $itemid = array_shift($args);
    $filename = array_pop($args);
    $filepath = $args ? '/'.implode('/', $args).'/' : '/';
    $fs = get_file_storage();
    $file = $fs->get_file($context->id, 'mod_myplugin', $filearea, $itemid, $filepath, $filename);
    if (!$file) { return false; }
    send_stored_file($file, 0, 0, $forcedownload);
}
```

---

## Cache API (MUC)

Define in `db/caches.php`:
```php
$definitions = [
    'mycache' => [
        'mode'      => cache_store::MODE_APPLICATION,
        'simplekeys'=> true,
        'staticacceleration' => true,
    ],
];
```

Usage:
```php
$cache = cache::make('mod_myplugin', 'mycache');
$data  = $cache->get($key);
if ($data === false) {
    $data = expensive_operation();
    $cache->set($key, $data);
}
$cache->delete($key);
```

---

## Task API

### Scheduled Task
```php
namespace mod_myplugin\task;
class process_data extends \core\task\scheduled_task {
    public function get_name() {
        return get_string('taskprocessdata', 'mod_myplugin');
    }
    public function execute() {
        // runs on cron schedule defined in db/tasks.php
    }
}
```

### Adhoc Task
```php
namespace mod_myplugin\task;
class send_notification extends \core\task\adhoc_task {
    public function execute() {
        $data = $this->get_custom_data();
        // process $data
    }
}

// Queue an adhoc task
$task = new \mod_myplugin\task\send_notification();
$task->set_custom_data(['userid' => $userid]);
\core\task\manager::queue_adhoc_task($task);
```

---

## External Services (Web Services)

### External function class
```php
// classes/external/get_items.php
namespace mod_myplugin\external;
use core_external\external_api;
use core_external\external_function_parameters;
use core_external\external_value;
use core_external\external_multiple_structure;
use core_external\external_single_structure;

class get_items extends external_api {
    public static function execute_parameters(): external_function_parameters {
        return new external_function_parameters([
            'courseid' => new external_value(PARAM_INT, 'Course ID'),
        ]);
    }
    public static function execute(int $courseid): array {
        $params = self::validate_parameters(self::execute_parameters(), ['courseid' => $courseid]);
        $context = \context_course::instance($params['courseid']);
        self::validate_context($context);
        require_capability('mod/myplugin:view', $context);
        // ... fetch data
        return $items;
    }
    public static function execute_returns(): external_multiple_structure {
        return new external_multiple_structure(
            new external_single_structure([
                'id'   => new external_value(PARAM_INT, 'Item ID'),
                'name' => new external_value(PARAM_TEXT, 'Item name'),
            ])
        );
    }
}
```

Register in `db/services.php`:
```php
$functions = [
    'mod_myplugin_get_items' => [
        'classname'   => 'mod_myplugin\external\get_items',
        'description' => 'Get plugin items',
        'type'        => 'read',
        'ajax'        => true,
        'services'    => [MOODLE_OFFICIAL_MOBILE_SERVICE],
    ],
];
```

---

## Output API / Mustache Templates

```php
// classes/output/index_page.php
namespace mod_myplugin\output;
class index_page implements \renderable, \templatable {
    public function __construct(private array $items) {}
    public function export_for_template(\renderer_base $output): array {
        return ['items' => $this->items, 'hasitems' => !empty($this->items)];
    }
}

// In page:
$page = new \mod_myplugin\output\index_page($items);
echo $OUTPUT->render($page);  // renders templates/index_page.mustache
```

Template file: `templates/index_page.mustache`
```mustache
{{#hasitems}}
  <ul>
    {{#items}}
      <li>{{name}}</li>
    {{/items}}
  </ul>
{{/hasitems}}
{{^hasitems}}
  <p>{{#str}}noitems,mod_myplugin{{/str}}</p>
{{/hasitems}}
```

---

## Privacy API (GDPR)

Implement in `classes/privacy/provider.php`:
```php
namespace mod_myplugin\privacy;
use core_privacy\local\metadata\collection;
use core_privacy\local\request\contextlist;

class provider implements
    \core_privacy\local\metadata\provider,
    \core_privacy\local\request\plugin\provider {

    public static function get_metadata(collection $collection): collection {
        $collection->add_database_table('myplugin_data', [
            'userid' => 'privacy:metadata:userid',
            'data'   => 'privacy:metadata:data',
        ], 'privacy:metadata:myplugin_data');
        return $collection;
    }
    public static function get_contexts_for_userid(int $userid): contextlist {
        $contextlist = new contextlist();
        // add relevant context IDs
        return $contextlist;
    }
    // Also implement export_user_data(), delete_data_for_all_users_in_context(), etc.
}
```

---

## Hooks API (5.x)

Define hook listener in `db/hooks.php`:
```php
$callbacks = [
    [
        'hook'     => \core\hook\output\before_http_headers::class,
        'callback' => \mod_myplugin\hooks\output_callbacks::before_http_headers(...),
        'priority' => 500,
    ],
];
```

---

## Enrolment API

```php
// Enrol a user
$enrolplugin = enrol_get_plugin('manual');
$instance    = $DB->get_record('enrol', ['courseid' => $courseid, 'enrol' => 'manual']);
$enrolplugin->enrol_user($instance, $userid, $roleid);

// Unenrol
$enrolplugin->unenrol_user($instance, $userid);

// Check enrolment
is_enrolled($context, $userid);
```

---

## Groups API

```php
// Get all groups in course
$groups = groups_get_all_groups($courseid);

// Get user's groups
$usergroups = groups_get_user_groups($courseid, $userid);

// Check group mode
$groupmode = groups_get_activity_groupmode($cm);

// Get current group
$currentgroup = groups_get_activity_group($cm, true);
```

---

## Message API

```php
$message = new \core\message\message();
$message->component   = 'mod_myplugin';
$message->name        = 'notification'; // matches db/messages.php
$message->userfrom    = \core_user::get_noreply_user();
$message->userto      = $user;
$message->subject     = 'My subject';
$message->fullmessage = 'Plain text message';
$message->fullmessageformat = FORMAT_PLAIN;
$message->fullmessagehtml   = '<p>HTML message</p>';
$message->smallmessage      = 'Short version';
$message->notification      = 1;
message_send($message);
```
