With commands, you can send messages to custom paint run time. Command is a postMessage call with Javascript from another window, tab or document, to tell custom paint to perform actions. You can control the image, layers, effects, undo history and almost everything that is inside your custom paint application.

You can also chain the commands with semicolons (;) if you use the [query parameter](https://github.com/sumo-apps/custom-docs/wiki/2-Query-Parameters#commands).

Using commands is very simple. Take a look for [this example](https://cdn.sumo.app/docs/custom-example.html) for integration.

Basically, you just send the command to custom content window to perform actions:

```javascript
// sending commands to sumo (iframe)
sumo = document.getElementById('sumo')
sumo.contentWindow.postMessage({ 'command': 'command-to-send:optional-value' }, '*')
```

Here is a simple example for choosing the AI tool with prompt "dog" and generating the image.

```javascript
// send commands to sumo
function command(c) {
  document.getElementById('sumo').contentWindow.postMessage({'command': c }, "*");
}

command('ai-create:dog')
command('ai-generate')
```

# Adjustments

Commands for adjusting the colors.

## adjustment-b

Update yellow-blue value of color adjustments. Possible values from -1 to 1.

http://localhost:3000/?mode=dev&commands=modal-adjust-colors;adjustment-b:0.5  

## adjustment-brightness

Update brightness value of color adjustments. Possible values from -1 to 1.

http://localhost:3000/?mode=dev&commands=modal-adjust-colors;adjustment-brightness:0.5

## adjustment-contrast

Update contrast value of color adjustments. Possible values from -1 to 1.

http://localhost:3000/?mode=dev&commands=modal-adjust-colors;adjustment-contrast:0.5

## adjustment-exposure

Update exposure value of color adjustments. Possible values from -1 to 1.

http://localhost:3000/?mode=dev&commands=modal-adjust-colors;adjustment-exposure:0.5

## adjustment-g

Update magenta-green value of color adjustments. Possible values from -1 to 1.

http://localhost:3000/?mode=dev&commands=modal-adjust-colors;adjustment-g:0.5

## adjustment-hue

Update hue value of color adjustments. Possible values from -1 to 1.

http://localhost:3000/?mode=dev&commands=modal-adjust-colors;adjustment-hue:0.5

## adjustment-r

Update cyan-red value of color adjustments. Possible values from -1 to 1.

http://localhost:3000/?mode=dev&commands=modal-adjust-colors;adjustment-r:0.5

## adjustment-saturation

Update saturation value of color adjustments. Possible values from -1 to 1.

http://localhost:3000/?mode=dev&commands=modal-adjust-colors;adjustment-saturation:0.5

## adjustment-temperature

Update temperature value of color adjustments. Possible values from -1 to 1.

http://localhost:3000/?mode=dev&commands=modal-adjust-colors;adjustment-temperature:0.5

## adjustment-tint

Update tint value of color adjustments. Possible values from -1 to 1.

http://localhost:3000/?mode=dev&commands=modal-adjust-colors;adjustment-tint:0.5

## adjustment-vibrance

Update vibrance value of color adjustments. Possible values from -1 to 1.

http://localhost:3000/?mode=dev&commands=modal-adjust-colors;adjustment-vibrance:0.5

# AI

Commands for AI features.

## ai-create

Open AI tool with create mode. Optional parameter prompt.

http://localhost:3000/?mode=dev&commands=ai-create
http://localhost:3000/?mode=dev&commands=ai-create:lion

## ai-fix-face

Perform AI fix face command.

http://localhost:3000/?mode=dev&commands=ai-fix-face

## ai-generate

Generate AI image based on the mode and prompt.

http://localhost:3000/?mode=dev&commands=ai-generate

## ai-instruct

Open AI tool with instruct mode. Optional parameter prompt.

http://localhost:3000/?mode=dev&commands=ai-instruct
http://localhost:3000/?mode=dev&commands=ai-instruct:rabbit

## ai-prompt

Change the AI prompt.

http://localhost:3000/?mode=dev&commands=ai-prompt:dog

## ai-prompt-negative

Change the negative prompt.

http://localhost:3000/?mode=dev&commands=ai-prompt-negative:cat

## ai-prompt-randomize

Randomize new prompt and negative prompt.

http://localhost:3000/?mode=dev&commands=ai-prompt-randomize

## ai-reimagine

Open AI tool with reimagine mode. Optional parameter prompt.

http://localhost:3000/?mode=dev&commands=ai-reimagine
http://localhost:3000/?mode=dev&commands=ai-reimagine:mouse

## ai-remove-background

Perform AI remove background command.

http://localhost:3000/?mode=dev&commands=ai-remove-background

## ai-scale-and-enhance

Perform AI scale and enhance command.

http://localhost:3000/?mode=dev&commands=ai-scale-and-enhance

## ai-scale-up

Perform AI scale up command.

http://localhost:3000/?mode=dev&commands=ai-scale-up

# API

API related commands.

## api-save

Perform API save command.

http://localhost:3000/?mode=dev&commands=api-save

# APP

General commands for the app.

## app-alert

Show alert message. Supports language strings.
Full list of language strings is available [here](https://github.com/sumo-apps/custom-docs/blob/main/texts/en/custom.json).

http://localhost:3000/?mode=dev&commands=app-alert:login_first

## app-install

Ask to install the app (PWA).

http://localhost:3000/?mode=dev&commands=app-install

## app-language

Change the app language.

http://localhost:3000/?mode=dev&commands=app-language:fi

## app-message

Add message below the top banner for the user.

http://localhost:3000/?mode=dev&commands=app-message:Custom%20message.

## app-reset

Reset the app settings and image to defaults.

http://localhost:3000/?mode=dev&commands=app-reset

## app-shortcut

Run shortcut button. Possible values from 1 to 10.

http://localhost:3000/?mode=dev&commands=app-shortcut:1

## app-style

Update style for app element. Value should be in following format: element:parameter:value.

Example: http://localhost:3000/?mode=dev&commands=app-style:menu:background:red

## app-view-toggle

Toggle app view between 3D and canvas. 3D object needs to be loaded.

http://localhost:3000/?mode=dev&commands=app-view-toggle

## app-reset-user-data

Removes all user saved gradients, color swatches and shortcut buttons on cloud.

http://localhost:3000/?mode=dev&commands=app-reset-user-data

# Brush

Brush related commands.

## brush-angle-random

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-angle-random

## brush-color

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-color

## brush-color-random

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-color-random

## brush-color-shortcut

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-color-shortcut

## brush-drawing-assists

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-drawing-assists

## brush-dynamics

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-dynamics

## brush-dynamics-scale

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-dynamics-scale

## brush-fade-in

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-fade-in

## brush-fade-out

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-fade-out

## brush-gravity

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-gravity

## brush-hue

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-hue

## brush-ink-fade

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-ink-fade

## brush-jitter

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-jitter

## brush-light

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-light

## brush-livestroke

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-livestroke

## brush-load

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-load

## brush-opacity

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-opacity

## brush-perspective

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-perspective

## brush-preset-save

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-preset-save

## brush-pressure

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-pressure

## brush-rotate

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-rotate

## brush-saturation

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-saturation

## brush-scale-random

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-scale-random

## brush-set-color

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-set-color

## brush-size

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-size

## brush-spacing

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-spacing

## brush-spinner

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-spinner

## brush-symmetry

Description coming soon...

http://localhost:3000/?mode=dev&commands=brush-symmetry

## file-backup

Description coming soon...

http://localhost:3000/?mode=dev&commands=file-backup

## file-download

Description coming soon...

http://localhost:3000/?mode=dev&commands=file-download

## file-export-project

Description coming soon...

http://localhost:3000/?mode=dev&commands=file-export-project

## file-new

Description coming soon...

http://localhost:3000/?mode=dev&commands=file-new

## file-open-from-cloud

Description coming soon...

http://localhost:3000/?mode=dev&commands=file-open-from-cloud

## file-open-object

Description coming soon...

http://localhost:3000/?mode=dev&commands=file-open-object

## file-open-pricing

Description coming soon...

http://localhost:3000/?mode=dev&commands=file-open-pricing

## file-open-url

Description coming soon...

http://localhost:3000/?mode=dev&commands=file-open-url

## file-open-work

Description coming soon...

http://localhost:3000/?mode=dev&commands=file-open-work

## file-open-work-page

Description coming soon...

http://localhost:3000/?mode=dev&commands=file-open-work-page

## file-restore

Description coming soon...

http://localhost:3000/?mode=dev&commands=file-restore

## file-save-to-cloud

Description coming soon...

http://localhost:3000/?mode=dev&commands=file-save-to-cloud

## gradient-randomize

Description coming soon...

http://localhost:3000/?mode=dev&commands=gradient-randomize

## gradient-reverse

Description coming soon...

http://localhost:3000/?mode=dev&commands=gradient-reverse

## image-canvas

Description coming soon...

http://localhost:3000/?mode=dev&commands=image-canvas

## image-copy

Description coming soon...

http://localhost:3000/?mode=dev&commands=image-copy

## image-copy-selection

Description coming soon...

http://localhost:3000/?mode=dev&commands=image-copy-selection

## image-create-coloring-project

Description coming soon...

http://localhost:3000/?mode=dev&commands=image-create-coloring-project

## image-crop

Description coming soon...

http://localhost:3000/?mode=dev&commands=image-crop

## image-crop-auto

Description coming soon...

http://localhost:3000/?mode=dev&commands=image-crop-auto

## image-export

Description coming soon...

http://localhost:3000/?mode=dev&commands=image-export

## image-export-preview

Description coming soon...

http://localhost:3000/?mode=dev&commands=image-export-preview

## image-flatten

Description coming soon...

http://localhost:3000/?mode=dev&commands=image-flatten

## image-flip-horizontal

Description coming soon...

http://localhost:3000/?mode=dev&commands=image-flip-horizontal

## image-flip-vertical

Description coming soon...

http://localhost:3000/?mode=dev&commands=image-flip-vertical

## image-layer-from-selection

Description coming soon...

http://localhost:3000/?mode=dev&commands=image-layer-from-selection

## image-redo

Description coming soon...

http://localhost:3000/?mode=dev&commands=image-redo

## image-reset

Description coming soon...

http://localhost:3000/?mode=dev&commands=image-reset

## image-rotate-180

Description coming soon...

http://localhost:3000/?mode=dev&commands=image-rotate-180

## image-rotate-90

Description coming soon...

http://localhost:3000/?mode=dev&commands=image-rotate-90

## image-rotate-90-ccw

Description coming soon...

http://localhost:3000/?mode=dev&commands=image-rotate-90-ccw

## image-size

Description coming soon...

http://localhost:3000/?mode=dev&commands=image-size

## image-undo

Description coming soon...

http://localhost:3000/?mode=dev&commands=image-undo

## layer-add

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-add

## layer-add-color

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-add-color

## layer-add-mask

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-add-mask

## layer-analyze-colors

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-analyze-colors

## layer-blending-mode

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-blending-mode

## layer-brush-texture

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-brush-texture

## layer-brush-tip

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-brush-tip

## layer-center

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-center

## layer-clear

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-clear

## layer-copy

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-copy

## layer-copy-selection

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-copy-selection

## layer-cut

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-cut

## layer-delete

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-delete

## layer-duplicate

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-duplicate

## layer-export

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-export

## layer-export-all

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-export-all

## layer-flip-horizontal

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-flip-horizontal

## layer-flip-vertical

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-flip-vertical

## layer-generate

Generate layers based on layer data.

http://localhost:3000/?mode=dev&commands=layer-generate

## layer-hide

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-hide

## layer-import

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-import

## layer-import-mask

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-import-mask

## layer-import-url

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-import-url

## layer-invert-colors

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-invert-colors

## layer-lock

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-lock

## layer-merge-down

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-merge-down

## layer-name

Update the name of the current layer.

http://localhost:3000/?mode=dev&commands=layer-name:test

## layer-move

Move layer to new index.

http://localhost:3000/?mode=dev&commands=layer-move:0:2 (move layer from index 0 to index 2)

## layer-paste

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-paste

## layer-rotate-180

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-rotate-180

## layer-rotate-90

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-rotate-90

## layer-rotate-90-ccw

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-rotate-90-ccw

## layer-scale-to-cover

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-scale-to-cover

## layer-scale-to-fit

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-scale-to-fit

## layer-select

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-select

## layer-show

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-show

## layer-toggle

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-toggle

## layer-toggle-lock

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-toggle-lock

## layer-unlock

Description coming soon...

http://localhost:3000/?mode=dev&commands=layer-unlock

## lens-burn

Description coming soon...

http://localhost:3000/?mode=dev&commands=lens-burn

## lens-clarity

Description coming soon...

http://localhost:3000/?mode=dev&commands=lens-clarity

## lens-clear

Description coming soon...

http://localhost:3000/?mode=dev&commands=lens-clear

## lens-cmyk-halftone

Description coming soon...

http://localhost:3000/?mode=dev&commands=lens-cmyk-halftone

## lens-difference-of-gaussian

Description coming soon...

http://localhost:3000/?mode=dev&commands=lens-difference-of-gaussian

## lens-directional-blur

Description coming soon...

http://localhost:3000/?mode=dev&commands=lens-directional-blur

## lens-displace

Description coming soon...

http://localhost:3000/?mode=dev&commands=lens-displace

## lens-hexallate

Description coming soon...

http://localhost:3000/?mode=dev&commands=lens-hexallate

## lens-kaleidoscope

Description coming soon...

http://localhost:3000/?mode=dev&commands=lens-kaleidoscope

## lens-pixelate

Description coming soon...

http://localhost:3000/?mode=dev&commands=lens-pixelate

## lens-spin-blur

Description coming soon...

http://localhost:3000/?mode=dev&commands=lens-spin-blur

## modal-about

Description coming soon...

http://localhost:3000/?mode=dev&commands=modal-about

## modal-adjust-colors

Description coming soon...

http://localhost:3000/?mode=dev&commands=modal-adjust-colors

## modal-ai-images-browser

Description coming soon...

http://localhost:3000/?mode=dev&commands=modal-ai-images-browser

## modal-analyze-colors

Description coming soon...

http://localhost:3000/?mode=dev&commands=modal-analyze-colors

## modal-canvas-size

Description coming soon...

http://localhost:3000/?mode=dev&commands=modal-canvas-size

## modal-convert-to-coloring

Description coming soon...

http://localhost:3000/?mode=dev&commands=modal-convert-to-coloring

## modal-image-size

Description coming soon...

http://localhost:3000/?mode=dev&commands=modal-image-size

## modal-import-coloring

Description coming soon...

http://localhost:3000/?mode=dev&commands=modal-import-coloring

## modal-import-object

Description coming soon...

http://localhost:3000/?mode=dev&commands=modal-import-object

## modal-lenses

Description coming soon...

http://localhost:3000/?mode=dev&commands=modal-lenses

## modal-login

Description coming soon...

http://localhost:3000/?mode=dev&commands=modal-login

## modal-new

Description coming soon...

http://localhost:3000/?mode=dev&commands=modal-new

## modal-new-coloring

Description coming soon...

http://localhost:3000/?mode=dev&commands=modal-new-coloring

## modal-object-browser

Description coming soon...

http://localhost:3000/?mode=dev&commands=modal-object-browser

## modal-open-from-cloud

Description coming soon...

http://localhost:3000/?mode=dev&commands=modal-open-from-cloud

## modal-open-from-device

Description coming soon...

http://localhost:3000/?mode=dev&commands=modal-open-from-device

## modal-open-from-url

Description coming soon...

http://localhost:3000/?mode=dev&commands=modal-open-from-url

## modal-save-to-cloud

Description coming soon...

http://localhost:3000/?mode=dev&commands=modal-save-to-cloud

## modal-save-to-device

Description coming soon...

http://localhost:3000/?mode=dev&commands=modal-save-to-device

## modal-share

Description coming soon...

http://localhost:3000/?mode=dev&commands=modal-share

## modal-two-factor-auth

Description coming soon...

http://localhost:3000/?mode=dev&commands=modal-two-factor-auth

## object-mesh

Description coming soon...

http://localhost:3000/?mode=dev&commands=object-mesh

## panel-close

Close panels or individual panel.

http://localhost:3000/?mode=dev&commands=panel-close (close all panels)
http://localhost:3000/?mode=dev&commands=panel-close:layers (close only layers panel)

## panel-info

Description coming soon...

http://localhost:3000/?mode=dev&commands=panel-info

## panel-layers

Description coming soon...

http://localhost:3000/?mode=dev&commands=panel-layers

## panel-user

Description coming soon...

http://localhost:3000/?mode=dev&commands=panel-user

## select-all

Description coming soon...

http://localhost:3000/?mode=dev&commands=select-all

## select-alpha

Description coming soon...

http://localhost:3000/?mode=dev&commands=select-alpha

## select-area

Description coming soon...

http://localhost:3000/?mode=dev&commands=select-area

## select-deselect

Description coming soon...

http://localhost:3000/?mode=dev&commands=select-deselect

## select-duplicate

Description coming soon...

http://localhost:3000/?mode=dev&commands=select-duplicate

## select-erase

Description coming soon...

http://localhost:3000/?mode=dev&commands=select-erase

## select-invert

Description coming soon...

http://localhost:3000/?mode=dev&commands=select-invert

## select-magic-fill

Description coming soon...

http://localhost:3000/?mode=dev&commands=select-magic-fill

## shape-bring-to-front

Description coming soon...

http://localhost:3000/?mode=dev&commands=shape-bring-to-front

## shape-delete

Description coming soon...

http://localhost:3000/?mode=dev&commands=shape-delete

## shape-send-to-back

Description coming soon...

http://localhost:3000/?mode=dev&commands=shape-send-to-back

## text-add

Add new text element.

http://localhost:3000/?mode=dev&commands=text-add:test

## text-align-bottom

Description coming soon...

http://localhost:3000/?mode=dev&commands=text-align-bottom

## text-align-center

Description coming soon...

http://localhost:3000/?mode=dev&commands=text-align-center

## text-align-left

Description coming soon...

http://localhost:3000/?mode=dev&commands=text-align-left

## text-align-middle

Description coming soon...

http://localhost:3000/?mode=dev&commands=text-align-middle

## text-align-right

Description coming soon...

http://localhost:3000/?mode=dev&commands=text-align-right

## text-align-top

Description coming soon...

http://localhost:3000/?mode=dev&commands=text-align-top

## tool-adjustmentbrush

Description coming soon...

http://localhost:3000/?mode=dev&commands=tool-adjustmentbrush

## tool-ai

Description coming soon...

http://localhost:3000/?mode=dev&commands=tool-ai

## tool-brush

Description coming soon...

http://localhost:3000/?mode=dev&commands=tool-brush

## tool-circle

Description coming soon...

http://localhost:3000/?mode=dev&commands=tool-circle

## tool-color

Description coming soon...

http://localhost:3000/?mode=dev&commands=tool-color

## tool-crop

Description coming soon...

http://localhost:3000/?mode=dev&commands=tool-crop

## tool-dashedline

Description coming soon...

http://localhost:3000/?mode=dev&commands=tool-dashedline

## tool-ellipsoid

Description coming soon...

http://localhost:3000/?mode=dev&commands=tool-ellipsoid

## tool-eraser

Description coming soon...

http://localhost:3000/?mode=dev&commands=tool-eraser

## tool-eyedropper

Description coming soon...

http://localhost:3000/?mode=dev&commands=tool-eyedropper

## tool-gradient

Description coming soon...

http://localhost:3000/?mode=dev&commands=tool-gradient

## tool-lasso

Description coming soon...

http://localhost:3000/?mode=dev&commands=tool-lasso

## tool-move

Description coming soon...

http://localhost:3000/?mode=dev&commands=tool-move

## tool-paintbucket

Description coming soon...

http://localhost:3000/?mode=dev&commands=tool-paintbucket

## tool-polygon

Description coming soon...

http://localhost:3000/?mode=dev&commands=tool-polygon

## tool-rectangle

Description coming soon...

http://localhost:3000/?mode=dev&commands=tool-rectangle

## tool-secondary

Description coming soon...

http://localhost:3000/?mode=dev&commands=tool-secondary

## tool-select

Description coming soon...

http://localhost:3000/?mode=dev&commands=tool-select

## tool-smudge

Description coming soon...

http://localhost:3000/?mode=dev&commands=tool-smudge

## tool-star

Description coming soon...

http://localhost:3000/?mode=dev&commands=tool-star

## tool-text

Description coming soon...

http://localhost:3000/?mode=dev&commands=tool-text