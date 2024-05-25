# Introduction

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

# Adjustment

Commands for adjusting the colors.

## adjustment-b

Update yellow-blue value of color adjustments. Possible values from -1 to 1.

`adjustment-b:0.5`
[live](https://custom.sumo.app/?mode=dev&commands=modal-adjust-colors;adjustment-b:0.5)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-adjust-colors;adjustment-b:0.5)
[local](http://localhost:3000/?mode=dev&commands=modal-adjust-colors;adjustment-b:0.5)

## adjustment-brightness

Update brightness value of color adjustments. Possible values from -1 to 1.

`adjustment-brightness:0.5`
[live](https://custom.sumo.app/?mode=dev&commands=modal-adjust-colors;adjustment-brightness:0.5)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-adjust-colors;adjustment-brightness:0.5)
[local](http://localhost:3000/?mode=dev&commands=modal-adjust-colors;adjustment-brightness:0.5)

## adjustment-contrast

Update contrast value of color adjustments. Possible values from -1 to 1.

`adjustment-contrast:0.5`
[live](https://custom.sumo.app/?mode=dev&commands=modal-adjust-colors;adjustment-contrast:0.5)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-adjust-colors;adjustment-contrast:0.5)
[local](http://localhost:3000/?mode=dev&commands=modal-adjust-colors;adjustment-contrast:0.5)

## adjustment-exposure

Update exposure value of color adjustments. Possible values from -1 to 1.

`adjustment-exposure:0.5`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-adjust-colors;adjustment-exposure:0.5)

## adjustment-g

Update magenta-green value of color adjustments. Possible values from -1 to 1.

`adjustment-g:0.5`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-adjust-colors;adjustment-g:0.5)

## adjustment-hue

Update hue value of color adjustments. Possible values from -1 to 1.

`adjustment-hue:0.5`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-adjust-colors;adjustment-hue:0.5)

## adjustment-r

Update cyan-red value of color adjustments. Possible values from -1 to 1.

`adjustment-r:0.5`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-adjust-colors;adjustment-r:0.5)

## adjustment-saturation

Update saturation value of color adjustments. Possible values from -1 to 1.

`adjustment-saturation:0.5`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-adjust-colors;adjustment-saturation:0.5)

## adjustment-temperature

Update temperature value of color adjustments. Possible values from -1 to 1.

`adjustment-temperature:0.5`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-adjust-colors;adjustment-temperature:0.5)

## adjustment-tint

Update tint value of color adjustments. Possible values from -1 to 1.

`adjustment-tint:0.5`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-adjust-colors;adjustment-tint:0.5)

## adjustment-vibrance

Update vibrance value of color adjustments. Possible values from -1 to 1.

`adjustment-vibrance:0.5`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-adjust-colors;adjustment-vibrance:0.5)

# Adjustmentbrush

Commands for adjustmentbrush.

## adjustmentbrush-opacity

Change brush opacity for the adjustmentbrush tool.

Example: https://tatami.sumo.app/?commands=adjustmentbrush-opacity:50

## adjustmentbrush-pressure

Change brush pressure for the adjustmentbrush tool.

Example: https://tatami.sumo.app/?commands=adjustmentbrush-pressure:50

## adjustmentbrush-size

Change brush size for the adjustmentbrush tool.

Example: https://tatami.sumo.app/?commands=adjustmentbrush-size:10

## adjustmentbrush-spacing

Change brush spacing for the adjustmentbrush tool.

Example: https://tatami.sumo.app/?commands=adjustmentbrush-spacing:10

# AI

Commands for AI features.

## ai-create

Open AI tool with create mode. Optional parameter prompt.

`ai-create`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=ai-create)

`ai-create:lion`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=ai-create:lion)

## ai-fix-face

Run AI fix face for a photo.

Example: https://tatami.sumo.app/?work=face&commands=ai-fix-face

## ai-generate

Generate AI image based on the mode and prompt.

`ai-generate`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=ai-generate)

## ai-image-guidance-scale

Set image guidance scale for AI tool.

Example: https://tatami.sumo.app/?commands=ai-image-guidance-scale

## ai-instruct

Open AI tool with instruct mode. Optional parameter prompt.

`ai-instruct`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=ai-instruct)

`ai-instruct:rabbit`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=ai-instruct:rabbit)

## ai-prompt

Change the AI prompt.

`ai-prompt:dog`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=ai-prompt:dog)

## ai-prompt-negative

Change the negative prompt.

`ai-prompt-negative:cat`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=ai-prompt-negative:cat)

## ai-prompt-randomize

Randomize new prompt and negative prompt.

`ai-prompt-randomize`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=ai-prompt-randomize)

## ai-prompt-strength

Change prompt strength.

Example: https://tatami.sumo.app/?commands=ai-prompt-strenght:10

## ai-reimagine

Open AI tool with reimagine mode. Optional parameter prompt.

`ai-reimagine`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=ai-reimagine)

`ai-reimagine:mouse`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=ai-reimagine:mouse)

## ai-reimagine-strength

Set reimagine strength for AI tool.

Example: https://tatami.sumo.app/?commands=ai-reimagine-strength

## ai-remove-background

Perform AI remove background command.

`ai-remove-background`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=ai-remove-background)

## ai-scale-and-enhance

Perform AI scale and enhance command.

`ai-scale-and-enhance`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=ai-scale-and-enhance)

## ai-scale-up

Perform AI scale up command.

`ai-scale-up`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=ai-scale-up)

## ai-texture-generate

Generate AI texture.

Example: https://tatami.sumo.app/?commands=ai-texture-generate

# API

API related commands.

## api-save

Perform API save command. See api-start and api-data messages.

