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

## Adjustment

Messages for adjustments.

```javascript
{
  'adjustment-b': { value:float }, // yellow-blue value changed - possible values from -1 to 1
  'adjustment-brightness': { value:float }, // brightness value changed - possible values from -1 to 1
  'adjustment-contrast': { value:float }, // contrast value changed - possible values from -1 to 1
  'adjustment-exposure': { value:float }, // exposure value changed - possible values from -1 to 1
  'adjustment-g': { value:float }, // magenta-green value changed - possible values from -1 to 1
  'adjustment-hue': { value:float }, // hue value changed - possible values from -1 to 1
  'adjustment-r': { value:float }, // cyan-red value changed - possible values from -1 to 1
  'adjustment-saturation': { value:float }, // saturation value changed - possible values from -1 to 1
  'adjustment-temperature': { value:float }, // temperature value changed - possible values from -1 to 1
  'adjustment-tint': { value:float }, // tint value changed - possible values from -1 to 1
  'adjustment-vibrance': { value:float } // vibrance value changed - possible values from -1 to 1
}
```

## AI

Messages for AI.

```javascript
{
  'ai-create': { prompt:text }, // create mode selected - returning prompt value
  'ai-fix-face': {}, // AI fix face command applied
  'ai-generate': { mode:text }, // AI generate button pressed
  'ai-instruct': { prompt:text }, // AI instruct mode changed
  'ai-prompt': { prompt:text }, // AI prompt was changed via command
  'ai-prompt-negative': { prompt:text }, // AI negative prompt was changed via command
  'ai-prompt-randomize': {}, // AI prompt was randomised
  'ai-reimagine': { prompt:text }, // // AI reimagine mode changed
  'ai-remove-background': {}, // AI remove background command was performed
  'ai-scale-and-enhance': {}, // AI scale and enhance command was performed
  'ai-scale-up': {} // AI scale up command was performed
}
```

## API

Messages for API.

```javascript
{
  'api-data': { apiObject }, // API saving was competed
  'api-save': {} // API saving was initiated via command
}
```

## App

Messages for app.

```javascript
{
  'app-alert': { message:text }, // alert notification was created
  'app-install': {}, // link for app install was clicked from the modal
  'app-language': {}, // 
  'app-login': {}, // 
  'app-login-2fa': {}, // 
  'app-logout': {}, // 
  'app-message': {}, // 
  'app-notification-all': {}, // 
  'app-notification-see': {}, // 
  'app-ready': {}, // 
  'app-reset': {}, // 
  'app-reset-user-data': {}, // 
  'app-robot': {}, // 
  'app-shortcut': {}, // 
  'app-start': {}, // 
  'app-style': {}, // 
  'app-user': {}, // 
  'app-view-toggle': {}, // 
  'app-work': {}, // 
  'app-work-name': {}, // 
  'app-work-status': {}, // 
  'app-work-delete': {} // 
}
```

## Brush

Messages for brush.

```javascript
{
  'brush-angle-random': {}, // 
  'brush-color': {}, // 
  'brush-color-random': {}, // 
  'brush-color-shortcut': {}, // 
  'brush-drawing-assist': {}, // 
  'brush-dynamics': {}, // 
  'brush-dynamics-scale': {}, // 
  'brush-fade-in': {}, // 
  'brush-fade-out': {}, // 
  'brush-gravity': {}, // 
  'brush-hue': {}, // 
  'brush-ink-fade': {}, // 
  'brush-jitter': {}, // 
  'brush-light': {}, // 
  'brush-livestroke': {}, // 
  'brush-load': {}, // 
  'brush-opacity': {}, // 
  'brush-perspective': {}, // 
  'brush-preset': {}, // 
  'brush-preset-delete': {}, // 
  'brush-preset-save': {}, // 
  'brush-pressure': {}, // 
  'brush-rotate': {}, // 
  'brush-saturation': {}, // 
  'brush-save-color-swa': {}, // 
  'brush-scale-random': {}, // 
  'brush-set-color': {}, // 
  'brush-size': {}, // 
  'brush-spacing': {}, // 
  'brush-spinner': {}, // 
  'brush-symmetry': {} // 
}
```

## Canvas

Messages for canvas.

```javascript
{
  'canvas-click': {}, // 
  'canvas-drop-image': {}, // 
  'canvas-drop-pdf': {}, // 
  'canvas-drop-zip': {}, // 
  'canvas-new': {} // 
}
```

