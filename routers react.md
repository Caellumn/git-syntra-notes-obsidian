
layout folders 
src
	assets
		react.svg
	compontents
		layout.tsx
	pages
		About.tsx
		Detail.tsx
		Home.tsx
		Products.tsx
	styles
		css file
	types
		Product.d.ts
	app.tsx
	helpers.ts
	main.tsx
	vite-env.d.ts
### in main 
app wrappen in browserouter
```tsx
import { BrowserRouter } from "react-router";

 <BrowserRouter>
      <App />
    </BrowserRouter>
```

### app.tsx
importeer de pages en Route, routes
wrap the pages in routes
```tsx
import About from "./pages/About";
import Home from "./pages/Home";
import Products from "./pages/Products";
import { Route, Routes } from "react-router";
```

```tsx
	  <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/products" element={<Products />} />
      </Routes>
```
 
### layout component
maak een component dat de standaard layout geeft
en bevat de children
de children typeren als ReactNode

en in de app.tsx the layout wrappen rond Routes!

### maak een helpers file
```ts
import slugify from "slugify";

export const fetcher = (url: string) => fetch(url).then((res) => res.json());

export const slugit = (str: string) => slugify(str, { lower: true });
```
### products component
maak een rafce
importeer volgende 
```tsx
import useSwr from "swr";
import { fetcher } from "../helpers";
import { Link } from "react-router";
import { Product } from "../types/Product";
import { slugit } from "../helpers";
```

Link zorgt ervoor dat de a tags niet meer refreshen let op dat we href aanpassen naar to

```tsx
const Products = () => {
  const {
    data: products,
    error,
  } = useSwr<Product[]>("https://fakestoreapi.com/products", fetcher);
  console.log(products);

  if (error) return <p>{error.message}</p>;
  if (!products) return;
  const prodList = products.map((product) => {
    return (
      <li key={product.id}>
        <Link to={`/products/${product.id}/${slugit(product.title)}`}>
          <div className="img-container">
            <img src={product.image} alt="" />
          </div>
          <p>{product.title}</p>
        </Link>
      </li>
    );
  });
  return (
    <>
      <h1>Products</h1>
      <ul className="products">{prodList}</ul>
    </>
  );
};

export default Products;
```

### detail.tsx
maak een component detail.tsx aan 
doe een rafce
importeer 
```tsx
import { useParams } from "react-router";
import useSwr from "swr";
import { fetcher } from "../helpers";
import { Product } from "../types/Product";
```

```tsx
const Detail = () => {
  const { id } = useParams();

  const { data: product, error } = useSwr<Product>(
    `https://fakestoreapi.com/products/${id}`,
    fetcher
  );

  if (error) return <p>{error.message}</p>;
  if (!product) return;
  return (
    <div className="product-detail">
      <h1>{product.title}</h1>
      <p>{product.description}</p>
      <div className="img-container">
        <img src={product.image} alt="" />
      </div>
    </div>
  );
  
};

export default Detail;

// product?.title het vraagteken zegt als title niet bestaat stop hier dit noemt optional chaining

```