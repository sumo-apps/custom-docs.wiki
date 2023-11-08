# Introduction

Messages are calls from the app to outside listeners, like the parent document.

Easiest way to integrate messages is to use iframe and include this script:

```html
<script src="https://cdn.sumo.app/scripts/postmessage.js"></script>
```

This script (postmessage.js) has event listeners and message receivers:

```javascript
// add event listener for listening messages from sumo custom
if(window.addEventListener) window.addEventListener("message", onMessage, false);
else if (window.attachEvent) window.attachEvent("onmessage", onMessage);

// message receiver for sumo custom and send it to message function
function onMessage(e) {
  if (typeof(window[e.data.f]) == "function") {
    if(e.data.d) window[e.data.f].call(null, e.data.m, e.data.d);
    else window[e.data.f].call(null, e.data.m);
  }
}
```

Only thing you need to add is the function where it will pass the events and data:

```javascript
// receive message from custom
function message(message,data={}) {
  console.log(message,JSON.stringify(data));
}
```

You can pass the data to your custom logic, here we receive the image data:

```javascript
function message(message,data={}) {
  if(message==='app-ready') console.log('Sumo Custom is ready')
  else if(message==='api-data') saveImageToMyService(data)
}
```

# Messages

## paint-adjustment-b

Coming soon...

## paint-adjustment-brightness

Coming soon...

## paint-adjustment-contrast

Coming soon...

## paint-adjustment-exposure

Coming soon...

## paint-adjustment-g

Coming soon...

## paint-adjustment-hue

Coming soon...

## paint-adjustment-r

Coming soon...

## paint-adjustment-saturation

Coming soon...

## paint-adjustment-temperature

Coming soon...

## paint-adjustment-tint

Coming soon...

## paint-adjustment-vibrance

Coming soon...

## paint-ai-create

Coming soon...

## paint-ai-fix-face

Coming soon...

## paint-ai-generate

Coming soon...

## paint-ai-instruct

Coming soon...

## paint-ai-prompt

Coming soon...

## paint-ai-prompt-randomize

Coming soon...

## paint-ai-reimagine

Coming soon...

## paint-ai-remove-background

Coming soon...

## paint-ai-scale-and-enhance

Coming soon...

## paint-ai-scale-up

Coming soon...

## paint-api-data

Coming soon...

## paint-api-save

Coming soon...

## paint-app-install

Coming soon...

## paint-app-language

Coming soon...

## paint-app-notification-all

Coming soon...

## paint-app-notification-seen

Coming soon...

## paint-app-ready

Coming soon...

## paint-app-reset

Coming soon...

## paint-app-shortcut

Coming soon...

## paint-app-start

Coming soon...

## paint-app-login

Coming soon...

## paint-app-login-2fa

Coming soon...

## paint-app-logout

Coming soon...

## paint-app-robot

Coming soon...

## paint-app-work

Coming soon...

## paint-app-work-name

Coming soon...

## paint-app-work-status

Coming soon...

## paint-app-work-delete

Coming soon...

## paint-brush-angle-random

Coming soon...

## paint-brush-color-random

Coming soon...

## paint-brush-drawing-assists

Coming soon...

## paint-brush-dynamics

Coming soon...

## paint-brush-dynamics-scale

Coming soon...

## paint-brush-fade-in

Coming soon...

## paint-brush-fade-out

Coming soon...

## paint-brush-gravity

Coming soon...

## paint-brush-hue

Coming soon...

## paint-brush-ink-fade

Coming soon...

## paint-brush-jitter

Coming soon...

## paint-brush-light

Coming soon...

## paint-brush-livestroke

Coming soon...

## paint-brush-load

Coming soon...

## paint-brush-opacity

Coming soon...

## paint-brush-perspective

Coming soon...

## paint-brush-preset

Coming soon...

## paint-brush-preset-delete

Coming soon...

## paint-brush-preset-save

Coming soon...

## paint-brush-pressure

Coming soon...

## paint-brush-rotate