## File

Messages for file.

```javascript
{
  'file-analyze-colors': {}, // 
  'file-analyze-colors-from-layer': {}, // 
  'file-backup': {}, // 
  'file-backup-schedule': {}, // 
  'file-download': {}, // 
  'file-export-project': {}, // 
  'file-import-coloring': {}, // 
  'file-import-object': {}, // 
  'file-import-image': {}, // 
  'file-import-pdf': {}, // 
  'file-import-sumo': {}, // 
  'file-load': {}, // 
  'file-new': {}, // 
  'file-open-from-cloud': {}, // 
  'file-open-from-device': {}, // 
  'file-open-object': {}, // 
  'file-open-pricing': {}, // 
  'file-open-url': {}, // 
  'file-open-work': {}, // 
  'file-open-work-page': {}, // 
  'file-restore': {}, // 
  'file-save-to-cloud': {} // 
}
```

## Gradient

Messages for gradient.

```javascript
{
  'gradient-randomize': {}, // 
  'gradient-reverse': {} // 
```

## Image

Messages for image.

```javascript
{
  'image-canvas': {}, // 
  'image-convert-to-coloring': {}, // 
  'image-copy': {}, // 
  'image-copy-selection': {}, // 
  'image-create-coloring-project': {}, // 
  'image-crop': {}, // 
  'image-crop-auto': {}, // 
  'image-export': {}, // 
  'image-export-preview': {}, // 
  'image-flatten': {}, // 
  'image-flip-horizontal': {}, // 
  'image-flip-vertical': {}, // 
  'image-layer-from-selection': {}, // 
  'image-redo': {}, // 
  'image-reset': {}, // 
  'image-rotate-180': {}, // 
  'image-rotate-90': {}, // 
  'image-rotate-90-ccw': {}, // 
  'image-size': {}, // 
  'image-undo': {} // 
}
```

## Layer

Messages for layer.

```javascript
{
  'layer-add': {}, // new layer was added
  'layer-add-color': { color:hex }, // new color layer was added
  'layer-analyze-colors': {}, // colors was analysed from the layer
  'layer-blending-mode': { mode:text }, // blending mode for layer was changed
  'layer-brush-texture': {}, // layer was converted into texture brush
  'layer-brush-tip': {}, // layer was converted into brush tip
  'layer-center': {}, // layer was centered
  'layer-clear': {}, // layer content was cleared
  'layer-copy': {}, // layer content was copied
  'layer-copy-selection': {}, // selection was copied from the layer
  'layer-cut': {}, // layer content was cut
  'layer-delete': {}, // layer was deleted
  'layer-duplicate': {}, // layer was duplicated
  'layer-export': {}, // layer was exported
  'layer-export-all': {}, // all layers were exported
  'layer-flip-horizontal': {}, // layer was flipped horizontal
  'layer-flip-vertical': {}, // layer was flipped vertical
  'layer-generate': {}, // layer list was generated
  'layer-hide': { id:int, index:int }, // layer was hided
  'layer-import': {}, // image import for layer was initiated
  'layer-import-mask': {}, // mask was imported to layer
  'layer-import-url': { url:text }, // image was imported from url to layer 
  'layer-invert-colors': {}, // layer colors were inverted
  'layer-lock': { layers: layersObject }, // layer was locked
  'layer-merge-down': {}, // layer was merged down
  'layer-name': {}, // layer name was changed
  'layer-move': {}, // layer was moved via commands
  'layer-paste': {}, // clipboard was pasted to layer
  'layer-rotate-180': {}, // layer was rotated 180 degrees
  'layer-rotate-90': {}, // layer was rotated 90 degrees clockwise
  'layer-rotate-90-ccw': {}, // layer was rotated 90 degrees counter clockwise
  'layer-scale-to-cover': {}, // layer was scaled to cover the canvas
  'layer-scale-to-fit': {}, // layer was scaled to fit inside the canvas
  'layer-select': { id:int, layers:layersObject }, // layer was selected
  'layer-show': { id:int, index:int }, // layer was made visible
  'layer-toggle': {}, // layer was toggled (show/hide) via command
  'layer-toggle-lock': {}, // layer was toggled (lock) via command
  'layer-unlock': {} // layer was unlocked via command
}
```

## Lens

Messages for lens.

