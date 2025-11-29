# Frugal-iot-client FAQ

### how to develop 
TODO-write this up! 

### routing within the page

There are a number of methods used to route information so that changes happen inside the page, I acknowledge this is confusing, and some tidying up is likely once this documentation clarifies what is happening. 

#### General, no exceptions, route

Note there are topics - that recognize MQTT topics, and there are elements, that render those topics.  At the moment that is a 1:1 relationship. 
...
* Mqtt subscriptions most (except for "wired") go to Node's message_received
* MqttNode's mesage_received -> 
* MqttNode.topicValueSet -> mt
* MqttTopic.message_received(topic, message) -> el; then (before possibly rerendering and updating graph)
* MessageReceived.topicValueSet 

#### Via a slot e.g. `frugal_iot/id` to the name displayed on the node. 

Each node has a `MqttGroupFrugalIot`.
`MqttGroupFrugalIot.render`sets up a slot `el('slot', {name: 'name', class: 'name'})`

Then in the specification of the `frugal_iot` group.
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
So in `MqttNode.addGroupFromTemplate`, the `name` leaf is specified to be a `MqttText` that gets a `slot` attribute and so ends up in there. 

TODO write up how the incoming message creates or modifies that `MqttText`

#### Special casing in `topicChanged`, e.g. The Battery Indicator image 

1. `battery/battery' is configured in `discover_mod` as a Text field
2. `MqttReceiver.topicValueSet` calls `MqttNode.topicChanged`
3. `MqttNode.topicChanged` catches special cases, including `battery` and sets the src of the node's batteryIndicator
4. `MqttGroupFrugalIot.render` has `this.state.elements.batteryIndicator = el('img', {src: xxx})`

TODO: Improvements to make: instead, at step 2, set the attribute `batteryindicator` of the node, then route that with code similar to topicChanged

#### ledbuiltin to the indicator on the summary line of the node

1. In `discover_mod.ledbuiltin.on` uses `discover_io.on` which is a `toggle`. 
2. `MqttReceiver.topicValueSet` sets attribute on node
3. 

#### Via setAttribute
TODO-write up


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


