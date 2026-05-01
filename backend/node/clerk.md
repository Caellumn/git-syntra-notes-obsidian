npx create-nodepress

https://clerk.com/docs/quickstarts/express
api keys kan je kiezen in de dropdown men u van bestaande projects

server.ts
import { clerkMiddleware, requireAuth } from "@clerk/express";

bij //routes in server.ts hello world aanpassen
app.use("/api", requireAuth(), testRoutes);


