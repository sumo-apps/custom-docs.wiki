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
  if(message==='paint-ready') console.log('Sumo Custom is ready')
  else if(message==='paint-api-save') saveImageToMyService(data)
}
```

# paint-adjustment-b

# paint-adjustment-brightness

# paint-adjustment-contrast

# paint-adjustment-exposure

# paint-adjustment-g

# paint-adjustment-hue

# paint-adjustment-r

# paint-adjustment-saturation

# paint-adjustment-temperature

# paint-adjustment-tint

# paint-adjustment-vibrance

# paint-ai-create

# paint-ai-fix-face

# paint-ai-generate

# paint-ai-instruct

# paint-ai-prompt

# paint-ai-prompt-randomize

# paint-ai-reimagine

# paint-ai-remove-background

# paint-ai-scale-and-enhance

# paint-ai-scale-up

# paint-api-data

# paint-api-save

# paint-app-install

# paint-app-language

# paint-app-notification-all

# paint-app-notification-seen

# paint-app-ready

# paint-app-reset

# paint-app-shortcut

# paint-app-start

# paint-app-login

# paint-app-login-2fa

# paint-app-logout

# paint-app-robot

# paint-app-work

# paint-app-work-name

# paint-app-work-status

# paint-app-work-delete

# paint-brush-angle-random

# paint-brush-color-random

# paint-brush-drawing-assists

# paint-brush-dynamics

# paint-brush-dynamics-scale

# paint-brush-fade-in

# paint-brush-fade-out

# paint-brush-gravity

# paint-brush-hue

# paint-brush-ink-fade

# paint-brush-jitter

# paint-brush-light

# paint-brush-livestroke

# paint-brush-load

# paint-brush-opacity

# paint-brush-perspective

# paint-brush-preset

# paint-brush-preset-delete

# paint-brush-preset-save

# paint-brush-pressure

# paint-brush-rotate

# paint-brush-saturation

# paint-brush-save-color-swatch

# paint-brush-scale-random

# paint-brush-set-color

# paint-brush-size

# paint-brush-spacing

# paint-brush-spinner

# paint-brush-symmetry

# paint-canvas-click

# paint-canvas-drop-image

# paint-canvas-drop-pdf

# paint-canvas-drop-zip

# paint-file-analyze-colors

# paint-file-analyze-colors-from-layer

# paint-file-backup

# paint-file-download

# paint-file-export-project

# paint-file-import-coloring

# paint-file-import-object

# paint-file-import-image

# paint-file-import-pdf

# paint-file-import-sumo

# paint-file-new

# paint-file-open-from-cloud

# paint-file-open-from-device

# paint-file-open-object

# paint-file-open-url

# paint-file-open-work-page

# paint-file-restore

# paint-file-save-to-cloud

# paint-gradient-randomize

# paint-gradient-reverse

# paint-image-canvas

# paint-image-convert-to-coloring

# paint-image-copy

# paint-image-copy-selection

# paint-image-create-coloring-project

# paint-image-crop

# paint-image-crop-auto

# paint-image-export-preview

# paint-image-flatten

# paint-image-flip-horizontal

# paint-image-flip-vertical

# paint-image-layer-from-selection

# paint-image-redo

# paint-image-reset

# paint-image-rotate-180

# paint-image-rotate-90

# paint-image-rotate-90-ccw

# paint-image-size

# paint-image-undo

# paint-layer-add

# paint-layer-add-color

# paint-layer-add-mask

# paint-layer-brush-texture

# paint-layer-brush-tip

# paint-layer-center

# paint-layer-clear

# paint-layer-copy

# paint-layer-copy-selection

# paint-layer-cut

# paint-layer-delete

# paint-layer-duplicate

# paint-layer-export

# paint-layer-export-all

# paint-layer-flip-horizontal

# paint-layer-flip-vertical

# paint-layer-hide

# paint-layer-import

# paint-layer-import-mask

# paint-layer-import-url

# paint-layer-invert-colors

# paint-layer-lock

# paint-layer-merge-down

# paint-layer-paste

# paint-layer-rotate-180

# paint-layer-rotate-90

# paint-layer-rotate-90-ccw

# paint-layer-scale-to-cover

# paint-layer-scale-to-fit

# paint-layer-select

# paint-layer-show

# paint-layer-toggle

# paint-layer-unlock

# paint-lens-burn

# paint-lens-clarity

# paint-lens-clear

# paint-lens-cmyk-halftone

# paint-lens-difference-of-gaussian

# paint-lens-directional-blur

# paint-lens-displace

# paint-lens-hexallate

# paint-lens-kaleidoscope

# paint-lens-pixelate

# paint-lens-spin-blur

# paint-modal-about

# paint-modal-adjust-colors

# paint-modal-ai-images-browser

# paint-modal-analyze-colors

# paint-modal-canvas-size

# paint-modal-convert-to-coloring

# paint-modal-image-size

# paint-modal-import-coloring

# paint-modal-import-mask

# paint-modal-import-object

# paint-modal-lenses

# paint-modal-login

# paint-modal-new

# paint-modal-new-coloring

# paint-modal-object-browser

# paint-modal-open-from-cloud

# paint-modal-open-from-device

# paint-modal-open-from-url

# paint-modal-photo

# paint-modal-save-to-cloud

# paint-modal-save-to-device

# paint-modal-share

# paint-modal-two-factor-auth

# paint-object-mesh

# paint-object-ready

# paint-panel-info

# paint-panel-layers

# paint-panel-user

# paint-select-all

# paint-select-alpha

# paint-select-area

# paint-select-deselect

# paint-select-duplicate

# paint-select-erase

# paint-select-invert

# paint-select-magic-fill

# paint-select-mode-color

# paint-select-mode-ellipsoid

# paint-select-mode-lasso

# paint-select-mode-polygon

# paint-select-mode-rectangle

# paint-shape-bring-to-front

# paint-shape-delete

# paint-shape-send-to-back

# paint-text-add

# paint-text-align-bottom

# paint-text-align-center

# paint-text-align-left

# paint-text-align-middle

# paint-text-align-right

# paint-text-align-top

# paint-tool-adjustmentbrush

# paint-tool-ai

# paint-tool-ai-pro

# paint-tool-brush

# paint-tool-brush-pro

# paint-tool-crop

# paint-tool-dashedline

# paint-tool-ellipsoid

# paint-tool-eraser

# paint-tool-eyedropper

# paint-tool-gradient

# paint-tool-gradient-pro

# paint-tool-move

# paint-tool-move-pro

# paint-tool-paintbucket

# paint-tool-polygon

# paint-tool-rectangle

# paint-tool-select

# paint-tool-select-pro

# paint-tool-smudge

# paint-tool-star

# paint-tool-text

# paint-tool-text-pro