`api-save`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=api-save)

# App

General commands for the app.

## app-alert

Show alert message. Supports language strings.
Full list of language strings is available [here](https://github.com/sumo-apps/custom-docs/blob/main/texts/en/custom.json).

`app-alert:login_first`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=app-alert:login_first)

## app-install

Ask to install the app (PWA).

`app-install`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=app-install)

## app-language

Change the app language.

`app-language:fi`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=app-language:fi)

## app-message

Add message below the top banner for the user.

`app-message:message`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=app-message:Custom%20message.)

## app-parent

Send message to parent document.

Example: https://tatami.sumo.app/?run=false&commands=app-parent:message

## app-reset

Reset the app settings and image to defaults.

`app-reset`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=app-reset)

## app-reset-user-data

Reset user data. Removes all user saved gradients, color swatches and shortcut buttons on cloud.

`app-reset-user-data`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=app-reset-user-data)

## app-run

Run app. If app is disabled with query parameter run=false, it should be started with this command.

Example: https://tatami.sumo.app/?run=false&commands=app-run

## app-shortcut

Run shortcut button. Possible values from 1 to 10.

`app-shortcut:1`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=app-shortcut:1)

## app-style

Update style for app element. Value should be in following format: element:parameter:value.

`app-style:menu:background:red`
[dev](https://custom.sumo.app/?mode=dev&commands=app-style:menu:background:red)

## app-view-toggle

Toggle app view between 3D and canvas. 3D object needs to be loaded.

`app-view-toggle`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=app-view-toggle)

## app-work-name

Set work name.

Example: https://tatami.sumo.app/?commands=app-work-name:Test

# Brush

Brush related commands.

## brush-angle-random

Set angle random value for the brush. Possible values from 0 to 100.

`brush-angle-random:50`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-angle-random:50)

## brush-auto-rotate

Toggle brush auto rotate. Optional parameter auto rotate value.

Example: https://tatami.sumo.app/?commands=brush-auto-rotate:10

## brush-color

Set color for the brush. Hex value without hash.

`brush-color:ff0000` (set brush color to red)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-color:ff0000)

## brush-color-random

Set color random value for the brush. Possible values from 0 to 100.

`brush-color-random:50`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-color-random:50)

## brush-color-save

Save color swatch.

Example: https://tatami.sumo.app/?commands=brush-color-save

## brush-color-shortcut

Add new color shortcut. Hex value without hash.

`brush-color-shortcut:ffff00`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-color-shortcut:ffff00)

## brush-dash-length

Set brush dash length value.

Example: https://tatami.sumo.app/?commands=brush-dash-length:10

## brush-drawing-assists

Open drawing assists. Optional parameter: "symmetry", "perspective", "gravity", "spinner" or "live stroke".

`brush-drawing-assist`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-drawing-assist)

`brush-drawing-assist:gravity`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-drawing-assist:gravity)

## brush-drawing-assist-close

Close drawing assist.

Example: https://tatami.sumo.app/?commands=brush-drawing-assist-close

## brush-dynamics

Set dynamics value for the brush. Possible values from -100 to 100.

`brush-dynamics:50`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-dynamics:50)

## brush-dynamics-scale

Set dynamics scale value for the brush. Possible values from 0 to 100.

`brush-dynamics-scale:50`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-dynamics-scale:50)

## brush-fade-in

Set fade in value for the brush. Possible values from 0 to 512.

`brush-fade-in:300`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-fade-in:300)

## brush-fade-out

Set fade out value for the brush. Possible values from 0 to 512.

`brush-fade-out:300`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-fade-out:300)

## brush-gravity

Enable or disable gravity drawing assist. Optional values true or false.

`brush-gravity`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-gravity)

`brush-gravity:false`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-gravity:false)

## brush-gravity-aim

Set brush gravity aim value.

Example: https://tatami.sumo.app/?commands=brush-gravity-aim:10

## brush-gravity-friction

Set brush gravity friction value.

Example: https://tatami.sumo.app/?commands=brush-gravity-friction:10

## brush-gravity-rope-length

Set brush gravity rope value.

Example: https://tatami.sumo.app/?commands=brush-gravity-rope-length:10

## brush-hue

Set brush hue value in degrees. Possible values from 0 to 360.

`brush-hue:100` (hue color 100 degrees)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-color:ff0000;brush-hue:100)

## brush-ink-fade

Set ink fade value for the brush. Possible values from 0 to 100.

`brush-ink-fade:50`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-ink-fade:50)

## brush-jitter

Set jitter value for the brush. Possible values from 0 to 30.

`brush-jitter:20`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-jitter:20)

## brush-light

Set brightness value for the brush. Possible values from 0 to 100.

`brush-light:80` (set brush lightness to 80 %)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-light:80)

## brush-livestroke

Activate livestroke drawing assist. Optional parameter for deactivation.

`brush-livestroke` (activate livestroke drawing assist)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-livestroke)

`brush-livestroke:false` (deactivate livestroke drawing assist)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-livestroke:false)

## brush-load

Load brush. Required parameter brush id.

`brush-load:1002` (load brush 1003)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-load:1003)

## brush-opacity

Change the brush opacity. Required parameter opacity in percent.

`brush-opacity:50` (set brush opacity to 50 percent)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-opacity:50)

## brush-perspective

Activate perspective drawing assist. Optional parameter for deactivation.

`brush-perspective` (activate perspective drawing assist)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-perspective)

`brush-perspective:false` (deactivate perspective drawing assist)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-perspective:false)

## brush-pressure

Change the brush pressure. Required parameter pressure from 0 to 100.

`brush-pressure:50`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-pressure:50)

## brush-pressure-sensitivity

