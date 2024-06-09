**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/tips-0002-background)** 

| [< Overwrite key pattern of regular key types](./tips-0006-keypattern-update) | **How to display background** | [Example of implementation of a key types change work >](./tips-0009-key-types-change) |

# How to display background

## Usage
### 1. How to display background using CSS skin change function (ver33 or later)
- Use the CSS skin specification method. The method is simple, just put the following in the chart settings.
```
|--background=#000000:#222222| // To specify a background color
|--background=url("(..)back123.png")| // apply "back123.png" from the same folder to the background
```
- If you want to change the background only on the play screen, use the [CSS skin change](./dos-e0008-styleData).
```
|style_data=
0,--background,#000000:#222222
|
```

### 2. How to display the background using a background skin
- Let us assume that the skin name is "**backgroundTest**".  
In this case, you need to create a file "danoni_skin_**backgroundTest**.css" in the "skin" folder.  

- For the sake of easy implementation, we will use the following file in the "skin" folder.  
In order to make it easy to implement, we will use "danoni_skin_background.css" in the "skin" folder.  
Copy "danoni_skin_background.css", and create "danoni_skin_**backgroundTest**.css".

- Open "danoni_skin_**backgroundTest**.css" and uncomment the background-image line.  
Specify the path where the background file is located.  
Below, create a new "background" folder, and place a background image named "back123.png" in it.

```css
@charset "UTF-8";.
/* background */
#divBack {
	background: linear-gradient(#000000, #222222); /* alternative if background not available */
	background-image: url("../background/back123.png");
}
````
- Next, set up the chart file to use this background skin.
On the chart data side, specify the background skin you have created for the second element of "skinType" in the chart settings.
```
|skinType=default,backgroundTest|
```
- Also, do not include a canvas element at this time.
By not including the canvas element, the background div element (divBack) will be applied.
```html
<div id="canvas-frame">
   <!-- <canvas id="layer0" width="600" height="500"></canvas> comment-out -->
   <!-- <canvas id="layer1" width="600" height="500"></canvas> comment-out -->
</div>
```

### 3. How to display background using chart data (back_data)
- This method is used when you want to display the background only on the main screen.  
In this example, we create a new "background" folder and place a background image named "back123.png" in it.
```
|back_data=
0,0,./background/back123.png,,0,0,600,500
|
```
- In this case, the background size must match the vertical and horizontal size of the game (600x500 in this case).  
(since the image will be scaled).

## Related pages
- [How to make chart overview](./HowtoMake)
- [**skinType**](dos-h0054-skinType) [:pencil:](./dos-h0054-skinType/_edit) Skin setting
- [Background and mask motion (back_data, mask_data)](./dos-e0004-animationData)
