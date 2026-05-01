## zonder vite
ga naar https://tailwindcss.com/docs/installation/using-vite
en volg de stappen van de site

maak een css folder
tailwind.css file
@tailwind base;  === basis layer
@tailwind components; === containers 
@tailwind utilities; === al de rest

zet wat css in de file en run volgend commando in de terminal

npx tailwindcss-cli build css/tailwind.css -o build/tailwind.css

nu is er een folder "build" met tailwind.css file
door control + clik op de @tailwind te klikken kom je op de juiste plek in de build folder

## met vite
start een file met vite
npm i -D tailwindcss postcss autoprefixer vite
npx tailwindcss init -p
npm install -D prettier prettier-plugin-tailwindcss (https://tailwindcss.com/blog/automatic-class-sorting-with-prettier)