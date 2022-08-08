Research logging is implemented as an URSYS call that is inserted into the code at relevant points.

* Logs are CSV files
* Logs are saved to `/gs_packages/gem-srv/runtime/logs`

Example Call
```
/**
 * @param {string} eventName - a label for log item, e.g. an event type
 * @param {array} data - an array of data to export
 */
UR.LogEvent(eventName, ['a','b','c']);

// example
const data = { selectedInstance, scriptChange }
UR.LogEvent('StudentScriptEdit', Object.values(data));

// example
UR.LogEvent('RoundManage', ['startRound', 'round5']);

```