Change the brush pressure sensitivity. Required parameter from 0 to 100.

Example: https://tatami.sumo.app/?commands=brush-pressure-sensitivity:50

## brush-rotate

Change the brush rotation. Required parameter rotation from 0 to 100.

`brush-rotate:30`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-rotate:30)

## brush-saturation

Change the brush saturation. Required parameter saturation in percents.

`brush-saturation:30` (saturate the brush color with 30%)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-saturation:30)

## brush-scale-random

Change the brush scale random. Required parameter size in percents.

`brush-scale-random:20`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-scale-random:20)

## brush-size

Change the brush size. Required parameter size in pixels.

`brush-size:100` (set brush size to 100 pixels)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-size:100)

## brush-spacing

Change the brush spacing. Required parameter spacing in pixels.

`brush-spacing:10` (set brush spacing to 10 pixels)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-spacing:10)

## brush-spinner

Activate spinner drawing assist. Optional parameter for deactivation.

`brush-spinner` (activate spinner drawing assist)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-spinner)

`brush-spinner:false` (deactivate spinner drawing assist)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-spinner:false)

## brush-spinner-speed

Spinner drawing assist speed.

Example: https://tatami.sumo.app/?commands=brush-spinner-speed:10

## brush-symmetry

Activate symmetry drawing assist. Optional parameter points.

`brush-symmetry` (activate symmetry drawing assist)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-symmetry)

`brush-symmetry:10` (activate symmetry drawing assist with 10 points)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-symmetry:10)

`brush-symmetry:0` (deactivate symmetry drawing assist)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=brush-symmetry:0)

## brush-stylus-options

Activate brush stylus options.

Example: https://tatami.sumo.app/?commands=brush-stylus-options

# File

Commands for file handling.

## file-backup

Create backup.

`file-backup`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=file-backup)

## file-download

Download file. Optional parameter format. Default value jpg.

`file-download`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=file-download)

`file-download:png`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=file-download:png)

## file-export-as-pdf

Export file as PDF file.

Example: https://tatami.sumo.app/?commands=file-export-as-pdf

## file-export-project

Export project in LZMA format.

`file-export-project`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=file-export-project)

## file-new

Create new file. Required parameters width and height, separated with colon (:). Optional parameters bg and layer count.

`file-new:1920:1080`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=file-new:1920:1080)

`file-new:1920:1080:ff0000`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=file-new:1920:1080:ff0000)

`file-new:1920:1080:ffff00:5`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=file-new:1920:1080:ffff00:5)

## file-open-object

Open 3D object from url.

`file-open-object:url`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=file-open-object:url)

## file-open-pricing

Open pricing page. Affiliate reference is always sent with the request.

`file-open-pricing`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=file-open-pricing)

## file-open-url

Open image from url. Required parameter url.

`file-open-url:url`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=file-open-url:url)

## file-open-work

Open work. Required parameter work slug.

`file-open-work:work`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=file-open-work:work)

## file-open-work-page

Open work page. Required parameter work slug.

`file-open-work-page:slug`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=file-open-work-page:slug)

## file-restore

Restore latest backup.

`file-restore`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=file-restore)

## file-save-to-cloud

Save to cloud. Required parameters work name and status separated with colon (:).

`file-save-to-cloud:work:1`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=file-save-to-cloud:work:1)

# Fractal

Commands for fractal.

## fractal-generate

Generate fractal art.

Example: https://tatami.sumo.app/?commands=fractal-generate

## fractal-x

Generate fractal with x value.

Example: https://tatami.sumo.app/?commands=fractal-x:10

## fractal-y

Generate fractal with y value.

Example: https://tatami.sumo.app/?commands=fractal-y:10

## fractal-zoom

Generate fractal with zoom value.

Example: https://tatami.sumo.app/?commands=fractal-zoom:50

# Frame

Commands for frames.

## frames-add-frame

Add new frame.

Example: https://tatami.sumo.app/?commands=frames-add-frame

## frames-delete-frame

Delete frame.

Example: https://tatami.sumo.app/?commands=frames-delete-frame

## frames-duplicate-next

Duplicate frame.

Example: https://tatami.sumo.app/?commands=frames-duplicate-next

## frames-ghost-toggle

Toggle ghost frame.

Example: https://tatami.sumo.app/?commands=frames-ghost-toggle

## frames-goto

Go to selected frame.

Example: https://tatami.sumo.app/?commands=frames-goto:3

## frames-goto-next

Go to next frame.

Example: https://tatami.sumo.app/?commands=frames-goto-next

## frames-goto-previous

Go to previous frame.

Example: https://tatami.sumo.app/?commands=frames-goto-previous

## frames-play

Play frames.

Example: https://tatami.sumo.app/?commands=frames-play

# Gradient

Commands for gradient tool.

## gradient-randomize

Randomize gradient to random colors without changing the handle points.

`gradient-randomize`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=gradient-randomize)

## gradient-reverse

Reverse gradient.

`gradient-reverse`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=gradient-reverse)

# Image

Commands for the image.

## image-canvas

Change the canvas size. Required parameters width and height separated with colon (:).

`image-canvas:600:600`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=image-canvas:600:600)

## image-copy

Copy image.

`image-copy`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=image-copy)

## image-copy-selection

Copy selection from all layers as merged image.

`image-copy-selection`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=image-copy-selection)

## image-create-coloring-project

Create coloring project from the image. Optional value word.

`image-create-coloring-project`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=image-create-coloring-project)

`image-create-coloring-project:flower`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=image-create-coloring-project:flower)

## image-crop

Crop image.

`image-crop`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=image-crop)

## image-export

Export image.

`image-export`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=image-export)

