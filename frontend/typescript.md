#typescript
npx tsc --init

package.json
zet bij scripts
"prestart": "tsc",
"start": "node src/add.js",
"poststart": "echo\"goodbye\"",