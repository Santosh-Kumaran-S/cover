# Ex.06 Book Front Cover Page Design
## Date: 08/12/2026
## Reg.No: 26005061

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
~~~
book.html:

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>The Salt Cartographer – Book Cover</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,500;0,9..144,800;1,9..144,400&family=Work+Sans:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --deep: #0e2a3a;      /* deep sea */
    --tide: #1b4a5e;      /* shallows */
    --foam: #e9efe8;      /* salt white */
    --buoy: #f2b632;      /* marker yellow */
    --ink:  #08161f;
    --serif: "Fraunces", Georgia, "Times New Roman", serif;
    --sans: "Work Sans", "Helvetica Neue", Arial, sans-serif;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    min-height: 100vh;
    display: grid;
    place-items: center;
    padding: 32px 16px;
    background: #cfd6d2;
    font-family: var(--sans);
  }

  /* ---------- The book ---------- */
  .book {
    position: relative;
    width: min(400px, 100%);
    aspect-ratio: 2 / 3;
    overflow: hidden;
    color: var(--foam);
    background: var(--deep);
    border-radius: 3px 8px 8px 3px;
    box-shadow:
      0 30px 50px -18px rgba(8, 22, 31, .55),
      0 8px 14px rgba(8, 22, 31, .25);
    container-type: inline-size;
  }

  /* spine crease on the left edge */
  .book::after {
    content: "";
    position: absolute;
    inset: 0 auto 0 0;
    width: 5%;
    background: linear-gradient(90deg, rgba(0,0,0,.35), rgba(255,255,255,.07) 40%, transparent);
    pointer-events: none;
  }

  /* ---------- Depth-contour artwork (pure CSS) ---------- */
  .map {
    position: absolute;
    inset: 0;
  }
  .contours {
    position: absolute;
    width: 150%;
    aspect-ratio: 1;
    left: -10%;
    top: 22%;
    border-radius: 46% 54% 40% 60% / 55% 42% 58% 45%;
    background:
      repeating-radial-gradient(
        circle at 50% 50%,
        transparent 0 14px,
        rgba(233, 239, 232, .22) 14px 15px
      );
    transform: rotate(-14deg);
  }
  .island {
    position: absolute;
    width: 34%;
    aspect-ratio: 1.25;
    left: 40%;
    top: 47%;
    background: var(--tide);
    border: 1.5px solid var(--foam);
    border-radius: 58% 42% 55% 45% / 48% 60% 40% 52%;
    transform: rotate(18deg);
  }
  .buoy {
    position: absolute;
    left: 63%;
    top: 55%;
    width: 4.5cqw;
    aspect-ratio: 1;
    background: var(--buoy);
    border-radius: 50%;
    box-shadow: 0 0 0 1.2cqw rgba(242, 182, 50, .25);
  }

  /* ---------- Text ---------- */
  .content {
    position: relative;
    height: 100%;
    padding: 11cqw 9cqw 9cqw 12cqw;
    display: flex;
    flex-direction: column;
  }
  .author {
    font-size: 4.2cqw;
    letter-spacing: .14em;
    text-transform: uppercase;
    font-weight: 500;
  }
  .title {
    margin-top: 7cqw;
    font-family: var(--serif);
    font-weight: 800;
    font-size: 15cqw;
    line-height: .92;
    letter-spacing: -.02em;
  }
  .title span { display: block; }
  .title .the {
    font-family: var(--serif);
    font-style: italic;
    font-weight: 400;
    font-size: 7cqw;
    letter-spacing: 0;
    margin-bottom: 2cqw;
  }
  .tagline {
    margin-top: auto;
    max-width: 22ch;
    font-family: var(--serif);
    font-style: italic;
    font-size: 4.6cqw;
    line-height: 1.35;
    color: rgba(233, 239, 232, .85);
  }
  .badge {
    margin-top: 5cqw;
    padding-top: 3cqw;
    border-top: 1px solid rgba(233, 239, 232, .35);
    font-size: 3.4cqw;
    color: rgba(233, 239, 232, .7);
  }
  .badge b { color: var(--buoy); font-weight: 500; }
</style>
</head>
<body>

  <article class="book" aria-label="Book cover: The Salt Cartographer by Mira Halvorsen">
    <div class="map" aria-hidden="true">
      <div class="contours"></div>
      <div class="island"></div>
      <div class="buoy"></div>
    </div>

    <div class="content">
      <p class="author">Mira Halvorsen</p>

      <h1 class="title">
        <span class="the">The</span>
        <span>Salt</span>
        <span>Carto&shy;grapher</span>
      </h1>

      <p class="tagline">She charted every coast but the one she came from.</p>
      <p class="badge"><b>A novel</b> &nbsp;of tides, maps and the people who leave them</p>
    </div>
  </article>

</body>
</html>
~~~

## OUTPUT:

![alt text](<Screenshot 2026-12-08 184359.png>)

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