## image-export-preview

Export 3D preview image.

`image-export-preview`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=image-export-preview)

## image-flatten

Flatten image.

`image-flatten`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=image-flatten)

## image-flip-horizontal

Flip image horizontal.

`image-flip-horizontal`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=image-flip-horizontal)

## image-flip-vertical

Flip image vertically.

`image-flip-vertical`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=image-flip-vertical)

## image-layer-from-selection

Create layer from selection.

`image-layer-from-selection`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=image-layer-from-selection)

## image-redo

Redo last step.

`image-redo`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=image-redo)

## image-reset

Reset image. Flatten all layers and set background to default.

`image-reset`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=image-reset)

## image-rotate-180

Rotate image 180 degrees.

`image-rotate-180`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=image-rotate-180)

## image-rotate-90

Rotate image 90 degrees clockwise.

`image-rotate-90`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=image-rotate-90)

## image-rotate-90-ccw

Rotate image 90 degrees counter clockwise.

`image-rotate-90-ccw`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=image-rotate-90-ccw)

## image-size

Set image size. Required parameters width and height separated with colon (:).

`image-size:600:400`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=image-size:600:400)

## image-undo

Undo last step.

`image-undo`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=image-undo)

# Layer

Commands for layers.

## layer-add

Add new layer.

`layer-add`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-add)

## layer-add-color

Show add color layer modal or add new color layer using hex color as parameter.

`layer-add-color`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-add-color)

`layer-add-color:ff0000`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-add-color:ff0000)

## layer-analyze-colors

Analyze layer colors and add them to used colors for the color picker.

`layer-analyze-colors`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-analyze-colors)

## layer-blending-mode

Set blending mode for the selected layer. Required parameter blending mode.

`layer-blending-mode`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-blending-mode)

## layer-brush-texture

Set layer as brush texture.

`layer-brush-texture`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-brush-texture)

## layer-brush-tip

Set selected layer as brush tip.

`layer-brush-tip`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-brush-tip)

## layer-center

Center layer to canvas. Do not resize.

`layer-center`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-center)

## layer-clear

Clear the layer. Optional parameter index. If not set the selected layer will be cleared.

`layer-clear` (clear the selected layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-clear)

`layer-clear:0` (clear the bottom layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-clear:0)

## layer-copy

Copy layer. Optional parameter index. If not set the selected layer will be copied.

`layer-copy` (copy the selected layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-copy)

`layer-copy:0` (copy the bottom layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-copy:0)

## layer-copy-selection

Copy layer content from selection. Optional parameter index. If not set the selected layer's content will be copied.

`layer-copy-selection` (copy the selection from selected layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-copy-selection)

`layer-copy-selection:0` (copy the selection from bottom layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-copy-selection:0)

## layer-crop-auto

Auto crop and center layer.

`layer-crop-auto`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-crop-auto)

## layer-cut

Cut layer. Optional parameter index. If not set the selected layer will be cut.

`layer-cut` (cut the selected layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-cut)

`layer-cut:0` (cut the bottom layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-cut:0)

## layer-delete

Delete layer. Optional parameter index. If not set the selected layer will be deleted.

`layer-delete` (delete the selected layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-delete)

`layer-delete:0` (delete the bottom layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-delete:0)

## layer-duplicate

Duplicate layer.

`layer-duplicate`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-duplicate)

## layer-export

Export layer. Optional parameter index. If not set the selected layer will be exported.

`layer-export` (export the selected layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-export)

`layer-export:0` (export the bottom layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-export:0)

## layer-export-all

Export all layers.

`layer-export-all`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-export-all)

## layer-flip-horizontal

Flip layer image horizontal.

`layer-flip-horizontal`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-flip-horizontal)

## layer-flip-vertical

Flip layer image vertical.

`layer-flip-vertical`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-flip-vertical)

## layer-generate

Generate layers based on layer data.

`layer-generate`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-generate)

## layer-hide

Hide layer. Optional parameter index. If not set the selected layer will be hided.

`layer-hide` (hide the selected layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-hide)

`layer-hide:0` (hide the bottom layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-hide:0)

## layer-import

Import image to layer from device.

`layer-import`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-import)

## layer-import-mask

Add layer mask from url. Required parameter url to png image to use as a mask.

`layer-import-mask:url`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-import-mask:https://inni.com/images/mask.png)

## layer-import-url

Import url to layer. Required parameter url.

`layer-import-url:https://cdn.sumo.app/images/icon.png`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-import-url:https://cdn.sumo.app/images/icon.png)

## layer-invert-colors

Invert colors for the selected layer.

`layer-invert-colors`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-invert-colors)

## layer-lock

Lock layer. Optional parameter index. If not set the selected layer will be locked.

`layer-lock` (lock the selected layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-lock)

`layer-lock:0` (lock the bottom layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-lock:0)

## layer-merge-down

Merge layer down.

`layer-merge-down`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-merge-down)

## layer-move

Move layer to new index.

`layer-move:0:2` (move layer from index 0 to index 2)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-move:0:2)

## layer-name

Update the name of the current layer.

`layer-name:test`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-name:test)

## layer-opacity

Update the opacity of the current layer.

`layer-opacity:0.5`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-opacity:0.5)

## layer-paste

Paste clipboard content to layer.

`layer-paste`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-paste)

## layer-rotate-180

Rotate layer 180 degrees.

`layer-rotate-180`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-rotate-180)

## layer-rotate-90

Rotate layer 90 degrees clockwise.

`layer-rotate-90`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-rotate-90)

## layer-rotate-90-ccw

Rotate layer 90 degrees counter clockwise.

