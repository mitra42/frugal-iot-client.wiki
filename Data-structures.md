# Data structures

The client has two halves:

* **The data tree** is plain JavaScript objects in `core.js`. It holds everything known about the nodes, along with derived values such as status, formatted readings and summaries. It needs no DOM, which is why it can be tested without a browser.
* **The elements** are web components (`mqtt-devicecard`, `mqtt-bar`, …). They are created by whichever page is displaying the tree, and they read resolved values from it.

`mqtt-wrapper` builds only the data tree. It makes no elements of its own.

For the message format itself (topics, values, `set/`, retained messages), see [Data flow and format](https://github.com/mitra42/frugal-iot/wiki/Data-flow-and-format) on the main wiki.

## Topic paths

```
org / project / nodeId / group / leaf                    read       dev/lotus/esp32-a1b2c3/sht/temperature
org / project / nodeId / set / group / leaf              write      dev/lotus/esp32-a1b2c3/set/sht/temperature
org / project / nodeId / set / group / leaf / wired      wiring     dev/lotus/esp32-a1b2c3/set/sht/temperature/wired
org / project / nodeId / set / group / leaf / max        parameter  dev/lotus/esp32-a1b2c3/set/sht/temperature/max
```

A "group" is what the main wiki calls a module: one sensor or control on a node, e.g. `sht`, `soil1`, `battery`.

| Term | Means | Example |
|---|---|---|
| `topicPath` | The full path | `dev/lotus/esp32-a1b2c3/sht/temperature` |
| `twig` | From the group onward, with `set/` removed | `sht/temperature` |
| `leaf` | The last segment | `temperature` |
| `parameter` | A sub-path under a leaf | `max`, `min`, `wired` |

Variable names use a suffix to say what they hold: `Mt` for an `MqttTopic` (`nodeMt`, `groupMt`), `El` for a DOM element, and `Path`, `Twig` or `Leaf` for strings of those kinds.

## The tree

```
MqttWrapper (mqtt-wrapper)           fetches /config.json, builds the tree
 └─ MqttTopicProject                 dev/lotus           .nodes { nodeId → MqttTopicNode }
     └─ MqttTopicNode                dev/lotus/esp32-…   .groups { groupId → MqttTopicGroup }
         └─ MqttTopicGroup           …/sht               .topics { leaf → MqttTopic }
             └─ MqttTopic            …/sht/temperature   .data [ {value, time} ], .state.value
```

| Class | Holds | Notable members |
|---|---|---|
| `MqttTopic` | One leaf: its history, schema metadata (type, min, max, rw…), and the current value | `formatted`, `canWrite`, `usableName`, `wiredTopic`, `topicPath`, `topicSetPath`, `publish()` |
| `MqttTopicGroup` | One module on a node | `summaryText()`, `summaryShort()` |
| `MqttTopicGroupRelay`, `…Ota`, `…ControlHysteresis` | Groups whose summary isn't a list of readings | Selected by `topicGroupClasses` in `core.js` |
| `MqttTopicNode` | One device. Learns its reporting interval from message timing | `status`, `deviceConfig`, `frontRows`, `summaryChips`, `usableName` |
| `MqttTopicProject` | One project. Handles discovery | `nodes`, `findTopic(path)` |
| `MqttTopicOrganization` | Location data for every project, for the organization-level map | |
| `MqttNodeStandalone` | A stub node, so an embedded widget's topic can resolve its paths | Built by `standaloneTopic()` |

Every level has a back-reference to the level above (`mt.nodeMt`, `nodeMt._projectMt`), and getters such as `mt.groupMt` and `mt.projectMt` follow them. Code reads `mt.projectMt`; it does not walk the DOM.

To find a topic, use `projectMt.findTopic(fullPath)`. Don't construct a new `MqttTopic` with a partial path.

## How the tree gets built

There is no list of nodes and topics up front. The tree grows as messages arrive:

1. `MqttWrapper.addProject` creates the `MqttTopicProject` and subscribes to `org/project`.
2. Each node announces itself by publishing its id to `org/project`. `MqttTopicProject.topicValueSet` creates a `MqttTopicNode`, which subscribes to `org/project/nodeId/#`.
3. When a message arrives for a group the node hasn't seen yet, `addGroupFromTemplate` builds the group and all its topics from the schema (`server_config.schema.modules`, mastered in `frugal-iot-server/config.d/schema/`).
4. If a leaf isn't in the module's template, `addTopicFromTemplate` tries `schema.topics`, or guesses from suffixes such as `_setpoint` and `_out`.

Each of these steps fires a document event (`frugaliot:projectchanged`, `frugaliot:topicschanged`, `frugaliot:controlgroup`), so pages can add cards or rebuild dropdowns.

## How a message is routed

```
broker → mqtt_deliver(topic, msg, retained)             core.js, matches every subscription
       → MqttTopicNode.message_received                 notes the time unless retained
       → MqttTopicNode.topicValueSet                    strips the prefix and set/, creates the group or topic if new
       → sendMessageToMatchingTopics                    groups[g].topics[leaf], direct lookup
       → MqttTopic.message_received                     a value: push onto data, set state.value
                                                        a parameter: e.g. wired → setWired()
       → fires frugaliot:groupchanged                   pages re-read what they show
```

`mqtt_deliver` is separate from the MQTT client's message handler, so the tests and `test/mock.html` inject messages through it with nothing below it mocked.

A topic can have an element bound as `mt.element` (an embedded widget or a graph). In that case the message goes to `element.topicValueSet` instead. The cards don't bind their widgets that way, so in the main UI `mt.element` is usually null. Anything that only works when it's set is broken for the main UI.

## Rules worth knowing

* **A view must not walk the tree.** A card reads resolved values (`nodeMt.frontRows`, `nodeMt.status`, `mt.formatted`). If you need a new derived value, add a getter to the data-tree class.
* **One permission gate.** `mt.canWrite` is checked in one place, where every widget chooses between an input and a display.
* **Timestamps go through `nowMs()`**, not `Date.now()`, so tests and replayed history control what "now" is.
* **Retained messages don't count as hearing from a node.** Nodes publish almost everything retained, so a subscription replays old values even from a device that died weeks ago.

More detail, including the full event table, is in the repo's [CLAUDE.md](https://github.com/mitra42/frugal-iot-client/blob/main/CLAUDE.md).
