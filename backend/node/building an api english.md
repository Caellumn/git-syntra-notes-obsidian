#nodejs #api #mongoose #mongodb 

open vs code and in the terminal give in the following command

npx create-nodepress (this creates af lder with the settings of your choosing)

## .Env
 go to your .env and remove PORT=3000

## Server.ts
go to the filer server.ts 
at server.ts makean if above await mongoose.connect and remove the "!" behind MONGO-URI so you get below code block or copy paste whatever is your preference
 ```TS
  if (!process.env.MONGO_URI) {
    throw new Error("Missing MONGO_URI environment variable in .env file");
  }
  await mongoose.connect(process.env.MONGO_URI);
```

change app.use("/api",testroutes to the following) (depends on what you want to create)
here we have /events and changed testRoutes to eventRoutes

```tsx
app.use("/api/events", eventRoutes);
```


at import todoRoutes you change the prefix fe "eventRoutes" doe this with f2 and all symbols will be adjusted as well. change then the from as well and rename exampleroutes to another prefix eventRoutes in this case
```ts
import eventRoutes from "./routes/eventRoutes";
```
then go to the routes file