```javascript
{
  'lens-burn': {}, // lenses was burnt to layer
  'lens-clarity': {}, // clarity lens was activated
  'lens-clear': {}, // clear lens was activated
  'lens-cmyk-halftone': {}, // cmyk halftone lens was activated
  'lens-difference-of-gaussian': {}, // difference of gaussian lens was activated
  'lens-directional-blur': {}, // directional blur lens was activated
  'lens-displace': {}, // displace lens was activated
  'lens-hexallate': {}, // hexallate lens was activated
  'lens-kaleidoscope': {}, // kaleidoscope lens was activated
  'lens-pixelate': {}, // pixelate lens was activated
  'lens-spin-blur': {} // spin blur lens was activated
  'lens-update': { lensObject } // lens was modified
}
```

## Modal

Messages for modal.

```javascript
{
  'modal-about': {}, // about modal was opened
  'modal-adjust-colors': {}, // adjust colors modal was opened
  'modal-ai-fix-face': {}, // AI fix face modal was opened
  'modal-ai-images-browser': {}, // AI images browser modal was opened
  'modal-analyze-colors': {}, // analyze colors modal was opened
  'modal-canvas-size': {}, // canvas size modal was opened
  'modal-convert-to-coloring': {}, // convert to coloring modal was opened
  'modal-image-size': {}, // install image size was opened
  'modal-import-coloring': {}, // import coloring modal was opened
  'modal-import-mask': {}, // import mask modal was opened
  'modal-import-object': {}, // import object modal was opened
  'modal-install': {}, // install modal was opened
  'modal-lenses': {}, // lenses modal was opened
  'modal-login': {}, // login modal was opened
  'modal-new': {}, // new modal was opened
  'modal-new-coloring': {}, // new coloring modal was opened
  'modal-object-browser': {}, // object browser modal was opened
  'modal-open-from-cloud': {}, // open from cloud modal was opened
  'modal-open-from-device': {}, // open from device modal was opened
  'modal-open-from-url': {}, // open from url modal was opened
  'modal-photo': {}, // photo modal was opened
  'modal-save-to-cloud': {}, // save to cloud modal was opened
  'modal-save-to-device': {}, // save to device modal was opened
  'modal-share': {}, // share modal was opened
  'modal-two-factor-auth': {} // two factor auth modal was opened
}
```

## Object

Messages for object.

```javascript
{
  'object-mesh': {}, // mesh was updated via command
  'object-ready': {} // object was loaded and generated
}
```

## Panel

Messages for panel.

```javascript
{
  'panel-close': { panel:'' }, // panel was closed via command
  'panel-info': { visible:boolean }, // info panel was opened or closed
  'panel-layers': { visible:boolean }, // layer panel was opened or closed
  'panel-user': { visible:boolean } // user panel was opened or closed
}
```

## Select

Messages for select.

```javascript
{
  'select-all': {}, // all pixels was selected
  'select-alpha': {}, // all transparent pixels was selected
  'select-area': areaObject, // selection was made
  'select-deselect': {}, // selection was deselected
  'select-duplicate': {}, // content inside selection was duplicated
  'select-erase': {}, // content inside selection was deleted
  'select-invert': {}, // selection was inverted
  'select-magic-fill': {}, // magic fill was performed for selection
  'select-mode-color': {}, // tool changed to select, and mode to color
  'select-mode-ellipsoid': {}, // tool changed to select, and mode to ellipsoid
  'select-mode-lasso': {}, // tool changed to select, and mode to lasso
  'select-mode-polygon': {}, // tool changed to select, and mode to polygon
  'select-mode-rectangle': {} // tool changed to select, and mode to rectangle
}
```

## Shape

Messages from shapes.

```javascript
{
  'shape-bring-to-front': {}, // shape was brought to front
  'shape-delete': {}, // shape or form was deleted
  'shape-send-to-back': {} // shape was sent to back
}
```

## Text

Messages for text.

```javascript
{
  'text-add': textObject, // new text was added - see Objects section from the bottom
  'text-align-bottom': {}, // text was aligned to bottom of the text box
  'text-align-center': {}, // text was aligned to center of the text box
  'text-align-left': {}, // text was aligned to left of the text box
  'text-align-middle': {}, // text was aligned to middle of the text box
  'text-align-right': {}, // text was aligned to right of the text box
  'text-align-top': {} // text was aligned to top of the text box
}
```

## Tool

Messages for tool.

