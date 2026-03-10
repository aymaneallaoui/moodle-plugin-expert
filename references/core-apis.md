# Moodle Core APIs Reference
Source: https://moodledev.io/docs/5.2/apis/core

## Quick Index

| API | Doc Link | Key Use |
|-----|----------|---------|
| Activity Completion | /docs/5.2/apis/core/activitycompletion | Mark activities complete |
| Calendar API | /docs/5.2/apis/core/calendar | Course/site events |
| Clock API | /docs/5.2/apis/core/clock | Testable time functions |
| Comment API | /docs/5.2/apis/core/comment | Inline comments |
| Conditional Activities | /docs/5.2/apis/core/conditionalactivities | Access restrictions |
| Custom Fields API | /docs/5.2/apis/core/customfields | Add fields to courses/users |
| Deprecation API | /docs/5.2/apis/core/deprecation | Mark deprecated code |
| Dependency Injection | /docs/5.2/apis/core/di | DI container (5.x) |
| DML (Data Manipulation) | /docs/5.2/apis/core/dml | Database queries |
| Advanced Grading | /docs/5.2/apis/core/grading | Rubrics, marking guides |
| Hooks API | /docs/5.2/apis/core/hooks | Plugin extension points |
| HTML Writer | /docs/5.2/apis/core/htmlwriter | HTML generation helpers |
| Lock API | /docs/5.2/apis/core/lock | Distributed locks |
| Message API | /docs/5.2/apis/core/message | Send messages/notifications |
| Navigation API | /docs/5.2/apis/core/navigation | Breadcrumbs & nav tree |
| Preference API | /docs/5.2/apis/core/preference | User preferences |
| Report Builder | /docs/5.2/apis/core/reportbuilder | Custom reports (4.x+) |
| User APIs | /docs/5.2/apis/core/user | User data & profile fields |

---

## DML — Data Manipulation API

Global: `$DB` (instance of `moodle_database`)

### Reading data
```php
// Single record — false if not found
$record = $DB->get_record('tablename', ['field' => $value], '*', MUST_EXIST);
// or IGNORE_MISSING to get false, or IGNORE_MULTIPLE to suppress duplicate warnings

// Multiple records — keyed by id
$records = $DB->get_records('tablename', ['courseid' => $courseid], 'name ASC');

// Count
$count = $DB->count_records('tablename', ['userid' => $userid]);

// Single field
$name = $DB->get_field('tablename', 'name', ['id' => $id], MUST_EXIST);

// Raw SQL (SELECT only)
$records = $DB->get_records_sql(
    'SELECT * FROM {tablename} WHERE courseid = ? AND status > ?',
    [$courseid, 0]
);

// SQL with IN clause
[$sql, $params] = $DB->get_in_or_equal($ids);
$records = $DB->get_records_sql("SELECT * FROM {tablename} WHERE id $sql", $params);

// Recordset (memory-efficient for large results)
$rs = $DB->get_recordset('tablename', ['courseid' => $courseid]);
foreach ($rs as $record) { ... }
$rs->close(); // always close!
```

### Writing data
```php
// Insert — returns new id
$id = $DB->insert_record('tablename', $dataobject);

// Update
$DB->update_record('tablename', $dataobject); // $dataobject must have ->id

// Set single field
$DB->set_field('tablename', 'status', 1, ['id' => $id]);

// Delete
$DB->delete_records('tablename', ['userid' => $userid]);
$DB->delete_records_select('tablename', 'timecreated < ?', [time() - DAYSECS * 30]);
```

### Transactions
```php
$transaction = $DB->start_delegated_transaction();
try {
    $DB->insert_record('table1', $data1);
    $DB->insert_record('table2', $data2);
    $transaction->allow_commit();
} catch (\Exception $e) {
    $transaction->rollback($e);
}
```

### Important notes
- Table names in SQL always use `{tablename}` (braces) — Moodle adds the prefix automatically
- Use `?` placeholders, never string interpolation in SQL
- Column names are lowercase; use `id` as primary key (auto-increment integer)
- Boolean fields stored as `1`/`0` integers

---

## Activity Completion API

```php
// Mark as complete
$completion = new completion_info($course);
$completion->update_state($cm, COMPLETION_COMPLETE);

// Check completion
$data = $completion->get_data($cm, false, $userid);
// $data->completionstate: COMPLETION_INCOMPLETE, COMPLETION_COMPLETE, COMPLETION_COMPLETE_PASS/FAIL
```

In `lib.php`, declare support:
```php
function myplugin_supports($feature) {
    switch ($feature) {
        case FEATURE_COMPLETION_TRACKS_VIEWS: return true;
        case FEATURE_COMPLETION_HAS_RULES:    return true;
        default: return null;
    }
}
```

---

## Navigation API

```php
// Add to course navigation
function mod_myplugin_extend_navigation_course($navigation, $course, $context) {
    $url = new moodle_url('/mod/myplugin/index.php', ['id' => $course->id]);
    $navigation->add(get_string('pluginname', 'mod_myplugin'), $url, navigation_node::TYPE_SETTING);
}

// Breadcrumbs in a page
$PAGE->navbar->add(get_string('pluginname', 'mod_myplugin'), new moodle_url('/mod/myplugin/view.php', ['id' => $cm->id]));
$PAGE->navbar->add(get_string('subpage', 'mod_myplugin'));
```

---

## Custom Fields API

Adding custom fields to courses, users, or other entities.

```php
// Get custom field value
$handler = \core_course\customfield\course_handler::create();
$data    = $handler->get_instance_data($courseid);
foreach ($data as $d) {
    if ($d->get_field()->get('shortname') === 'myfield') {
        $value = $d->get_value();
    }
}
```

---

## Preference API

```php
// Get a user preference
$value = get_user_preferences('mod_myplugin_somekey', $default, $userid);

// Set a preference
set_user_preference('mod_myplugin_somekey', $value, $userid);

// Delete
unset_user_preference('mod_myplugin_somekey', $userid);
```

---

## Lock API

```php
$lockfactory = \core\lock\lock_config::get_lock_factory('mod_myplugin');
$lock = $lockfactory->get_lock('unique_resource_key', 10); // 10s timeout
if ($lock) {
    try {
        // critical section
    } finally {
        $lock->release();
    }
}
```

---

## Dependency Injection (5.x)

Access services via DI container:
```php
use core\di;
$clock = di::get(\core\clock::class);
$now   = $clock->time();
```

Register own services in `classes/di_configuration.php` implementing `\core\di\configuration`.

---

## HTML Writer

```php
// Tag helpers
echo html_writer::tag('div', $content, ['class' => 'myclass', 'id' => 'myid']);
echo html_writer::empty_tag('input', ['type' => 'text', 'name' => 'q']);
echo html_writer::link($url, $linktext, ['class' => 'btn btn-primary']);
echo html_writer::start_tag('ul');
echo html_writer::end_tag('ul');
```

---

## moodle_url

```php
$url = new moodle_url('/mod/myplugin/view.php', ['id' => $cmid, 'action' => 'edit']);
$url->out();           // full URL
$url->out(false);      // URL without HTML encoding
$url->param('page', 2);  // add/update param
redirect($url);
```
