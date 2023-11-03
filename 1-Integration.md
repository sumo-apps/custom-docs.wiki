# Integration

Sumo Custom is very easy to integrate with any web application or website. Easiest way is to use the <iframe> tag. Just add iframe-tag to body of your html:

```html
<iframe id="sumo" src="https://custom.sumo.app"></iframe>
```

## Query parameters

[Query parameters](https://github.com/sumo-apps/custom-docs/wiki/2-Query-Parameters) allow you to initialize the application with your own settings. You can change how the app looks, which tools are available, what are the default values, change the image parameters and much more.

[See complete list of query parameters](https://github.com/sumo-apps/custom-docs/wiki/2-Query-Parameters)

## Commands

With [commands](https://github.com/sumo-apps/custom-docs/wiki/3-Commands), you can send messages to custom paint run time. Command is a postMessage call with Javascript from another window, tab or document, to tell custom paint to perform actions. You can control the image, layers, effects, undo history and almost everything that is inside your custom paint application.

[See complete list of commands](https://github.com/sumo-apps/custom-docs/wiki/3-Commands)

## Messages

[Messages](https://github.com/sumo-apps/custom-docs/wiki/4-Messages) are calls from the app to outside listeners, like the parent document.

[See complete list of messages](https://github.com/sumo-apps/custom-docs/wiki/4-Messages)

## Examples

Check out our [examples](https://github.com/sumo-apps/custom-docs/wiki/5-Examples) how to get started with the integration.