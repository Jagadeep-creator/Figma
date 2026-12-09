# Ex08 Event Registration Web Application
## Date: 2-12-26 

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
page - 1 : 

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><img class="saveetha" src="img/saveetha-1.png" />
<img class="sports-bg" src="img/sports-bg-1.png" />
<p class="VENUE-SAVEETHA" ><span class="text-wrapper" >VENUE </span>
<span class="span" >:&nbsp;&nbsp;</span>
<span class="text-wrapper-2" >SAVEETHA SPORTS GROUND <br/></span>
<span class="text-wrapper" >DATE : </span>
<span class="span" >COMING SOON!</span></p>
<div class="text" ></div>
<div class="SAVEETHA-CAMPUS-FEST" >SAVEETHA&nbsp;&nbsp;CAMPUS FEST 2026</div>
<img class="text-on-path" src="img/text-on-path.svg" />
<img class="img" src="img/image.svg" />
<div class="rectangle" ></div>
<p class="div" >BE PART OF THE CELEBRATION!</p>
<div class="text-2" ></div>
<div class="text-wrapper-3" >REGISTER NOW</div></div>
</body>
</html>
style css : 
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-ExtraBold", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-ExtraBold";
  src: local("Inter-ExtraBold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold", "weight": "600", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-SemiBold";
  src: local("Inter-SemiBold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}
global css : 
.android-medium {
  background-color: #f299d6;
  width: 100%;
  min-width: 611px;
  min-height: 734px;
  position: relative;
}

.android-medium .saveetha {
  position: absolute;
  top: 0;
  left: 0;
  width: 611px;
  height: 131px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.android-medium .sports-bg {
  position: absolute;
  top: 124px;
  left: 0;
  width: 611px;
  height: 610px;
  aspect-ratio: 2.01;
  object-fit: cover;
}

.android-medium .VENUE-SAVEETHA {
  position: absolute;
  top: 293px;
  left: 18px;
  width: 300px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 15px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper {
  font-weight: 800;
}

.android-medium .span {
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
}

.android-medium .text-wrapper-2 {
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
}

.android-medium .text {
  position: absolute;
  top: 0;
  left: calc(50.00% - 58px);
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 12px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .SAVEETHA-CAMPUS-FEST {
  position: absolute;
  top: 157px;
  left: calc(50.00% - 288px);
  width: 300px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #6c3ce9;
  font-size: 35px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-on-path {
  position: absolute;
  top: 157px;
  left: 239px;
  width: 100px;
  height: 100px;
}

.android-medium .img {
  position: absolute;
  top: 215px;
  left: 318px;
  width: 12px;
  height: 2px;
}

.android-medium .rectangle {
  position: absolute;
  top: 391px;
  left: 163px;
  width: 285px;
  height: 94px;
  background-color: #00b7eb;
  border-radius: 20px;
}

.android-medium .div {
  position: absolute;
  top: 451px;
  left: 196px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #36454f;
  font-size: 14px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-2 {
  position: absolute;
  top: 416px;
  left: 256px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #ffffff;
  font-size: 15px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-medium .text-wrapper-3 {
  position: absolute;
  top: 401px;
  left: 213px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: var(--iris-100);
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}
stlyguide.css : 
:root {
  --iris-100: rgba(93, 95, 239, 1);
}
page-2: 

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="image" ><img class="CONFETTI" src="img/CONFETTI-1.png" /></div>
</body>
</html>
globals.css : @import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
style.css: 
.image {
  width: 1840px;
  height: 1365px;
}

.image .CONFETTI {
  position: fixed;
  top: 12px;
  left: 417px;
  width: 641px;
  height: 810px;
  aspect-ratio: 1.35;
  object-fit: cover;
}
page-3 : 

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="image" ><img class="bg" src="img/bg2-1.png" /></div>
</body>
</html>
globals.css: 
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/[rest cut off]");

* {
    -webkit-font-smoothing: antialiased;
    box-sizing: border-box;
}

html,
body {
    margin: 0px;
    min-height: 100%;
}

/* a blue color as a generic focus style */
button:focus-visible {
    outline: 2px solid #4a90e2 !important;
    outline: -webkit-focus-ring-color auto 5px !important;
}

a {
    text-decoration: none;
}
style.css: 
.image{
    width: 1280 px:
    height: 1302 px:
}
.image bg {
    position : fixed;
    top : 349px;
    left : 204px;
    width : 700px;
    height : 840px;
    aspect-ratio : 0.93%
    object-fit: cover;
}
```
## OUTPUT:
<img width="692" height="861" alt="image" src="https://github.com/user-attachments/assets/b3eaee30-494d-439d-afab-b736367e746c" />

<img width="677" height="865" alt="image" src="https://github.com/user-attachments/assets/f48c4456-64fd-4f0a-9452-ff2dada60a33" />

<img width="721" height="856" alt="image" src="https://github.com/user-attachments/assets/63c205a0-3de8-4020-a31a-fa353cc7e62d" />




## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
