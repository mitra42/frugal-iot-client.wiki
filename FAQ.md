# Frugal-iot-client FAQ

Questions about coding the client. For questions involving the node, server or logger, see the [main wiki](https://github.com/mitra42/frugal-iot/wiki).

### How do I set up to develop?

You need a local server. See [Developing on the server, logger and client](https://github.com/mitra42/frugal-iot/wiki/Development-%E2%80%90-getting-setup#developing-on-the-server-logger-and-client) on the main wiki. In short, clone the server, client and logger side by side, `npm link` the client into the server, run `node frugal-iot-server.js`, and open `http://localhost:8080`.

If your changes seem to have no effect, see [Why aren't my changes showing up?](#why-arent-my-changes-showing-up) below.

### Where is everything?

See [Where files are](Where-files-are).

### How is the data held, and how does a message reach the screen?

See [Data structures](Data-structures).

### How do I run the tests?

Run `npm test`. It uses `node --test` with jsdom, and needs no browser or broker. Messages are injected the same way the real client receives them, so the scenarios in `test/mock.js` exercise the whole data tree.

To see those scenarios in a browser, open `/dashboard/test/mock.html` on a running server.

The card snapshots in `test/snapshots/` fail on any change to what a card shows. If the change is intended, run `npm run test:update` and read the diff.

### Why aren't my changes showing up?

Usually it's caching:
* The server serves `/node_modules` and the client directory with `immutable, max-age=86400`.
* The server's service worker caches libraries cache-first. Devtools "disable cache" doesn't stop it. Unregister the service worker.
* A later `npm install` in the server replaces your `npm link` with the published package. Run the link again.

### Where does a sensor's name, unit or range come from?

From the schema, which is mastered in `frugal-iot-server/config.d/schema/` and delivered in `/config.json`. Which readings a device's card shows come from `devices.yaml` there. See [Including support for a new sensor](https://github.com/mitra42/frugal-iot/wiki/Including-support-for-a-new-sensor) on the main wiki.

### How do I add a new display widget?

1. Extend `MqttReceiver` for display only, or `MqttTransmitter` for read/write, in `widgets.js`.
2. In `render()`, build the shadow DOM with `el()` and keep references to the parts that change in `this.state.elements`.
3. Override `valueSet(val)` to update those parts in place. Return `false` to skip a full re-render.
4. Register it with `customElements.define('mqtt-<name>', …)`, and add a `case` in `MqttTopic.createElement()`.

### How do I translate a string?

Each language is a file in `languages/`. A key is its own English text, so English needs no file. Strings passed to `el()` as `textContent`, `title`, `placeholder` and similar attributes are translated automatically. Literal text passed as children is not, so write `el('p', {textContent: "Some text"})`, not `el('p', {}, ["Some text"])`. When you add a string, add it to `en.yaml` and to every other language file. `test/languages.test.js` checks that they match. See [Internationalization](Internationalization) for the details.

### Why can't my CSS reach inside a widget?

The widgets use shadow DOM, which page styles can't reach into. `frugaliot.css` is loaded into each shadow root as well as onto the page. Only CSS custom properties (`--fi-…`) cross the boundary, so to style a widget from outside, set a custom property outside and read it in a rule inside. The card UI and login page use light DOM, so they don't have this problem.

### Why use html-element-extended instead of React, Vue, Svelte etc.?

* React needs a compile step, and doesn't do anything that web components can't do directly.
* Svelte is built for server-side rendering by default. Part of the aim here is a server that scales easily, so rendering happens in the browser.
* I've never used Vue, so can't comment.

These frameworks come in and out of fashion, and their key features usually end up in the browser anyway. Having put my first websites up in the early '90s, I've seen frameworks come and go and become a weight that stops sites evolving. So I prefer to build for the browser only.

[html-element-extended](https://github.com/mitra42/html-element-extended) is a minimal library that makes web components easier to write. It provides the `HTMLElementExtended` base class (shadow DOM) and `HTMLElementExtendedMinimum` (light DOM), along with `EL`, `GET` and `toBool`.

### How do EL() and el() work?

`EL` has the same structure as HTML, so
```
EL('a', {href: "foo.jpg"}, [
  EL('span', {textContent: "nice image"})
])
```
builds the same thing as
```
<a href="foo.jpg">
  <span>nice image</span>
</a>
```
with no compile step. Setting `innerHTML` would also work, but it gets messy when parts of the tree are generated in code, which in practice they usually are.

`el()` in `core.js` wraps `EL` to add translation. Watch out: it only wires up `onclick`, `onchange` and `onsubmit` as event handlers. Any other function, such as `onpointerdown`, is silently ignored, so use `addEventListener` for those.