```javascript
{
  'tool-adjustmentbrush': { mode:'' }, // tool changed to adjustment brush - possible values '' or 'pro'
  'tool-ai': { mode:'' }, // tool changed to ai - possible values '' or 'pro'
  'tool-brush': { mode:'' }, // tool changed to brush - possible values '' or 'pro'
  'tool-circle': { mode:'' }, // shape tool changed to circle mode - possible values '' or 'pro'
  'tool-color': { mode:'' }, // select tool changed to color mode - possible values '' or 'pro'
  'tool-crop': { mode:'' }, // tool changed to crop - possible values '' or 'pro'
  'tool-dashedline': { mode:'' }, // tool changed to dashed line - possible values '' or 'pro'
  'tool-ellipsoid': { mode:'' }, // select tool changed to ellipsoid mode - possible values '' or 'pro'
  'tool-eraser': { mode:'' }, // tool changed to eraser - possible values '' or 'pro'
  'tool-eyedropper': { mode:'' }, // tool changed to eye dropper - possible values '' or 'pro'
  'tool-gradient': { mode:'' }, // tool changed to gradient - possible values '' or 'pro'
  'tool-lasso': { mode:'' }, // select tool changed to lasso mode - possible values '' or 'pro'
  'tool-move': { mode:'' }, // tool changed to move - possible values '' or 'pro'
  'tool-paintbucket': { mode:'' }, // tool changed to paint bucket - possible values '' or 'pro'
  'tool-polygon': { mode:'' }, // shape tool changed to polygon mode - possible values '' or 'pro'
  'tool-rectangle': { mode:'' }, // shape tool changed to rectangle mode - possible values '' or 'pro'
  'tool-secondary': { mode:'' }, // selected tool changed to secondary tool - possible values '' or 'pro'
  'tool-select': { mode:'' }, // tool changed to select - possible values '' or 'pro'
  'tool-smudge': { mode:'' }, // tool changed to smudge - possible values '' or 'pro'
  'tool-star': { mode:'' }, // shape tool changed to star mode - possible values '' or 'pro'
  'tool-text': { mode:'' } // tool changed to text - possible values '' or 'pro'
}
```

# Objects

Examples of objects returned by some messages.

## apiObject

Example of the API object when saving the default image:

```javascript
{
    "bg": "#ffffff",
    "blend": "normal",
    "color": "",
    "height": 1080,
    "mask": "",
    "maskmode": 0,
    "name": "Untitled",
    "obj": "",
    "opt": "",
    "target": "parent",
    "width": 1080,
    "image": "data:image/png;base64,..."
}
```

## areaObject

Example of the default area object, when a user creates a selection:

```javascript
{
    "width": 512,
    "height": 512,
    "top": 256,
    "right": 256,
    "bottom": 256,
    "left": 256
}
```

## layersObject

Example of layers object with only one layer:

```javascript
[
    {
        "active": false,
        "deleted": false,
        "height": 1080,
        "id": 1,
        "locked": false,
        "matrix": [
            1080,
            0,
            0,
            1080,
            0,
            0
        ],
        "mode": "normal",
        "name": "Layer 1",
        "opacity": 1,
        "transformed": false,
        "transformed_angle": 0,
        "transformed_height": 1080,
        "transformed_width": 1080,
        "type": "raster",
        "visible": true,
        "width": 1080
    }
]
```

## lensObject

Example data when lens is modified:

```javascript
{
    "lens": "directional-blur",
    "control": "$blurAmount",
    "data": {
        "$blurAmount": 36,
        "$blurDirection": [
            1,
            1
        ],
        "$mainInput": "user_sampler"
    }
}
```

## textObject

Example of the default text object, when a user clicks on canvas:

```javascript
{
    "form": "text",
    "auto_size": false,
    "fill_color": [
        0.25098039215686274,
        0.25098039215686274,
        0.25098039215686274,
        1
    ],
    "stroke_color": [
        0,
        0,
        0,
        1
    ],
    "pos_x": 671.6776733398438,
    "pos_y": 194.43267822265625,
    "width": 256,
    "height": 128,
    "params": {
        "align_horizontal": "center",
        "align_vertical": "middle",
        "font_face": "tatami/fonts/default",
        "letter_spacing": 0,
        "line_height": 1,
        "shadow": {
            "blur_amount": 0,
            "color": [
                0,
                0,
                0,
                0
            ],
            "enabled": false,
            "offset": [
                0.25,
                0.25
            ],
            "strength": 0
        },
        "size": 64,
        "text": "Text"
    }
}
```