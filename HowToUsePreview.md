**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/HowToUsePreview)** 

| [< How to make chart overview](./HowtoMake) | **How to use "Dancing☆Onigiri Preview"** | [How to publish your work data on the Web >](./HowToFileUpload) |

# How to use "Dancing☆Onigiri Preview"
- You can create and debug your chart from [Dancing☆Onigiri Preview 🔗 ](https://danonicw.skr.jp/).
- If you want to publish your work, please refer to [How to publish your work data on the web](./HowToFileUpload).
- You may find it helpful to also refer to [How to Use the Preview Site (Example)](./HowToUsePreview-Example).

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/e0845266-44cc-4219-ad0a-1f25d5d36554" width="75%">

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/d23fe7a1-7c16-4d76-bc5e-9acbd9ec5a3e" width="75%">

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/ff0b042b-0a0c-4a83-b479-568c162e9389" width="75%">

## How to create a chart from the preview site
### 1. Create chart data from the editor
- Go to the editor page from the link "[Dancing☆Onigiri Editor (CW Edition compatible)](https://superkuppabros.github.io/danoni-editor/)" on the top of the page and create your chart data. Please refer to the link for how to create the data.

### 2-1. Paste chart data and settings into text area
- Paste the text data output from the editor into the text area.
- If you put [chart settings](./dos_header), you can make detailed settings, but at least put the keymode you want to create in the "Keymode(difData)" field.
- If you specify "difData" as the chart settings, you do not need to fill in the "Keymode(difData)" field.

### 2-2. Upload a chart file (optional)
- If you already have a music file (external text), upload it from the chart File field.
- However, the "[musicUrl](./dos-h0011-musicUrl)" setting should be removed from the file.

### 3. Uploading a music file
- Upload a music file from the Music File field. Files up to 64 MB can be uploaded.  
Supports mp3, ogg, oga, mp4, m4a, aac, flac, js(base64) files.

### 4. Select the target version (optional)
- Selecting the version reflected on your site will launch Dancing☆Onigiri in the preview site.
There is no need to press "Send" as it will be loaded when you select the version.

### 5. If you want to replace the chart (after the second time)
- Select and paste the chart in the text area to rewrite the text. After this, press "Send" to load the data.
- Uploaded data will be kept as long as you do not close the screen.  
However, the data is deleted every day at 6:00 (GMT+9), so basically it cannot be used across days.

### 6. Download as file (optional)
- You can create and download an html file from the created chart data.  
You can download the html file containing the chart data from "Download As File".
- The uploaded file will work if you place it on the "tmp" folder as shown below.

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/843a6677-2371-42b8-ab46-fb91b9c04291" width="50%">

- The files used here such as "danoni_main.js" and "danoni_main.css" are from "cdn.jsdelivr.net". Please note that these files are automatically updated with each new version, so if you are using custom Js, etc., please be careful. Also, the file cannot be used in a non-networkable environment, in which case, please download the complete source separately.
- In that case, please download the complete source file separately.
```html
<script src="https://cdn.jsdelivr.net/npm/danoniplus/js/danoni_main.js" charset="UTF-8"></script>
```

### Screen image after loading
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/6178c27a-feca-4a29-bca7-c8e2e5fe3f8b" width="75%">

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/b7ef6fc4-f444-4c04-998f-287b7e39ab08" width="75%">

## HTML template specification (embedded chart data format)
- The HTML template that can be downloaded in 6. above can be replaced.
- With a few modifications to the HTML files currently in use, HTML can be created from the preview site.

### Example
- If you put `<<DOS_DATA>>` in the chart description, the part will be replaced with the chart data.
```html
<input type="hidden" name="dos" id="dos" value='

<<DOS_DATA>>

'>
```

### Replacement string

|String|Content to replace|
|----|----|
|<<DOS_DATA>>|chart data|
|<<MUSIC_TITLE>>|Music Name|
|<<ARTIST_NAME>>|Music provider name|

## Advanced Settings
- The following settings are provided to reproduce site-specific settings as much as possible.
- This will affect the operation of the unit. Note that it may not work in some cases.

### 1. Upload custom JS/CSS files and common configuration files (optional)
- If you wish to use your own site-specific settings, you can upload them from the Custom JS file and Custom CSS file fields.
- [Common settings file (danoni_setting.js)](./dos_setting) can also be uploaded in the custom JS file.

### 2. image file upload (optional)
- If you want to try out image files used for background/mask motion, etc., you can upload them from the Image Files section. Uploading multiple files is supported.  
Supports png, jpg, jpeg, gif, svg, webp files.
- On the chart side (background/mask motion), you do not need to be aware of paths. You can directly specify the file name.
<pre>
|backtitle_data=
200,0,<b>c.png</b>,,20,20,200,200,0.5,leftToRightFade,120
200,1,<b>iyo.png</b>,,220,220,200,200,1,spinY,120
300,0
320,1,<b>iyo.png</b>,,220,220,200,200,0,leftToRightFade,120
|
</pre>

### 3. Preload Values / Preload JS Files
- If you are doing any processing before danoni_main.js, this setting may help.
- In "Preload Values", you can define the individual hidden elements used in each page of the site, separated by commas.
- Specify files to be loaded before danoni_main.js in "Preload JS Files".

## Verify operation with a specific version
- Basically, it is the same as the above method for creating a chart.
- After pasting the chart data, select the version you want to verify, and it will run with the target version.  
You can check the release details from the "Release" link next to the selected version. (Japanese only).
- For older versions, the width may not automatically expand. If this is the case, try changing the "Width" item.

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/e6264809-2b1a-4998-a1aa-1306cbf5f255" width="45%"><img src="https://github.com/cwtickle/danoniplus/assets/44026291/8ada4a52-6870-4481-8215-708d580c718c" width="45%">

### Preview Site Constraints
- If you paste the chart directly, backquotes (`` ` ``) are automatically replaced by `*bkquo*`.
- Data saving by work is disabled only for custom key type's settings by work.
- If you are using ver19.3.0 or earlier, you will not be able to upload custom CSS or chart files due to lack of functionality.
- Since versions of ver0 often do not work in the usual way, we have inserted the initial settings in advance on the preview site.

### How the preview site works

- To ensure that the preview site works with past versions, a `.htaccess` RewriteRule on the server is defined to allow references to uploaded files.

<img src="https://github.com/user-attachments/assets/ad839320-4169-4bda-b385-cb869cca54f7" width="90%">

## Changelog in Preview site

|Update Date|Update Details|
|----|----|
|2026-02-28|⭐ Changed to switch custom JS/CSS files between versions prior to v44 and versions after v45 (v19.4.1 or later only).|
|2025-04-24|⭐ Changed references in file downloads from github.io to jsDelivr (v19.4.1 or later only).|
|2025-02-02|⭐ Changed to switch custom JS/CSS files between versions prior to v38 and versions after v39 (v19.4.1 or later only).|
|2024-11-21|⭐ Support for specifying query parameters (v19.4.1 or later only).|
|2024-03-24|⭐ Supports automatic escaping of back quotes and single quotes.<br>⭐ [Custom key type's definitions listed on this page](./tips-0004-extrakeys) embedded in preview site. (v31.3.1 or later only)|
|2024-03-23|⭐ Support for creating Kirizma, Punching◇Panels (v31.3.1 or later only)<br>⭐ Added Preload Values / Preload JS Files setting (v19.4.1 or later only)|
|2024-03-20|🛠️ Responsive support, PHP8 support, partially revised layout|
|2024-03-13|⭐ Support for saving settings except custom key type's definitions for local storage data by work.|
|2024-03-12|⭐ Added support for uploading groups of image files (v19.4.1 or later only)<br>🛠️ Added Cancel button to address problem with canceling uploaded files in Firefox.<br>🛠️ Added Reset button for uploaded files.<br>🐞 Fixed an issue with wrong path for the second and later file names when downloading files.|
|2024-03-09|⭐ Support for uploading HTML template files (latest version only).<br>🛠️ Extended allowed sound file extensions to mp3, ogg, oga, mp4, m4a, aac, flac, js(base64).<br>🛠️ Extended music file limit from 16MB to 64MB.<br>🛠️ Improved to retain width setting internally in v27.1.0 and later versions.|
|2024-03-08|⭐ Support for reading "Fauna One", "Merriweather", "Montserrat", "Noto Sans JP", and "Raleway" from [Google Fonts](https://fonts.google.com/).<br>⭐ Changed to be able to save local storage by keymode.<br>🛠️ Changed to erase local storage data by work on each screen reload.<br>🛠️ Changed process so that the latest version is automatically launched from the first access.<br>🛠️ Improved processing to allow editing of text in the chart input area.|
|2024-03-06|⭐ Support for uploading sound files and custom JS files and specifying initial options (v19.3.0 or earlier).<br>🐞 Fixed an issue that prevents uploading if the sound file name contains "&".|
|2024-03-02|🛠️ Changed to allow adding a version for testing (x.y.z-a1 format).|
|2024-02-27|🛠️ Added the ability to select and activate experimental functions (only since v19.4.1, add script column to be added).|
|2024-01-31|⭐ Added file download function (latest version only).|
|2024-01-18|⭐ Changed uploadable music files to include custom JS files converted to base64 (v19.4.1 or later only).<br>⭐ Support for uploading external chart file (v19.4.1 or later only).|
|2023-11-18|⭐ Support for uploading custom JS/CSS files (v19.4.1 or later only).|
|2023-11-15|⭐ Support for uploading the music file (v19.4.1 or later only).|
|2023-10-21|🛠️ Changed to automatically reload with each version change.<br>🛠️ Changed settings to block automatic saving to local storage.|
|2023-10-17|- First release|

| [< How to make chart overview](./HowtoMake) | **How to use "Dancing☆Onigiri Preview"** | [How to publish your work data on the Web >](./HowToFileUpload) |
