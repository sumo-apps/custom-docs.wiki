# Introduction

Query parameters allow you to initialize the application with your own settings. You can change how the app looks, which tools are available, what are the default values, change the image parameters and much more.

Using query parameters is very easy. You will just add the options for the url using question mark (?) and following the parameters and values you want to use separated with equal sign (=). You can combine different parameters, separating them with ampersand symbol (&).

If you want to open the default tool with HD sized (1920x1080 pixels) image with a transparent background, use width height and bg parameters.

Example: https://custom.sumo.app/?width=1920&height=1080&bg=00000000

Example: https://tatami.sumo.app/?width=1920&height=1080&bg=00000000

![Using query parameters](https://cdn.sumo.app/images/custom/query-parameters.png)

# Parameters

## app

The easiest way to get started is to create your own Sumo app and use our wysiwyg (what you see is what you get) editor to pick the parameters. You can create as many Sumo apps you want and you will get an unique id for all the apps.

Then, just use your app id to load all the query parameters and other settings directly from the cloud.

Example: https://custom.sumo.app/?app=kuusamo

Example: https://tatami.sumo.app/?app=kuusamo

## assist

Default drawing assists to be on at start separated with semicolon (;).

Possible values: spinner, gravity, symmetry, perspective and livestroke.

Example: https://custom.sumo.app/?assist=spinner;gravity

Example: https://tatami.sumo.app/?assist=spinner;gravity

## backup

Application takes a backup after 3 seconds when there are no actions from the user.

Backup defaults to true, so you can disable it by setting it to false.

Example: https://custom.sumo.app/?mode=dev&backup=false

Example: https://tatami.sumo.app/?mode=dev&backup=false

## beta

Use beta=true for accessing all the latest features that are available for testing.

Don’t use beta=true for production, we might test new features that are not tested properly.

[Contact us](mailto:partners@sumo.app) for new feature ideas. 

Example: https://custom.sumo.app/?mode=dev&beta=true

Example: https://tatami.sumo.app/?mode=dev&beta=true

## bg

Background color of the image. Hex value without hash (#).

Supports 8-digit RRGGBBAA values with alpha transparency.

Example: https://custom.sumo.app/?mode=dev&bg=FF3333AA

Example: https://tatami.sumo.app/?mode=dev&bg=FF3333AA

## blend

Blending mode for the active layer at start. Default value “normal”.

Possible values: [normal](https://custom.sumo.app/?mode=dev&blend=default), [screen](https://custom.sumo.app/?mode=dev&blend=screen), [add](https://custom.sumo.app/?mode=dev&blend=add), [overlay](https://custom.sumo.app/?mode=dev&blend=overlay), [darken](https://custom.sumo.app/?mode=dev&blend=darken), [lighten](https://custom.sumo.app/?mode=dev&blend=lighten), [difference](https://custom.sumo.app/?mode=dev&blend=difference),
[negate](https://custom.sumo.app/?mode=dev&blend=negate), [multiply](https://custom.sumo.app/?mode=dev&blend=multiply), [exclude](https://custom.sumo.app/?mode=dev&blend=exclude), [hardlight](https://custom.sumo.app/?mode=dev&blend=hardlight), [softlight](https://custom.sumo.app/?mode=dev&blend=softlight), [pinlight](https://custom.sumo.app/?mode=dev&blend=pinlight) and [layermask](https://custom.sumo.app/?mode=dev&blend=layermask).

Example: https://custom.sumo.app/?mode=dev&blend=multiply

Example: https://tatami.sumo.app/?mode=dev&blend=multiply

## brush

Default (starting) brush id. Default value is 1001 (pencil).

Possible values: [1001](https://cdn.sumo.app/brush_packages/pencils/pencil.png), [1002](https://cdn.sumo.app/brush_packages/pencils/sharp_pencil.png), [1003](https://cdn.sumo.app/brush_packages/pencils/ballpoint.png), [1004](https://cdn.sumo.app/brush_packages/pencils/dirtypen.png), [1005](https://cdn.sumo.app/brush_packages/pencils/marker.png), [1006](https://cdn.sumo.app/brush_packages/pencils/felttip.png), [1007](https://cdn.sumo.app/brush_packages/pencils/ink.png), [2001](https://cdn.sumo.app/brush_packages/brushes/classic_brush.png), [2002](https://cdn.sumo.app/brush_packages/brushes/oil.png), [2003](https://cdn.sumo.app/brush_packages/brushes/charcoal.png), [2004](https://cdn.sumo.app/brush_packages/brushes/zensand.png), [2005](https://cdn.sumo.app/brush_packages/brushes/plain_sharp.png), [2006](https://cdn.sumo.app/brush_packages/brushes/plain_soft.png), [2007](https://cdn.sumo.app/brush_packages/brushes/airbrush.png), [2008](https://cdn.sumo.app/brush_packages/brushes/reflections.png), [3001](https://cdn.sumo.app/brush_packages/multicolor/red.png), [3002](https://cdn.sumo.app/brush_packages/multicolor/green.png), [3003](https://cdn.sumo.app/brush_packages/multicolor/blue.png), [3004](https://cdn.sumo.app/brush_packages/multicolor/orange.png), [3005](https://cdn.sumo.app/brush_packages/multicolor/oceanic.png), [3006](https://cdn.sumo.app/brush_packages/multicolor/lime.png), [3007](https://cdn.sumo.app/brush_packages/multicolor/dusk.png), [3008](https://cdn.sumo.app/brush_packages/multicolor/dawn.png), [3009](https://cdn.sumo.app/brush_packages/multicolor/over_the_rainbow.png), [3010](https://cdn.sumo.app/brush_packages/multicolor/fire_stripes.png), [3011](https://cdn.sumo.app/brush_packages/multicolor/licorice.png), [3012](https://cdn.sumo.app/brush_packages/multicolor/soft_rubber.png), [3013](https://cdn.sumo.app/brush_packages/multicolor/sunflower.png), [3014](https://cdn.sumo.app/brush_packages/multicolor/rose.png), [3015](https://cdn.sumo.app/brush_packages/multicolor/bluebird.png), [4001](https://cdn.sumo.app/brush_packages/texture/gut_feel.png), [4002](https://cdn.sumo.app/brush_packages/texture/tissue.png), [4003](https://cdn.sumo.app/brush_packages/texture/sponge.png), [4004](https://cdn.sumo.app/brush_packages/texture/smoky_plasma.png), [4005](https://cdn.sumo.app/brush_packages/texture/mosaic_tile.jpg), [4006](https://cdn.sumo.app/brush_packages/texture/grass.jpg), [4007](https://cdn.sumo.app/brush_packages/texture/pool.jpg) and [4008](https://cdn.sumo.app/brush_packages/texture/roots.jpg).

Example: https://custom.sumo.app/?mode=dev&brush=1007

Example: https://tatami.sumo.app/?mode=dev&brush=1007

## brushsize

Brush size at start. Default value is 15. Minimum size is 1 and maximum is 512. New Tatami minimum 1, maximum 100.

Example: https://custom.sumo.app/?mode=dev&brushsize=100

Example: https://tatami.sumo.app/?mode=dev&brushsize=50

## buttons

Landing page buttons if the welcome screen is in use (see [welcome](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.y3qcskpmvink) parameter).

Default value is “Start Painting;Open Image:image;Try Coloring:color”.

The maximum amount for landing page buttons is 3 and the buttons should be separated with a semicolon (;). Not defined buttons will be hidden.

If you want to add a special action, you can do that by separating the button name and action with colon (:). Possible values for the action are link (starting with http or https), image (imports image to layer), color (opens coloring landing) or any supported app command (see commands sections from this document).

Example: https://custom.sumo.app/?welcome=true&buttons=Custom%20Button

Example: https://tatami.sumo.app/?welcome=true&buttons=Custom%20Button

## cdn

CDN url where to load assets and styles. Defaulting empty string.

Example: https://custom.sumo.app/?mode=dev&cdn=https://cdn.sumo.app/

Example: https://tatami.sumo.app/?mode=dev&cdn=https://cdn.sumo.app/

## cloud

Possibility to disable cloud features for Sumo. It will hide cloud saving and will not open the user login panel at start if the user is not logged in.

Example: https://custom.sumo.app/?mode=dev&cloud=false

Example: https://tatami.sumo.app/?mode=dev&cloud=false

## color

Brush color at start. Hex value without hash (#). 6-digit RGB hex: “RRGGBB”.

Example: https://custom.sumo.app/?mode=dev&color=FF3333

Example: https://tatami.sumo.app/?mode=dev&color=FF3333

## commands

Commands separated with semicolon (;) that will be executed after initialisation. You can chain up to 100 commands. See [commands](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.shgm4bando64) section for more details.

Example: https://custom.sumo.app/?mode=dev&commands=ai-instruct

Example: https://tatami.sumo.app/?mode=dev&commands=ai-instruct

## content

Html content for the welcome page. Will be added after the hero screen.

Can be also a link (starting with http or https) where the content is loaded from.

Example: [https://custom.sumo.app/?welcome=true&content=Hello World](https://custom.sumo.app/?welcome=true&content=Hello%20World)

Example: [https://tatami.sumo.app/?welcome=true&content=Hello World](https://tatami.sumo.app/?welcome=true&content=Hello%20World)

## desc

Landing page description for the welcome page (see [welcome](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.y3qcskpmvink) parameter).

Example: [https://custom.sumo.app/?welcome=true&desc=Custom Description](https://custom.sumo.app/?welcome=true&desc=Custom%20Description)

Example: [https://tatami.sumo.app/?welcome=true&desc=Custom Description](https://tatami.sumo.app/?welcome=true&desc=Custom%20Description)

## dev

Enable developer console log messages. Defaults to false.

Example: https://custom.sumo.app/?dev=true

Example: https://tatami.sumo.app/?dev=true

## dock

Show dock (tool quick options in bottom). Defaults to true.

Example: https://custom.sumo.app/?mode=dev&dock=false

Example: https://tatami.sumo.app/?mode=dev&dock=false

## exif

Automatic exif rotation for images. Defaults to true.

Example: https://custom.sumo.app/?mode=dev&exif=false

Example: https://tatami.sumo.app/?mode=dev&exif=false

## exit

Enable exit alert when the user closes the app without saving. Defaults to false.

Example: https://custom.sumo.app/?mode=dev&exit=true

Example: https://tatami.sumo.app/?mode=dev&exit=true

## expo

Enable sharing with native API.

Example: [https://custom.sumo.app/?expo=true](https://custom.sumo.app/?mode=dev&exit=true)

Example: [https://tatami.sumo.app/?expo=true](https://tatami.sumo.app/?mode=dev&exit=true)

## height

Change the height of the default image.

Example: https://custom.sumo.app/?mode=dev&height=200

Example: https://tatami.sumo.app/?mode=dev&height=200

## icon

Change the icon for the app.

Example: https://custom.sumo.app/?icon=https://inni.com/images/icon.png

Example: https://tatami.sumo.app/?icon=https://inni.com/images/icon.png

## lang

Default language. Defaults to “en”. Possible values are: [ar](https://custom.sumo.app/?lang=ar), [bn](https://custom.sumo.app/?lang=bn), [cs](https://custom.sumo.app/?lang=cs), [da](https://custom.sumo.app/?lang=da), [de](https://custom.sumo.app/?lang=de), [el](https://custom.sumo.app/?lang=el), [en](https://custom.sumo.app/?lang=en), [gb](https://custom.sumo.app/?lang=gb), [es](https://custom.sumo.app/?lang=es), [et](https://custom.sumo.app/?lang=et), [fa](https://custom.sumo.app/?lang=fa), [fi](https://custom.sumo.app/?lang=fi), [fr](https://custom.sumo.app/?lang=fr), [hi](https://custom.sumo.app/?lang=hi), [hu](https://custom.sumo.app/?lang=hu), [id](https://custom.sumo.app/?lang=id), [it](https://custom.sumo.app/?lang=it), [ja](https://custom.sumo.app/?lang=ja), [ko](https://custom.sumo.app/?lang=ko), [ms](https://custom.sumo.app/?lang=ms), [nl](https://custom.sumo.app/?lang=nl), [no](https://custom.sumo.app/?lang=no), [pl](https://custom.sumo.app/?lang=pl), [pt](https://custom.sumo.app/?lang=pt), [ru](https://custom.sumo.app/?lang=ru), [sl](https://custom.sumo.app/?lang=sl), [sr](https://custom.sumo.app/?lang=sr), [sv](https://custom.sumo.app/?lang=sv), [sw](https://custom.sumo.app/?lang=ww), [th](https://custom.sumo.app/?lang=th), [tl](https://custom.sumo.app/?lang=tl), [tr](https://custom.sumo.app/?lang=tr), [vi](https://custom.sumo.app/?lang=vi) and [zh](https://custom.sumo.app/?lang=zh).

Example: https://custom.sumo.app/?lang=fi

Example: https://tatami.sumo.app/?lang=fi

## layer

Active layer index on start. Bottom layer will be indexed as 0. Defaulting 1.

Example: https://custom.sumo.app/?mode=dev&panel=layers&layer=0

Example: https://tatami.sumo.app/?mode=dev&panel=layers&layer=0

## layers

Layer names separated with semicolons (;) starting from the bottom layer.

You can specify the opacity, visibility, editable and mode separated with colon (:).

Example: https://custom.sumo.app/?mode=dev&layers=White:50;Custom:100:0:1

Example: https://tatami.sumo.app/?mode=dev&layers=White:50;Custom:100:0:1

## lens

Active lens at start.

Example: https://custom.sumo.app/?lens=hexallate

Example: https://tatami.sumo.app/?lens=hexallate

## link

Link for the welcome screen text below the buttons (see [text](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.gjbs6r4wm3s3) parameter).

Example: https://custom.sumo.app/?welcome=true&link=https://sumo.app

Example: https://tatami.sumo.app/?welcome=true&link=https://sumo.app

## mask

Mask image for the image (transparent PNG). Will create a top mask layer. Exported image can be controlled with the [maskmode](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.y1qowai2gzsk) parameter. 

Example: https://custom.sumo.app/?size=600&mask=https://inni.com/images/mask.png

Example: https://tatami.sumo.app/?size=600&mask=https://inni.com/images/mask.png

## maskmode

Image export mode when saving to [target](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.7fei2n1px14o) parameter. See image below.

Example: [https://custom.sumo.app/?mask=https://inni.com/images/mask.png&maskmode=2](https://custom.sumo.app/?mask=mask.png&maskmode=2)

Example: [https://tatami.sumo.app/?mask=https://inni.com/images/mask.png&maskmode=2](https://tatami.sumo.app/?mask=mask.png&maskmode=2)

![Mask mode examples](https://cdn.siteadmin.app/projects/232e6e98-f283-47d9-8990-bde36140379d/assets/maskmode.png)

## message

Sending a message to paint.

Example: https://custom.sumo.app/?message=Test%20Message

Example: https://tatami.sumo.app/?message=Test%20Message

## messages

Show post messages. Defaults to false

Example: https://custom.sumo.app/?messages=true

Example: https://tatami.sumo.app/?messages=true

## method

Method for sending the image data when saving to [target](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.7fei2n1px14o). Defaults to “post”.

Example: [https://custom.sumo.app/?target=https://3d.fi/test.php&method=form](https://custom.sumo.app/?target=https://3d.fi/test.php&method=get)

Example: [https://tatami.sumo.app/?target=https://3d.fi/test.php&method=form](https://tatami.sumo.app/?target=https://3d.fi/test.php&method=get)

## modal

Do we show the start modal for paint at start. Default value is true.

Example: https://tatami.sumo.app/?modal=false

## mode

Application mode affects the UI and some functionalities inside the app.

Possible values are: [paint](https://custom.sumo.app/?mode=paint) (default), [classic](https://custom.sumo.app/?mode=classic), [photo](https://custom.sumo.app/?mode=photo), [custom](https://custom.sumo.app/?mode=custom) and [dev](https://custom.sumo.app/?mode=dev).

Example: https://custom.sumo.app/?mode=custom

Example: https://tatami.sumo.app/?mode=custom

## name

Image default name. Input field on middle top. Defaulting “Untitled”.

Example: [https://custom.sumo.app/?mode=dev&name=Custom Image](https://custom.sumo.app/?mode=dev&name=Custom%20Image)

Example: [https://tatami.sumo.app/?mode=dev&name=Custom Image](https://tatami.sumo.app/?mode=dev&name=Custom%20Image)

## obj

Url for the zip package for the default 3D object. If the slug is provided, it will automatically add the full path for the 3D object zip file.

Example: https://custom.sumo.app/?obj=ball

Example: https://tatami.sumo.app/?obj=ball

## objects

3D object browser (Hamburger -> File -> Open 3D Object) elements separated with semicolons (;). Supports predefined 2D elements (images) with type “image”. 3D objects and images can be mixed.

Example: https://custom.sumo.app/?mode=dev&objects=ball;formula;cup

Example: https://tatami.sumo.app/?mode=dev&objects=ball;formula;cup

## opt

Optional parameter to pass through to API saving with [target](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.7fei2n1px14o) parameter.

Example: https://custom.sumo.app/?mode=dev&opt=data-for-api-save

Example: https://tatami.sumo.app/?mode=dev&opt=data-for-api-save

## panel

Panel to be opened at start. Defaulting “user” if not logged in. Otherwise none. Possible values: layers, add, user

Example: https://custom.sumo.app/?mode=dev&panel=layers

Example: https://tatami.sumo.app/?mode=dev&panel=layers

## pause

timeout pause in milliseconds at start.

Example: https://custom.sumo.app/?pause=300

Example: https://tatami.sumo.app/?pause=300

## prompt

Default prompt for the AI tool.

Example: [https://custom.sumo.app/?mode=dev&prompt=random art](https://custom.sumo.app/?mode=dev&prompt=random%20art)

Example: [https://tatami.sumo.app/?mode=dev&prompt=random art](https://tatami.sumo.app/?mode=dev&prompt=random%20art)

## reset

Reset canvas with 3d model change. Defaults to true.

Example: https://custom.sumo.app/?reset=false

Example: https://tatami.sumo.app/?reset=false

## restore

Restore the latest backup on start. Defaulting true.

Example: https://custom.sumo.app/?restore=false

Example: https://tatami.sumo.app/?restore=false

## robot

Robot is an extra layer of automation for several different functionalities.

It will assume what the user might want to do next and perform those functions automatically. Robot is defaulting to false (so it’s not in use if it’s not defined).

Example: https://custom.sumo.app/?mode=dev&robot=true

Example: https://tatami.sumo.app/?mode=dev&robot=true

## run

Run app at start. Defaults to true. If set to false, app needs to be started with command (app-run).

Example: https://custom.sumo.app/?run=false

Example: https://tatami.sumo.app/?run=false

## script

Enable scripting. Defaults to false.

Example: https://custom.sumo.app/?script=true

Example: https://tatami.sumo.app/?script=true

## shortcuts

Buttons and shortcuts separated with semicolons (;) and colons (:).

Example: https://custom.sumo.app/?shortcuts=new:modal-new;download:file-download

Example: https://tatami.sumo.app/?shortcuts=new:modal-new;download:file-download

## size

Change the width and the height of the default image.

Example: https://custom.sumo.app/?mode=dev&size=2048

Example: https://tatami.sumo.app/?mode=dev&size=2048

## snapshot

Snapshot version of the work (coming soon). See [work](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.9ab19uqy25e7) for more details.

Example: https://custom.sumo.app/?work=sumo-cup&snapshot=0

Example: https://tatami.sumo.app/?work=sumo-cup&snapshot=0

## style

Custom styles for app elements.

Example: https://custom.sumo.app/?style=menu:background:red;document-name-input:display:none

Example: https://tatami.sumo.app/?style=menu:background:red;document-name-input:display:none

## target

Target url where the API save will send the saved image. This is a required field for activating the API save. The Share button will turn into a “Save” button and it will trigger the API save when pressed. Possible values: [absolute url] or “parent”.

When an iframe is used, you can use “parent” for saving to the parent document.

```javascript
{
  'image': base64Image, 	// image in PNG format

  'preview': base64Preview,	// preview in PNG format 

  'name': 'documentName',	// document title

  'color': 'brushColor',	// brush color 6-digit hex

  'bgcolor': 'bgColor',		// background color 8-digit hex

  'opt': 'optionalData',	// optional data passed to the app

  'layers': layerData,		// layer data (name, opacity etc.) 

  'width': documentWidth,	// document width in pixels

  'height': documentHeight,	// document height in pixels

  'mask': 'documentMask',	// document mask url

  'maskmode': 'maskMode',	// mask mode (0, 1 or 2)

  'obj': 'objectSlug'		// object slug
}
```

Example: https://custom.sumo.app/?mode=dev&target=parent&opt=data

Example: https://tatami.sumo.app/?mode=dev&target=parent&opt=data

## text

Link text for the welcome screen. See [link](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.jnxuz1ywydyr) for more information.

Example: [https://custom.sumo.app/?welcome=true&text=Visit Sumo](https://custom.sumo.app/?welcome=true&text=Visit%20Sumo)

Example: [https://tatami.sumo.app/?welcome=true&text=Visit Sumo](https://tatami.sumo.app/?welcome=true&text=Visit%20Sumo)

## theme

Custom theme and skin for the app. Defaulting “sumo”.

Example: https://custom.sumo.app/?mode=dev&theme=candy

Example: https://tatami.sumo.app/?mode=dev&theme=candy

## title

Welcome screen title. See [welcome](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.y3qcskpmvink) section.

Example: [https://custom.sumo.app/?welcome=true&title=Custom Title](https://custom.sumo.app/?welcome=true&title=Custom%20Title)

Example: [https://tatami.sumo.app/?welcome=true&title=Custom Title](https://tatami.sumo.app/?welcome=true&title=Custom%20Title)

## tool

Default tool when opening the app. Defaults to “brush”.

Example: https://custom.sumo.app/?mode=dev&tool=gradient

Example: https://tatami.sumo.app/?mode=dev&tool=gradient

## trash

Show trash (clear layer) button from the UI. Defaulting true.

Example: https://custom.sumo.app/?mode=dev&trash=false

Example: https://tatami.sumo.app/?mode=dev&trash=false

## unit

Unit for measurements. Defaults to pixels (px). Possible values: px, cm, inch.

Example: https://custom.sumo.app/?unit=cm

Example: https://tatami.sumo.app/?unit=cm

## url

Load image or document from url when starting the app.

Supports JPG, GIF and PNG formats.

Example: https://custom.sumo.app/?url=https://cdn.sumo.app/images/icon.png

Example: https://tatami.sumo.app/?url=https://cdn.sumo.app/images/icon.png

## video

Welcome screen background video. See [welcome](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.y3qcskpmvink) section.

Supports MP4, WEBM and OGG formats.

Example: https://custom.sumo.app/?welcome=true&video=url-to-video.mp4

Example: https://tatami.sumo.app/?welcome=true&video=url-to-video.mp4

## view

Default view, defaulting to "canvas" when 3D object is not loaded. Otherwise defaulting to "3d".

https://custom.sumo.app/?obj=ball&view=canvas

https://tatami.sumo.app/?obj=ball&view=canvas

## welcome

Use the welcome screen as a landing page instead of going straight to the app. Welcome screen has many customisable values, including [title](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.ovtuhg7ca8sq), [description](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.7ehwkp9po8jz), [buttons](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.baqxoo4u6lqm), [link](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.jnxuz1ywydyr) and background [video](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.2bme40ls314p).

Example: [https://custom.sumo.app/?welcome=true](https://custom.sumo.app/?mode=dev&exit=true)

Example: [https://tatami.sumo.app/?welcome=true](https://custom.sumo.app/?mode=dev&exit=true)

## width

Change the width of the default image.

Example: https://custom.sumo.app/?mode=dev&width=200

Example: https://tatami.sumo.app/?mode=dev&width=200

## work

Sumo work slug to be loaded at start. Slug can be found from the url, when you browse the details of your work in https://sumo.app/. You can always open your own works, otherwise it needs to be set as remixable from the creator.

Example: https://custom.sumo.app/?work=kuusamo

Example: https://tatami.sumo.app/?work=kuusamo

## zoom

Initial zoom for the image. Defaulting 0.8 (80%).

Example: https://custom.sumo.app/?mode=dev&zoom=0.5

Example: https://tatami.sumo.app/?mode=dev&zoom=0.5