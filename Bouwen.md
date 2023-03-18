Het bouwen in code wat best wel makkelijk, ik moest alleen maar een voorbeeld van een link maken, wanner hij word gehooverd en wanner hij gewoon statisch was.





# HTML code van de styleguide

https://github.com/amirdev98/look-and-feel-living-styleguide/blob/main/index.html



# CSS code

https://github.com/amirdev98/look-and-feel-living-styleguide/blob/main/style.css

```css
/* ROOT */
:root {
  --charcoal: #282a35;
  --light-green: #d9eee1;
 
  --light-rose: #f3ecea;
  --light-blue: #96d4d4;

  --magenta: #b9005f;

  --black: #000;
  --white: #fff;

  --nav-color: #fff;
  --header-color: #606EB3;
  --body-color: #fadce8;
}
* {
  margin: 100px;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;

  font-family: "Roboto", sans-serif;
}




body {
  background-color: var(--body-color);
  display: grid-col 1fr, 1fr;
}
```