`layer-rotate-90-ccw`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-rotate-90-ccw)

## layer-scale

Perform scale to layer. Required parameters width and height.

`layer-scale:width:height`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-scale:300:300)

## layer-scale-to-cover

Perform scale to cover for the layer. It will scale the layer to cover the canvas.

`layer-scale-to-cover`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-scale-to-cover)

## layer-scale-to-fit

Perform scale to fit for the layer. It will scale the layer to fit inside the canvas.

`layer-scale-to-fit`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-scale-to-fit)

## layer-select

Select layer. Optional parameter index. If not set the selected layer will be selected again.

`layer-select:0` (select bottom layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-select:0)

## layer-set-layer-as-page

Set layer as page.

`layer-set-layer-as-page`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-set-layer-as-page)

## layer-show

Show layer. Optional parameter index. If not set the selected layer will be visible.

`layer-show` (show the selected layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-show)

`layer-show:0` (show bottom layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-show:0)

## layer-toggle

Toggle visibility for the layer. Optional parameter index. If not set the selected layer will be toggled.

`layer-toggle` (toggle visibility for the selected layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-toggle)

`layer-toggle:0` (toggle visibility for the bottom layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-toggle:0)

## layer-toggle-lock

Toggle lock for the layer. Optional parameter index. If not set the selected layer will be toggled.

`layer-toggle-lock` (toggle lock for the selected layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-toggle-lock)

`layer-toggle-lock:0` (toggle lock for the bottom layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-toggle-lock:0)

## layer-transform

Move and scale layer. First two attributes x and y, then optional width and height.

Example: https://tatami.sumo.app/?commands=layer-transform:10:10:300:300

## layer-unlock

Unlock layer. Optional parameter index. If not set the selected layer will be unlocked.

`layer-unlock` (unlock the selected layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-unlock)

`layer-unlock:0` (unlock the bottom layer)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=layer-unlock:0)

# Lens

Commands for lenses.

## lens-burn

Burn selected lens to layer.

`lens-burn`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=lens-burn)

## lens-clarity

Open clarity lens.

`lens-clarity`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=lens-clarity)

## lens-clear

Clear lenses.

`lens-clear`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=lens-clear)

## lens-cmyk-halftone

Open cmyk halftone lens.

`lens-cmyk-halftone`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=lens-cmyk-halftone)

## lens-difference-of-gaussian

Open difference of gaussian lens.

`lens-difference-of-gaussian`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=lens-difference-of-gaussian)

## lens-directional-blur

Open directional blur lens.

`lens-directional-blur`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=lens-directional-blur)

## lens-displace

Open displace lens.

`lens-displace`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=lens-displace)

## lens-hexallate

Open hexallate lens.

`lens-hexallate`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=lens-hexallate)

## lens-kaleidoscope

Open kaleidoscope lens.

`lens-kaleidoscope`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=lens-kaleidoscope)

## lens-pixelate

Open pixelate lens.

`lens-pixelate`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=lens-pixelate)

## lens-spin-blur

Open spin blur lens.

`lens-spin-blur`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=lens-spin-blur)

# Modal

Commands for modals.

## modal-about

Show about modal.

`modal-about`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-about)

## modal-adjust-colors

Show adjust colors modal.

`modal-adjust-colors`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-adjust-colors)

## modal-ai-fix-face

Show AI fix face modal.

`ai-fix-face`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=ai-fix-face)

## modal-ai-images-browser

Show AI images browser.

`modal-ai-images-browser`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-ai-images-browser)

## modal-analyze-colors

Show analyze colors modal.

`modal-analyze-colors`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-analyze-colors)

## modal-assets-browser

Show assets browser.

Example: https://tatami.sumo.app/?commands=modal-assets-browser

## modal-brush-browser

Show brush browser.

Example: https://tatami.sumo.app/?commands=modal-brush-browser

## modal-brush-preset-save

Show save brush preset modal.

`modal-brush-preset-save`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-brush-preset-save)

## modal-brush-preset-delete

Show delete brush preset modal.

Example: https://tatami.sumo.app/?commands=modal-brush-preset-delete

## modal-canvas-size

Show canvas size modal. Optional parameters width and height.

`modal-canvas-size`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-canvas-size)

`modal-canvas-size:800:600`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-canvas-size:800:600)

## modal-close

Close modal.

Example: https://tatami.sumo.app/?commands=modal-close

## modal-close-color-adjustments

Close color adjustments.

Example: https://tatami.sumo.app/?commands=modal-close-color-adjustments

## modal-close-fractal

Close fractal modal.

Example: https://tatami.sumo.app/?commands=modal-close-fractal

## modal-close-lens-options

Close lens options.

Example: https://tatami.sumo.app/?commands=modal-close-lens-options

## modal-convert-to-coloring

Show convert to coloring modal.

`modal-convert-to-coloring`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-convert-to-coloring)

## modal-create-qrcode

Open create QR code modal.

Example: https://tatami.sumo.app/?commands=modal-create-qrcode

## modal-image-size

Show image size modal. Optional parameters width and height.

`modal-image-size`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-image-size)

`modal-image-size:800:600`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-image-size:800:600)

## modal-import-coloring

Show import coloring modal.

`modal-import-coloring`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-import-coloring)

## modal-import-mask

Show import mask file system modal. 

`modal-import-mask`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-import-mask)

## modal-import-object

Show import object modal.

`modal-import-object`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-import-object)

## modal-install

Show install modal.

`modal-install`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-install)

## modal-lenses

Show lenses modal. Optional parameter selected lens. 

`modal-lenses`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-lenses)

`modal-lenses:pixelate`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-lenses:pixelate)

