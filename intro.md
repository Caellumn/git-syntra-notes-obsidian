typescript --> yes
es ling --> yes
tailwind --> yes
src --> yes
app router --> yes
turbopack  --> yes 
import alias --> no

goed kijken of documentatie op app of page router staat
![[Pasted image 20250516141921.png]]
## pages routers 
pagina namen werken op basis van file names


app routers
folder based routing

about
	page.tsx

contact-us
	page.tsx



clean up 
page.tsc  leegmaken
global.css leegmaken
layout.tsxleegmaken


## basic setup

### layout basic setup
```tsx

const RootLayout = ({ children }: { children: React.ReactNode }) => {

  return (

    <html>

      <body>{children}</body>

    </html>

  );

};

export default RootLayout;
```

### page basic setup

```tsx

const page = () => {

  return (

    <>

      <h1>Home</h1>

      <p>we are home page</p>

      <p>we are home page</p>

      <p>we are home page</p>

      <p>we are home page</p>

      <p>we are home page</p>

    </>

  );

};

export default page;
```