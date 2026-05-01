#react #javascript #destructure #clsx
npm i clsx

import clsx from "clsx"

de eerste const waar alles destructured is wilt eigenlijk zeggen
we destructruen props met ...rest
we halen daar children, classname uit zodat we deze apart kunnen gebruiken
de const classes geeft een standaard aan className
je kan ook in standaard text geven in de {}
```js
import clsx from "clsx";
export default function Link(props) {
    const {children = "some text", className,...rest} = props;
    const classes = clsx("ui-link", className)
;
    return <a className={classes} {...rest}>{children}</a>;
}
```