## modal-login

Show login modal.

`modal-login`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-login)

## modal-mandala-browser

Open mandala browser.

Example: https://tatami.sumo.app/?commands=modal-mandala-browser

## modal-new

Show new image modal. Optional parameters width and height or width, height and color.

`modal-new`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-new)

`modal-new:1920:1080`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-new:1920:1080)

`modal-new:300:300:ff0000`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-new:300:300:ff0000)

## modal-new-coloring

Show new coloring modal.

`modal-new-coloring`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-new-coloring)

## modal-new-fractal

Open fractal modal.

Example: https://tatami.sumo.app/?commands=modal-new-fractal

## modal-object-browser

Show object browser.

`modal-object-browser`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-object-browser)

## modal-open-from-cloud

Show open from cloud modal.

`modal-open-from-cloud`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-open-from-cloud)

## modal-open-from-device

Show open from device modal.

`modal-open-from-device`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-open-from-device)

## modal-open-from-url

Show open from url modal.

`modal-open-from-url`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-open-from-url)

## modal-photo

Show photo modal.

Example: https://tatami.sumo.app/?commands=modal-photo

## modal-rating

Show rating modal.

Example: https://tatami.sumo.app/?commands=modal-rating

## modal-save-asset

Show save asset modal.

Example: https://tatami.sumo.app/?commands=modal-save-asset

## modal-save-to-cloud

Show save to cloud modal.

`modal-save-to-cloud`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-save-to-cloud)

## modal-save-to-device

Show save to device modal.

`modal-save-to-device`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-save-to-device)

## modal-share

Show share modal.

`modal-share`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-share)

## modal-text-browser

Show text browser.

Example: https://tatami.sumo.app/?commands=modal-text-browser

## modal-toggle-script

Toggle script modal.

Example: https://tatami.sumo.app/?commands=modal-toggle-script

## modal-two-factor-auth

Show two factor auth modal.

`modal-two-factor-auth`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=modal-two-factor-auth)

## modal-welcome

Show welcome modal.

Example: https://tatami.sumo.app/?commands=modal-welcome

## modal-work-info

Show work info modal.

Example: https://tatami.sumo.app/?commands=modal-work-info

# Object

Commands for 3D objects.

## object-mesh

Update object mesh. Requires new mesh data as JSON object.

`object-mesh:{ "object1": { "parameter":value }, "object2": {} }`
[dev](https://custom.dev.sumo.app/?mode=dev&obj=zippo5&commands=object-mesh:{})

# Panel

Commands for panels.

## panel-add

Select add panel.

Example: https://tatami.sumo.app/?commands=panel-add

## panel-close

Close panels or individual panel.

`panel-close` (close all panels)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=panel-close)

`panel-close:layers` (close only layers panel)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=panel-close:layers)

## panel-info

Select info panel.

`panel-info`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=panel-info)

## panel-layers

Select layers panel.

`panel-layers`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=panel-layers)

## panel-user

Select user panel.

`panel-user`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=panel-user)

# Pointer

Commands for pointer events.

## pointer-end

End pointer.

Example: https://tatami.sumo.app/?commands=pointer-end

## pointer-move

Move pointer.

Example: https://tatami.sumo.app/?commands=pointer-move

## pointer-start

Start pointer.

Example: https://tatami.sumo.app/?commands=pointer-start

# Select

Commands for select tool and selecting objects.

## select-all

Select all pixels.

`select-all`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=select-all)

## select-alpha

Select transparent pixels from the layer.

`select-alpha`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=select-alpha)

## select-area

Select rectangle area. Requires 4 parameters (top, right, bottom, left) separated with colon (:).

`select-area:100:300:300:100` (selects 200x200 pixels from x:100 and y:100)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=select-area:100:300:300:100)

## select-create-mask

Create mask from selection.

Example: https://tatami.sumo.app/?commands=select-create-mask

## select-deselect

Remove selection if selection exists.

`select-deselect`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=select-deselect)

## select-duplicate

Duplicate selected area from selected layer.

`select-duplicate`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=select-duplicate)

## select-erase

Clear selected area.

`select-erase`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=select-erase)

## select-invert

Select invert pixels.

`select-invert`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=select-invert)

## select-magic-fill

Perform select magic fill action.

`select-magic-fill`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=select-magic-fill)

# Shape

Commands for shapes.

## shape-add

Add new shape. Optional 8 parameters (shape:stroke:x:y:w:h:color:strokecolor).

Example: https://tatami.sumo.app/?commands=shape-add:circle:0:10:10:300:300:ff0000

## shape-bring-to-front

Bring shape to front.

`shape-bring-to-front`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=shape-bring-to-front)

## shape-corner-roundness

Change shape corner roundness.

Example: https://tatami.sumo.app/?commands=shape-corner-roundness:10

## shape-delete

Delete selected shape. Optional parameter shape id.

`shape-delete`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=shape-delete)

`shape-delete:1` (delete shape with id 1)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=shape-delete:1)

## shape-gradient-fill-color1

Change shape gradient fill (color 1).

Example: https://tatami.sumo.app/?commands=shape-gradient-fill-color1:ff0000

## shape-gradient-fill-color2

Change shape gradient fill (color 2).

Example: https://tatami.sumo.app/?commands=shape-gradient-fill-color2:ff0000

## shape-gradient-fill

Change shape gradient fill.

Example: https://tatami.sumo.app/?commands=shape-gradient-fill:value

## shape-gradient-fill-startx

Change shape gradient fill start x position.

Example: https://tatami.sumo.app/?commands=shape-gradient-fill-startx:10

## shape-gradient-fill-endx

Change shape gradient fill end x position.