Coming soon...

## paint-brush-saturation

Coming soon...

## paint-brush-save-color-swatch

Coming soon...

## paint-brush-scale-random

Coming soon...

## paint-brush-set-color

Coming soon...

## paint-brush-size

Coming soon...

## paint-brush-spacing

Coming soon...

## paint-brush-spinner

Coming soon...

## paint-brush-symmetry

Coming soon...

## paint-canvas-click

Coming soon...

## paint-canvas-drop-image

Coming soon...

## paint-canvas-drop-pdf

Coming soon...

## paint-canvas-drop-zip

Coming soon...

## paint-file-analyze-colors

Coming soon...

## paint-file-analyze-colors-from-layer

Coming soon...

## paint-file-backup

Coming soon...

## paint-file-download

Coming soon...

## paint-file-export-project

Coming soon...

## paint-file-import-coloring

Coming soon...

## paint-file-import-object

Coming soon...

## paint-file-import-image

Coming soon...

## paint-file-import-pdf

Coming soon...

## paint-file-import-sumo

Coming soon...

## paint-file-new

Coming soon...

## paint-file-open-from-cloud

Coming soon...

## paint-file-open-from-device

Coming soon...

## paint-file-open-object

Coming soon...

## paint-file-open-url

Coming soon...

## paint-file-open-work-page

Coming soon...

## paint-file-restore

Coming soon...

## paint-file-save-to-cloud

Coming soon...

## paint-gradient-randomize

Coming soon...

## paint-gradient-reverse

Coming soon...

## paint-image-canvas

Coming soon...

## paint-image-convert-to-coloring

Coming soon...

## paint-image-copy

Coming soon...

## paint-image-copy-selection

Coming soon...

## paint-image-create-coloring-project

Coming soon...

## paint-image-crop

Coming soon...

## paint-image-crop-auto

Coming soon...

## paint-image-export-preview

Coming soon...

## paint-image-flatten

Coming soon...

## paint-image-flip-horizontal

Coming soon...

## paint-image-flip-vertical

Coming soon...

## paint-image-layer-from-selection

Coming soon...

## paint-image-redo

Coming soon...

## paint-image-reset

Coming soon...

## paint-image-rotate-180

Coming soon...

## paint-image-rotate-90

Coming soon...

## paint-image-rotate-90-ccw

Coming soon...

## paint-image-size

Coming soon...

## paint-image-undo

Coming soon...

## paint-layer-add

Coming soon...

## paint-layer-add-color

Coming soon...

## paint-layer-add-mask

Coming soon...

## paint-layer-brush-texture

Coming soon...

## paint-layer-brush-tip

Coming soon...

## paint-layer-center

Coming soon...

## paint-layer-clear

Coming soon...

## paint-layer-copy

Coming soon...

## paint-layer-copy-selection

Coming soon...

## paint-layer-cut

Coming soon...

## paint-layer-delete

Coming soon...

## paint-layer-duplicate

Coming soon...

## paint-layer-export

Coming soon...

## paint-layer-export-all

Coming soon...

## paint-layer-flip-horizontal

Coming soon...

## paint-layer-flip-vertical

Coming soon...

## paint-layer-hide

Coming soon...

## paint-layer-import

Coming soon...

## paint-layer-import-mask

Coming soon...

## paint-layer-import-url

Coming soon...

## paint-layer-invert-colors

Coming soon...

## paint-layer-lock

Coming soon...

## paint-layer-merge-down

Coming soon...

## paint-layer-paste

Coming soon...

## paint-layer-rotate-180

Coming soon...

## paint-layer-rotate-90

Coming soon...

## paint-layer-rotate-90-ccw

Coming soon...

## paint-layer-scale-to-cover

Coming soon...

## paint-layer-scale-to-fit

Coming soon...

## paint-layer-select

Coming soon...

## paint-layer-show

Coming soon...

## paint-layer-toggle

Coming soon...

## paint-layer-unlock

Coming soon...

## paint-lens-burn

