# Frugal-iot-client FAQ

### how to develop 
TODO-write this up! 

### routing within the page

There are a number of methods used to route information so that changes happen inside the page, I acknowledge this is confusing, and some tidying up is likely once this documentation clarifies what is happening. 

#### Structure 

The hierarchy in a message such as `dev/lotus/esp123/sht/temperature/max`

| example     | level                            | represented by         | Abbrev |
|-------------|----------------------------------|------------------------|--------|
| dev         | Organization (managing projects) | MqttOrganization       | MO     |
| lotus       | Project (typically a place)      | MqttProject            | MP     |
| esp123      | Node                             | MqttNode               | MN     |
| sht         | Module (e.g. a sensor in a node) | MqttGroup              | MG     |
| temperature | Leaf (a value from a sensor)     | MqttXxx (e.g. MqttBar) | MX     |
| max         | Parameter (color, name, min, etc)| MqttXxx.state.max      |        |

Further: 
* All the MqttXxx (MX) are subclasses of MqttReceiver (MR)
* A topic represents a pattern being matched for currently there is a 1:1 relationship between a MqttTopic and either a MqttXxx or MqttNode or MqttProject or MqttOrganization


Note the terminology
topicPath: dev/lotus/esp123/sht/temperature or dev/lotus/esp123/sht/temperature/max
topicTwig: sht/temperature or sht/temperature/max
topicLeaf: temperature or temperature/max
topicParameter: max
topic: ambiguous but usually topicPath (historically topic was used for any of the above)

#### General, routing - when there are no exceptions

Note that, in HTML's internal routing, a message can be set to `HTMLElement.setAttribute()` and it will be caught by `HTMLElement.changeAttribute` if, and only if, it is present in the `observedAttributes` for that element.  This is abbreviated here as `-> changeAttribute`

...
* A subscription maps usually a wild card topic for all messages that go to a node to the `messageReceived()` of a (MT) associated with a MqttNode (MN)
* MT.message_received -> 
* MN.topicValueSet -> finds the HTML Element (MX) associated with the topicLeaf 
* MT.messageReceived ->
* MR.topicValueSet -> then depends on if for a leaf e.g. `temperature` or a parameter `temperature/max`

For leafs
* MX.valueSet -> MR.valueSet
* and looks for enclosing group MGX.changeAttribute

For parameters
* MR.parameterSet -> 
* MT.parameterSet
* & MX.changeAttribute -> MR.changeAttribute

MGX.changeAttribute is for passing values up for summarizing in enclosing groups. 
* MG.changeAttribute is subclassed by each group (MGX) e.g. `MqttGroupLedbuiltin` to display an LED
* MG.changeAttribute should pass it up to any group it is also enclosed in (e.g. `ledbuiltin` is enclosed in `frugal-iot`) 
  * TODO-42 this is to be written

There is one notable exception that will be removed in TODO-42
* MN.topicValueSet special cases `/frugal-iot/`
* It uses a mapping of nodes to elements to direc


#### Via a slot e.g. `frugal_iot/id` to the name displayed on the node. 

TODO-42 this exception will be removed

In the specification of the `frugal_iot` group.
```
frugal_iot:
 ...
 - leaf:     name
    slot:     name
    name:     Node Name
    type:     text
    display:  text
    rw:       w
    retain:   true
```
The `slot` field causes it to set an entry in the Node's 
Each node has a `MqttGroupFrugalIot`.
`MqttGroupFrugalIot.render`sets up a slot `el('slot', {name: 'name', class: 'name'})`


So in `MqttNode.addGroupFromTemplate`, the `name` leaf is specified to be a `MqttText` that gets a `slot` attribute and so ends up in there. 

MqttNode.topicValueSet routes anything such as dev/lotus/esp123/frugal_iot/name to e.g. the name's MqttText.changeAttribute

#### Special casing in `topicChanged`, e.g. The Battery Indicator image 

TODO-42 this exception will be removed

1. `battery/battery' is configured in `discover_mod` as a Text field
2. `MqttReceiver.topicValueSet` calls `MqttNode.topicChanged`
3. `MqttNode.topicChanged` catches special cases, including `battery` and sets the src of the node's batteryIndicator
4. `MqttGroupFrugalIot.render` has `this.state.elements.batteryIndicator = el('img', {src: xxx})`

TODO: Improvements to make: instead, at step 2, set the attribute `batteryindicator` of the node, then route that with code similar to topicChanged

### html-element-extended

#### Why use html-element-extended instead of react, vue, svelte etc?
 * React requires a compile step and doesnt really do anything that webComponents can't do directly.
 * Svelte by default is built for server side rendering, and part of the object is to make the server easily scalable.
 * I've never used vue, so can't comment.

In essence, each of these frameworks comes in and out of popularity, and typically the key features get incorporated in the browser anyway. Having put my first websites up in the early '90s I've seen these frameworks come and go, and become a weight that stops sites evolving. 
So I prefer to build browser-side only. 

html-element-extended is a minimalist library, that allows easier development of webcomponents. In particular it defines "EL" 


#### How does EL() or el() work

EL follows the same semantics as HTML, so:
```
EL('a', {href: "foo.jpg"}, [ 
  EL('span', {}, [ "nice image" ] ) 
```
Compiles to the same as
```
<a href="foo.jpg">
  <span>nice image</span>
</a>
```
It doesn't require a compile step.

We could just use something like
```
foo.innerHTML = '<a href="foo.jpg">
  <span>nice image</span>
</a>'
```
But this does not work as well when some of that innerHTML is programmatically generated as it is in practice. 