Example: https://tatami.sumo.app/?commands=shape-gradient-fill-endx:100

## shape-gradient-fill-starty

Change shape gradient fill start y position.

Example: https://tatami.sumo.app/?commands=shape-gradient-fill-starty:10

## shape-gradient-fill-endy

Change shape gradient fill end y position.

Example: https://tatami.sumo.app/?commands=shape-gradient-fill-endy:100

## shape-peak-radius1

Change shape peak radius 1.

Example: https://tatami.sumo.app/?commands=shape-peak-radius1:100

## shape-peak-radius2

Change shape peak radius 2.

Example: https://tatami.sumo.app/?commands=shape-peak-radius2:200

## shape-peak-roundness

Change shape peak roundness.

Example: https://tatami.sumo.app/?commands=shape-peak-roundness:20

## shape-peaks

Change shape peaks.

Example: https://tatami.sumo.app/?commands=shape-peaks:5

## shape-points

Change shape points.

Example: https://tatami.sumo.app/?commands=shape-points:10

## shape-send-to-back

Send shape to back.

`shape-send-to-back`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=shape-send-to-back)

## shape-set-fill-color

Set fill color for the shape.

Example: https://tatami.sumo.app/?commands=shape-set-fill-color:ffff00

## shape-set-outline-color

Set outline color for the shape.

Example: https://tatami.sumo.app/?commands=shape-set-outline-color:ff0000

## shape-stroke-width

Set stroke width for the shape.

Example: https://tatami.sumo.app/?commands=shape-stroke-width:10

# Text

Commands for texts.

## text-add

Add new text element. Optional value for the selected text string.

`text-add`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=text-add)

`text-add:test` (add text "test")
[dev](https://custom.dev.sumo.app/?mode=dev&commands=text-add:test)

## text-align-bottom

Align text to bottom of the text box.

`text-align-bottom`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=text-align-bottom)

## text-align-center

Align text to center of the text box.

`text-align-center`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=text-align-center)

## text-align-left

Align text to left of the text box.

`text-align-left`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=text-align-left)

## text-align-middle

Align text to middle of the text box.

`text-align-middle`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=text-align-middle)

## text-align-right

Align text to right of the text box.

`text-align-right`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=text-align-right)

## text-align-top

Align text to top of the text box.

`text-align-top`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=text-align-top)

## text-set

Set text. First parameter is text id and second is new value.

Example: https://tatami.sumo.app/?commands=text-set:id:value

## text-set-color

Set text color.

Example: https://tatami.sumo.app/?commands=text-set-color:ff0000

## text-shadow-x

Set text shadow x distance.

Example: https://tatami.sumo.app/?commands=text-shadow-x:2

## text-shadow-y

Set text shadow y distance.

Example: https://tatami.sumo.app/?commands=text-shadow-y:2

## text-shadow-blur

Set text shadow blur.

Example: https://tatami.sumo.app/?commands=text-shadow-blur:2

## text-shadow-strength

Set text shadow strength.

Example: https://tatami.sumo.app/?commands=text-shadow-strength:2

## text-shadow-color

Set text shadow color.

Example: https://tatami.sumo.app/?commands=text-shadow-color:ff0000

## text-size

Set text size.

Example: https://tatami.sumo.app/?commands=text-size:24

## text-tool

Set text tool and add text. See text-add for optional parameters.

Example: https://tatami.sumo.app/?commands=text-tool:Text

# Tool

Commands for tools.

## tool-adjustmentbrush

Select adjustmentbrush tool. Optional value mode. Possible values "pro" or "none".

`tool-adjustmentbrush`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-adjustmentbrush)

`tool-adjustmentbrush:pro` (open with pro tools)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-adjustmentbrush:pro)

`tool-adjustmentbrush:none` (open without quick actions)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-adjustmentbrush:none)

## tool-ai

Select ai tool. Optional value mode. Possible values "pro" or "none".

`tool-ai`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-ai)

`tool-ai:pro` (open with pro tools)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-ai:pro)

`tool-ai:none` (open without quick actions)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-ai:none)

## tool-brush

Select brush tool. Optional value mode. Possible values "pro" or "none".

`tool-brush`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-brush)

`tool-brush:pro` (open with pro tools)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-brush:pro)

`tool-brush:none` (open without quick actions)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-brush:none)

## tool-circle

Select shape tool with circle mode. Optional value mode. Possible values "pro" or "none".

`tool-circle`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-circle)

`tool-circle:pro` (open with pro tools)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-circle:pro)

`tool-circle:none` (open without quick actions)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-circle:none)

## tool-color

Choose select tool with color mode. Optional value mode. Possible values "pro" or "none".

`tool-color`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-color)

`tool-color:pro` (open with pro tools)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-color:pro)

`tool-color:none` (open without quick actions)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-color:none)

## tool-color-threshold

Set color threshold.

Example: https://tatami.sumo.app/?commands=tool-color-threshold:10

## tool-color-softness

Set color softness.

Example: https://tatami.sumo.app/?commands=tool-color-softness:10

## tool-crop

Select crop tool. Optional value mode. Possible values "pro" or "none".

`tool-crop`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-crop)

`tool-crop:pro` (open with pro tools)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-crop:pro)

`tool-crop:none` (open without quick actions)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-crop:none)

## tool-dashedline

Select dashed line tool. Optional value mode. Possible values "pro" or "none".

`tool-dashedline`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-dashedline)

`tool-dashedline:pro` (open with pro tools)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-dashedline:pro)

`tool-dashedline:none` (open without quick actions)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-dashedline:none)

## tool-ellipsoid

Choose select tool with ellipsoid mode. Optional value mode. Possible values "pro" or "none".

