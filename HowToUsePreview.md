**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/HowToUsePreview)** 

| [< How to make chart overview](./HowtoMake) | **How to use "Dancing☆Onigiri Preview"** | [How to publish your work data on the Web >](./HowToFileUpload) |

# How to use "Dancing☆Onigiri Preview"
- You can create and debug your chart from [Dancing☆Onigiri Preview 🔗 ](https://danonicw.skr.jp/).
- If you want to publish your work, please refer to [How to publish your work data on the web](./HowToFileUpload).

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/2e7741b6-3a2d-4127-9d31-c1c5d4f26cb8" width="70%">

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
- Upload a music file from the Music File field. Files up to 16 MB can be uploaded.

### 4. Upload custom JS/CSS files and common configuration files (optional)
- If you wish to use your own site-specific settings, you can upload them from the Custom JS file and Custom CSS file fields.
- [Common settings file (danoni_setting.js)](./dos_setting) can also be uploaded in the custom JS file.

### 5. Additional settings (optional)
- The preview site does not allow local storage of Adjustment, ColorType, or other data.  
Instead, you can use the settings here to configure the necessary settings in advance. These settings can be changed later.

### 6. Select the target version (first time only)
- Selecting the version reflected on your site will launch Dancing☆Onigiri in the preview site.
There is no need to press "Send" as it will be loaded when you select the version.

### 7. If you want to replace the chart (after the second time)
- Select and paste the chart in the text area to rewrite the text. After this, press "Send" to load the data.
- Uploaded data will be kept as long as you do not close the screen.  
However, the data is deleted every day at 6:00 (GMT+9), so basically it cannot be used across days.

### Screen image after loading data
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/6758c9af-3646-4297-82d4-c984d0a299e6" width="70%">

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/69c5f7cb-ecf7-4842-90fe-9b5b06c93fff" width="70%">

### 8. Download as file (optional)
- You can create and download an html file from the created chart data.  
You can download the html file containing the chart data from "Download As File".
- The uploaded file will work if you place it on the "tmp" folder as shown below.

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/843a6677-2371-42b8-ab46-fb91b9c04291" width="50%">

- The files used here such as "danoni_main.js" and "danoni_main.css" are from "cwtickle.github.io". Please note that these files are automatically updated with each new version, so if you are using custom Js, etc., please be careful. Also, the file cannot be used in a non-networkable environment, in which case, please download the complete source separately.
- In that case, please download the complete source file separately.
```html
<script src="https://cwtickle.github.io/danoniplus/js/danoni_main.js" charset="UTF-8"></script>
```

## Verify operation with a specific version
- Basically, it is the same as the above method for creating a chart.
- After pasting the chart data, select the version you want to verify, and it will run with the target version.  
You can check the release details from the "Release" link next to the selected version. (Japanese only).
- For older versions, the width may not automatically expand. If this is the case, try changing the "Width" item.

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/e6264809-2b1a-4998-a1aa-1306cbf5f255" width="45%"><img src="https://github.com/cwtickle/danoniplus/assets/44026291/8ada4a52-6870-4481-8215-708d580c718c" width="45%">

### Preview Site Constraints
- If you paste the chart directly, backquotes (`` ` ``) are automatically removed from the chart data to prevent illegal reading. Use `*bkquo*` instead.
- As a rule, data saving is not possible. If you load a different chart data from the previous one, the saved data of the previous chart may prevent the startup.  
Some settings, such as Adjustment, can be changed from "Additional Settings", so please use those settings.  
If you want to change other settings, you can avoid this problem by writing the settings directly in the custom JS.
- File upload is not available if you set before ver19.4.0. This is due to the assumption that the site is for verification purposes.
- Since versions of ver0 often do not work in the usual way, we have inserted the initial settings in advance on the preview site.

| [< How to make chart overview](./HowtoMake) | **How to use "Dancing☆Onigiri Preview"** | [How to publish your work data on the Web >](./HowToFileUpload) |