Coming soon...

## paint-lens-clarity

Coming soon...

## paint-lens-clear

Coming soon...

## paint-lens-cmyk-halftone

Coming soon...

## paint-lens-difference-of-gaussian

Coming soon...

## paint-lens-directional-blur

Coming soon...

## paint-lens-displace

Coming soon...

## paint-lens-hexallate

Coming soon...

## paint-lens-kaleidoscope

Coming soon...

## paint-lens-pixelate

Coming soon...

## paint-lens-spin-blur

Coming soon...

## paint-modal-about

Coming soon...

## paint-modal-adjust-colors

Coming soon...

## paint-modal-ai-images-browser

Coming soon...

## paint-modal-analyze-colors

Coming soon...

## paint-modal-canvas-size

Coming soon...

## paint-modal-convert-to-coloring

Coming soon...

## paint-modal-image-size

Coming soon...

## paint-modal-import-coloring

Coming soon...

## paint-modal-import-mask

Coming soon...

## paint-modal-import-object

Coming soon...

## paint-modal-lenses

Coming soon...

## paint-modal-login

Coming soon...

## paint-modal-new

Coming soon...

## paint-modal-new-coloring

Coming soon...

## paint-modal-object-browser

Coming soon...

## paint-modal-open-from-cloud

Coming soon...

## paint-modal-open-from-device

Coming soon...

## paint-modal-open-from-url

Coming soon...

## paint-modal-photo

Coming soon...

## paint-modal-save-to-cloud

Coming soon...

## paint-modal-save-to-device

Coming soon...

## paint-modal-share

Coming soon...

## paint-modal-two-factor-auth

Coming soon...

## paint-object-mesh

Coming soon...

## paint-object-ready

Coming soon...

## paint-panel-info

Coming soon...

## paint-panel-layers

Coming soon...

## paint-panel-user

Coming soon...

## paint-select-all

Coming soon...

## paint-select-alpha

Coming soon...

## paint-select-area

Coming soon...

## paint-select-deselect

Coming soon...

## paint-select-duplicate

Coming soon...

## paint-select-erase

Coming soon...

## paint-select-invert

Coming soon...

## paint-select-magic-fill

Coming soon...

## paint-select-mode-color

Coming soon...

## paint-select-mode-ellipsoid

Coming soon...

## paint-select-mode-lasso

Coming soon...

## paint-select-mode-polygon

Coming soon...

## paint-select-mode-rectangle

Coming soon...

## paint-shape-bring-to-front

Coming soon...

## paint-shape-delete

Coming soon...

## paint-shape-send-to-back

Coming soon...

## paint-text-add

Coming soon...

## paint-text-align-bottom

Coming soon...

## paint-text-align-center

Coming soon...

## paint-text-align-left

Coming soon...

## paint-text-align-middle

Coming soon...

## paint-text-align-right

Coming soon...

## paint-text-align-top

Coming soon...

## paint-tool-adjustmentbrush

Coming soon...

## paint-tool-ai

Coming soon...

## paint-tool-ai-pro

Coming soon...

## paint-tool-brush

Coming soon...

## paint-tool-brush-pro

Coming soon...

## paint-tool-crop

Coming soon...

## paint-tool-dashedline

Coming soon...

## paint-tool-ellipsoid

Coming soon...

## paint-tool-eraser

Coming soon...

## paint-tool-eyedropper

Coming soon...

## paint-tool-gradient

Coming soon...

## paint-tool-gradient-pro

Coming soon...

## paint-tool-move

Coming soon...

## paint-tool-move-pro

Coming soon...

## paint-tool-paintbucket

Coming soon...

## paint-tool-polygon

Coming soon...

## paint-tool-rectangle

Coming soon...

## paint-tool-select

Coming soon...

## paint-tool-select-pro

Coming soon...

## paint-tool-smudge

Coming soon...

## paint-tool-star

Coming soon...

## paint-tool-text

Coming soon...

## paint-tool-text-pro

Coming soon...