`tool-ellipsoid`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-ellipsoid)

`tool-ellipsoid:pro` (open with pro tools)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-lasellipsoidso:pro)

`tool-ellipsoid:none` (open without quick actions)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-ellipsoid:none)

## tool-eraser

Select eraser tool. Optional value mode. Possible values "pro" or "none".

`tool-eraser`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-eraser)

`tool-eraser:pro` (open with pro tools)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-eraser:pro)

`tool-eraser:none` (open without quick actions)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-eraser:none)

## tool-eyedropper

Select eyedropper tool. Optional value mode. Possible values "pro" or "none".

`tool-eyedropper`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-eyedropper)

`tool-eyedropper:pro` (open with pro tools)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-eyedropper:pro)

`tool-eyedropper:none` (open without quick actions)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-eyedropper:none)

## tool-gingerbread

Choose gingerbread tool.

Example: https://tatami.sumo.app/?commands=tool-gingerbread

## tool-gradient

Select gradient tool. Optional value mode. Possible values "pro" or "none".

`tool-gradient`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-gradient)

`tool-gradient:pro` (open with pro tools)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-gradient:pro)

`tool-gradient:none` (open without quick actions)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-gradient:none)

## tool-gradient-hue

Set gradient hue.

Example: https://tatami.sumo.app/?commands=tool-gradient-hue:10

## tool-gradient-saturation

Set gradient saturation.

Example: https://tatami.sumo.app/?commands=tool-gradient-saturation:10

## tool-gradient-light

Set gradient light.

Example: https://tatami.sumo.app/?commands=tool-gradient-light:10

## tool-lasso

Choose select tool with lasso mode. Optional value mode. Possible values "pro" or "none".

`tool-lasso`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-lasso)

`tool-lasso:pro` (open with pro tools)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-lasso:pro)

`tool-lasso:none` (open without quick actions)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-lasso:none)

## tool-move

Select move tool. Optional value mode. Possible values "pro" or "none".

`tool-move`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-move)

`tool-move:pro` (open with pro tools)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-move:pro)

`tool-move:none` (open without quick actions)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-move:none)

## tool-paintbucket

Select paint bucket tool. Optional value mode. Possible values "pro" or "none".

`tool-paintbucket`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-paintbucket)

`tool-paintbucket:pro` (open with pro tools)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-paintbucket:pro)

`tool-paintbucket:none` (open without quick actions)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-paintbucket:none)

## tool-polygon

Select shape tool with polygon mode. Optional value mode. Possible values "pro" or "none".

`tool-polygon`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-polygon)

`tool-polygon:pro` (open with pro tools)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-polygon:pro)

`tool-polygon:none` (open without quick actions)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-polygon:none)

## tool-polygonlasso

Choose select tool with polygon lasso mode.

Example: https://tatami.sumo.app/?commands=tool-polygonlasso

## tool-rectangle

Select shape tool with rectangle mode. Optional value mode. Possible values "pro" or "none".

`tool-rectangle`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-rectangle)

`tool-rectangle:pro` (open with pro tools)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-rectangle:pro)

`tool-rectangle:none` (open without quick actions)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-rectangle:none)

## tool-secondary

Open secondary tool (if exists). Optional value mode. Possible values "pro" or "none"

`tool-secondary`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-secondary)

`tool-secondary:pro` (open with pro tools)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-secondary:pro)

`tool-secondary:none` (open without quick actions)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-secondary:none)

## tool-select

Choose select tool. Optional value mode. Possible values "pro" or "none".

`tool-select`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-select)

`tool-select:pro` (open with pro tools)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-select:pro)

`tool-select:none` (open without quick actions)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-select:none)

## tool-smudge

Select smudge tool. Optional value mode. Possible values "pro" or "none".

`tool-smudge`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-smudge)

`tool-smudge:pro` (open with pro tools)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-smudge:pro)

`tool-smudge:none` (open without quick actions)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-smudge:none)

## tool-star

Select shape tool with star mode. Optional value mode. Possible values "pro" or "none".

`tool-star`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-star)

`tool-star:pro` (open with pro tools)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-star:pro)

`tool-star:none` (open without quick actions)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-star:none)

## tool-text

Select text tool. Optional value mode. Possible values "pro" or "none".

`tool-text`
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-text)

`tool-text:pro` (open with pro tools)
[dev](https://custom.dev.sumo.app/?mode=dev&commands=tool-text:pro)

# Tunes

## tunes-play

Play tunes song.

Example: https://tatami.sumo.app/?commands=tunes-play

## tunes-stop

Stop tunes song.

Example: https://tatami.sumo.app/?commands=tunes-stop

## tunes-tempo

Change song tempo.

Example: https://tatami.sumo.app/?commands=tunes-tempo:200

## tunes-volume

Change song volume.

Example: https://tatami.sumo.app/?commands=tunes-volume:50

# View

Commands for view.

## view-frames

View frames.

Example: https://tatami.sumo.app/?commands=view-frames

## view-recorder

View recorder.

Example: https://tatami.sumo.app/?commands=view-recorder

# Vignette

Commands for vignette.

## vignette-exposure

Change vignette exposure.

Example: https://tatami.sumo.app/?commands=vignette-exposure:50

## vignette-hardness

Change vignette hardness.

Example: https://tatami.sumo.app/?commands=vignette-hardness:50

## vignette-opacity

Change vignette opacity.

Example: https://tatami.sumo.app/?commands=vignette-opacity:50

## vignette-position

Change vignette position.

Example: https://tatami.sumo.app/?commands=vignette-position:50

## vignette-radius

Change vignette radius.

Example: https://tatami.sumo.app/?commands=vignette-radius:50
