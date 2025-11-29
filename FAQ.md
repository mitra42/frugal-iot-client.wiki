# Frugal-iot-client FAQ

### how to develop 
TODO-write this up! 

### routing within the page

There are a number of methods used to route information so that changes happen inside the page, I acknowledge this is confusing, and some tidying up is likely once this documentation clarifies what is happening. 

#### Via a slot e.g. `frugal_iot/id` to the name displayed on the node. 

Each node has a `MqttGroupFrugalIot`
containing a slot `el('slot', {name: 'name', class: 'name'})`

In the specification of the `frugal_iot` group.
```
frugal_iot:
  ...
  - leaf:     id
    slot:     id
    name:     Node ID
    type:     text
    display:  text
    rw:       r
```
So in `MqttNode.addGroupFromTemplate` id leaf is specified to be a `MqttText` that gets a `slot` attribute and so ends up in that position.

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


