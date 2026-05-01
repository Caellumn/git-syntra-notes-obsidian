
#nodejs #api #mongoose #mongodb


npx create-nodepress (maakt een folder met de instellingen die je kiest)

## .Env
 ga naar je .env en haal je PORT= 3000 eruit

## Server.ts
bij server.ts ondertaande if toevoegen boven await mongoose.connect.... en het " ! " weghalen achter MONGO_URI zodat je onderstaande krijgt of je copy paste waar je zin in hebt
 ```TS
  if (!process.env.MONGO_URI) {
    throw new Error("Missing MONGO_URI environment variable in .env file");
  }
  await mongoose.connect(process.env.MONGO_URI);
```

verander app.use("/api",testroutes naar het volgende) (hangt af van wat je wilt maken)
hier hebben /events en testRoutes naar eventRoutes aangepast

```tsx
app.use("/api/events", eventRoutes);
```


bij import todoRoutes verander je naar een andere prefext bv "eventRoutes" doe dit met f2 en alle symbolen zijn aangepast pas dan ook de from aan en hernoem de exampleroutes naar een andere prefix eventRoutes.ts in dit geval
```ts
import eventRoutes from "./routes/eventRoutes";
```
ga dan naar de routes file

## Routes
de hello world route verwijder die
verander pas dan de routes aan hangt af wat je nodig hebt maar hier een vb
```ts
//todos of in dit geval events mag weg omdat we dit al bij server.ts hebben aangepast
router
  .get("/", getTodos)
  .post("/", addTodo)
  .patch("/:id", updateTodo);
```
dan de controller pas je ook al aan naar eventController
```ts
../controllers/eventController // dit was exampleController
//als het niet werkt pas de file aan rechts pas het dan nog eens aan
```
## Controllers
nu je exampleController heb taangepast verwijder de hello world functie 
pas lijn 
 ook aan in dit geval zoals hier onder voor events
```ts
import { Event } from "../models/EventModel";
```

## Model
pas alles aan zoals gevraagd van het model en alle benamingen 
	1.todo schema -->eventSchema
	2. het model
	3. en onderaan de export ook aanpassen waar nodig

## back to controllers
pas nu de functies indien je ze kan hergebruiken aan dwz
de naam van de functies en alle variablen die je moet aanpassen zie functies bij de eventRoutes voor de naam van de functie indien je die hier al hebt aangepast of benoemd

als er een const gedestructured is moet je de naam overnemen van de Model dus check zeker je Model na!!!
Alle required moeten hier in gestoken worden degene met een default value hoeven niet persee
en de niet required hoeven hier niet in maar het is wel good practice omdat het meestal wel te doen omdat het duidelijker is je kan altijd bijn non-required properties een default value geven voor zeker te zijn.
maak extra functies waar nodig
bij meerde modellen herhaal maak meerdere controllers

```ts
export const addEvent = async (req: Request, res: Response) => {
  try {
    const { name, date, location } = req.body;
    const event = await Event.create({ name, date, location });
    res.status(201).json(event);
  } catch (error: unknown) {
    if (error instanceof ValidationError) {
      res.status(400).json({ message: error.message });
    } else if (error instanceof Error) {
      res.status(500).json({ message: error.message });
    } else {
      res.status(500).json({ message: "Something went wrong" });
    }
  }
};
```
![[Pasted image 20250130232953.png]]

### filters with mongodb / querries via url
maak een req.query met een min en max bv prijs
```ts
  const { minPrijs, maxPrijs } = req.query;
```
maak dan een minimum en max en zet die om in een nummer

```ts
 const min = minPrijs ? Number(minPrijs) : 0;
 const max = maxPrijs ? Number(maxPrijs) : Infinity;
```

maak dan een const zoals altijd voor await Auto.find (auto hangt af van je model)
$gte staat voor greater then en $lte staat voor lesser then
dit gaan onze get parameters worden (zoals in de eerste lessen php)
```ts
const autos = await Auto.find({ prijs: { $gte: min, $lte: max } });
```

pas je routes ook aan dus bv 
```ts
.get("/prijs", getVehiclesByPriceRange);
```
dit zou er dan zo in totaal moeten uitzien 
dus bv http://localhost:3000/api/voertuig/prijs?minPrijs=500&maxPrijs=20000
geeft dan alle voertuigen tussen de 500 en 20000 
zie link voor meer info over db querries
https://www.mongodb.com/docs/manual/reference/operator/query/gte/

```ts
export const getVehiclesByPriceRange = async (req: Request, res: Response) => {
  try {
    const { minPrijs, maxPrijs } = req.query;
    const min = minPrijs ? Number(minPrijs) : 0;
    const max = maxPrijs ? Number(maxPrijs) : Infinity;
    const autos = await Auto.find({ prijs: { $gte: min, $lte: max } });
    res.status(200).json(autos);
  } catch (error: unknown) {
    if (error instanceof Error) {
      res.status(500).json({ message: error.message });
    } else {
      res.status(500).json({ message: "Something went wrong" });
    }
  }
};
```

### creating pagination
we maken een let wat de variabelen kunnen veranderen 
page is de hoeveelste pagina en limit hoeveel we gaan naten zien per pagina.
maak 2 variabelen aan pageNumber limitNumber (kan iets anders zijn maar dtt is wel duidelijk op zich)
skip is het aantal paginas berekenen 
JS rekent 0 als falsy en gaat dan naar default page 1.
dus maw.
http://localhost:3000/api/voertuig?page=0&limit=1
is hetzelfde als
http://localhost:3000/api/voertuig?page=1&limit=1
```ts
export const getAllVehicles = async (req: Request, res: Response) => {
  try 
    let { page, limit } = req.query;
    const pageNumber = Number(page) || 1;
    const limitNumber = Number(limit) || 10;
    const skip = (pageNumber - 1) * limitNumber;
    const autos = await Auto.find().skip(skip).limit(limitNumber);
    const total = await Auto.countDocuments();
    res.status(200).json({
      total, //totaal aantal vooertuigen
      page: pageNumber, //de huidige pagina
      totalPages: Math.ceil(total / limitNumber),//totaal aantal paginas
      vehicles: autos, //de voertuigen voor deze pagina
    });
  } catch (error: unknown) {
    if (error instanceof Error) {
      res.status(500).json({ message: error.message });
    } else {
      res.status(500).json({ message: "Something went wrong" });
    }
  }
};
```
we kunnen nog een stapje verder gaan voor de frontend het wat makkelijker te maken
als we const pageNumber en limitNumber aanpassen kan de gebruiker nog altijd de juiste url krijgen ook al forceert hij pagina 0
dus als je bovenstaande Pagenumber en limitNumber vervangt met onderstaande is de code veel beter voor de gebruiker.

Math.min kan je NIET gebruiken dit geeft het resultaat dat je altijd op pagina 1 uitkomt
```ts
const pageNumber = Math.max(Number(page) || 1, 1);
const limitNumber = Math.max(Number(limit) || 10, 1);
```

## back to Routes
pas de file exampleRoutes aan naar wat je nodig hebt
pas daar de nodige imports aan en maak de routes
bij meerdere controllers maak extra route files aan
## back to .env
check zeker dat bij MONGO_URI de laatste / aangepast naar de naam van de databank die je wilt

## database ready to launch
npm run dev en je database zou moeten aangemaakt zijn / connected bij mongo db compass local

## mongodbcompass
open mongo db en connect met local
daar zou je de nieuwe db moeten zien indien probeer te refreshen
ga naar je nieuwe db en geef data in (zie foto hieronder)
ga dan naar localhost:3000/api/events (of wat je ook hebt gepakt)
dan zou je je data moeten zien in de browser
![[Pasted image 20250131000435.png]]


## Back to vs code
check zeker je Routes en zie welke get parameters je moet meegeven
ga naar thunderclient / postman en test alles uit

## Time to swagger 
https://www.npmjs.com/package/swagger-ui-express
==hierboven is de link korte shortcut hieronder==
npm i swagger-ui-express swagger-jsdoc @types/swagger-ui-express @types/swagger-jsdoc
server opnieuw opstarten

maak een swagger.ts file aan in src

en schrijf daar  daar het volgende onderstaande code block in
process.env.NODE_ENV  is om te kiezen tussen de 2 servers development of production server
daarna is er ook een object na de array met components
normaal set je hier ook security schema maar dat hebben wij niet dus zetten we ineens
schemas

schemas = een object met daarin je Model (in dit geval Event).
Event = een object met daar in properties
properties =  een object met daarin dan alle properties dat een "event" in ons geval kan hebben
om te zien welke properties er allemaal zijn zoek een "event" die je hebt ingegeven via postman/thunderclient, daar kan je alle properties zien
Error moet je ook definieren
na components zetten we tags
en na definition zetten apis --> is voor te zeggen waar swagger allemaal moet zoeken en op deze manier zeggen we zoek in alle files
```ts
import swaggerJSDoc from "swagger-jsdoc";

  

const options = {
  definition: {
    openapi: "3.0.0",
    info: {
      title: "Event API",
      version: "1.0.0",
      description: "API documentation for Event API",
    },
    servers: [
      process.env.NODE_ENV !== "production"
        ? {
            url: "http://localhost:3000/api/",
            description: "dev server",
          }
        : {
            url: "https://event-api.onrender.com/api/",
            description: "production server",
          },
    ],
    components: {
      schemas: {
        Event: {
          type: "object",
          properties: {
            _id: { type: "string" },
            name: { type: "string" },
            date: { type: "string" },
            location: { type: "string" },
            description: { type: "string" },
            isFree: { type: "boolean" },
            createdAt: { type: "string" },
            updatedAt: { type: "string" },
          },
        },
        Error: {
          type: "object",
          properties: {
            message: { type: "string" },
          },
        },
      },
    },
    tags: [{ name: "Events", description: "Endpoints for events" }],
  },
  apis: ["**/*.ts"]
}
export const swaggerSpec = swaggerJSDoc(options);
```

1u33 verder kijken
## back to server.ts

importeer in server.ts onderstaande
```tsx
import swaggerui from "swagger-ui-express";
import { specs } from "./swagger";
```

bij routes zet het volgende (nog steeds in het server.ts doc)
swaggerUi.serve is meegeven dat hij het mag uitvoeren
swaggerUi.setup(specs) is meegeven hoe hij het moet aanpassen aan de hand van de specs die we net hebben gemaakt in het document swagger.ts
```tsx
app.use("/api-docs", swaggerUi.serve, swaggerUi.setup(specs));
```

na dit check of de server aan staat en geef in de browser:
http://localhost:3000/api-docs/
Dit zou onderstaande moeten weergeven.
![[Pasted image 20250131205635.png]]


## Let's swagger those routes

onder const router maken we de jsdocs op /** maakt het start en eindpund van de jsdocs
dit ziet er dan zo uit /** */

dit is eigenlijk hoe swagger geinterpreteerd moet worden zie document swagger.ts
servers & components is een array met verschillende objecten 
je moet altijd de lijnen dieper zetten als ze ergens in zitten 
```tsx
/**
* @swagger 
* /events    (zeggen waar het is api/ moet niet zie eerdere documentatie swagger)
*   get (zie dat get verder van het * staat tov events dat is omdat get IN events zit dus met tab werken)
*   get:
*    summary: Get all events
*    tags: [Events] (zie tags swagger.ts)
*    responses:
*      200:
*        description: A list of all events
*        content:
*          application/json:
*            schema:
*              type: array
*              items:
*                $ref: '#/components/schemas/Event'
(bovenstaande lijn refereert naar het schema deel components dan schemas en dan het object Event) te vinden in swagger.ts
*       500:    (zie dat deze op dezelfde hoogte staat als 200)
*description: Server error
*        content:
*          application/json:
*            schema:
*              $ref: '#/components/schemas/Error'
*  post:
*    summary: Create a new event
*    tags: [Events]
*    requestBody:
*      required: true
*      content:
*        application/json:
*          schema:
*            type: object
*            required:
*              - name
*              - date
*              - location
*            properties:
*              name:
*                type: string
*              date:
*                type: string
*                format: date
*              location:
*                type: string
*    responses:
*      201:
*        description: Event created successfully
*        content:
*          application/json:
*            schema:
*              $ref: '#/components/schemas/Event'
*      400:
*        description: Bad request
*        content:
*          application/json:
*            schema:
*              $ref: '#/components/schemas/Error'
*      500:
*        description: Server error
*        content:
*          application/json:
*            schema:
*              $ref: '#/components/schemas/Error'
*
* /events/{id}:
*  get:
*    summary: Get an event by id
*    tags: [Events]
*    parameters:
*      - in: path  (wilt zeggen in de url)
*        name: id
*        required: true (verplicht in de url)
*        schema:
*          type: string
*    responses:
*      200:
*        description: Event found successfully
*        content:
*          application/json:
*            schema:
*              $ref: '#/components/schemas/Event'
*      500:
*        description: Server error
*        content:
*          application/json:
*            schema:
*              $ref: '#/components/schemas/Error'
```
alles zou dan moeten werken op localhost:300/api-docs/



## DB maken op MongoDB
surf naar www.mongodb.com
log in 
en maak een DB aan let op dat je network access op 0.0.0.0 staat.
-->networkaccess in sidebar links --> add ip adress --> allow everywhere
kopier het paswoord en plak het ergens bv je .env 
daarna krijg je nog de kans om een link te kopieren beginnend met mongodb+srv....
kopier die copy paste je paswoord daar in 
na mongodb.net/ vul je de naam van je databank in 

### Back to compass
klik op de plus
en plak de nieuwe link in het veld
geef een naam optineel een kleur en klik op save & connect
![[Pasted image 20250201012352.png]]

### terug naar .env
geef de originele MONGO_URI  een andere naam
en geef de link van mongo db nu de naam MONGO_URI (zie hieronder)
![[Pasted image 20250201012923.png]]
sluit de server af en start hem terug op. 
surf naar localhost:3000/api-docs  en voeg een "event" toe
zet je applicatie via de terminal in vs studio af en start hem terug toe
als alles goed is zou in compass na de DB te refreshen een extra table toegevoegd moeten zijn
zet nu je .env als voordien en sluit je server/app af en push alles naar github
![[Pasted image 20250201013637.png]]


## render
surf naar www.render.com
klik op dashboard en log in met github-account
klik op "+ Add New" --> Web Service
kies je project en click op connect (is altijd gesorteerd van oud naar nieuw van de laatste commit)
![[Pasted image 20250201014324.png]]
bij Language --> Node
bij branch --> Main
Root Directory mag je leeg laten
start command --> npm run build && npm start (dit komt van de package.json)

bij Environment Variables 
copy paste je de volledige mongo uri live  en haal je live weg nada je geplakt hebt
zodat enkel nog MONGO_URI blijft staan
![[Pasted image 20250201014822.png]]
klik op deploy
### validation

#### .env
De .env file gaan we aanpassen naar onderstaande.

	1. PORT kennen we van vorige hoofdstukken
	2. MONGO_uri kennen we van vorige hoofdstukken
	3.
	4.NODE_ENV laten weten in welke environment dat we zitten
		er zijn 4 environments
			* development --> het ontwikkelen van een project
			* production --> live versie van het project
			* test --> testing databases and disables onnodige logging
			* staging --> pre-production testing het nabootsen van production voor                we live gaan

```ts
import "dotenv/config";
  
export const PORT = process.env.PORT || 3000;
export const MONGO_URI = process.env.MONGO_URI;
export const JWT_SECRET = process.env.JWT_SECRET; // de json webtoken
export const NODE_ENV = process.env.NODE_ENV || "development"; // zeggen in welke environment we zitten met default op development

if (!MONGO_URI || !JWT_SECRET) {
  throw new Error("Missing environment variables");
}//indien mongo url of jsonwebtoken niet aanwezig zijn krijgen we een error
```

#### userModel
	1.importeer mongoose
	2.import validator (nieuwe stap)
	3.maak een schema
	4.exporteer het model
hieronder is een voorbeeld van een user model met favorites
wat nieuw is, is dat we validator gebruiken, dit is een npm package voor meer info zie link beneden.
bij email hebben we validate gebruikt 'validator.isEmail'
 is de manier om te checken of de email wel degelijk een email is, voor meer info zie link hier onder 
 npm link validator --> https://www.npmjs.com/package/validator


```ts
import mongoose from "mongoose";
import validator from "validator"; //nieuw
const userSchema = new mongoose.Schema(
  {
    name: {
      type: String,
      required: true,
      trim: true,
    },
    email: {
      type: String,
      required: true,
      trim: true,
      unique: true,
      lowercase: true, //nieuw
      validate: [validator.isEmail, "Please provide a valid email"], //nieuw
    },
    password: {
      type: String,
      required: true,
    },
    avatar: {
      type: String,
      required: false,
      default:      "https://greekherald.com.au/wp-content/uploads/2020/07/default-avatar.png",
    },
    favorites: {
      type: [mongoose.Types.ObjectId],
      ref: "Vehicle",
      required: false,
      default: [],
    },
  },
  {
    timestamps: true,
  }
);

export const User = mongoose.model("User", userSchema);
```


#### authController
Maak een controller indien deze nog niet gemaakt is genaamd "authController".

Dit is de controller waar we users gaan aanmaken-inloggen-uitloggen- paswoorden hashen
We zetten dit niet in de userController (die we nog moeten maken) omdat dit alles met auhtenticatie te maken heeft. (register/login/logout)


###### imports
Zoals bij elke controller importeren we de standaard (req,res) van express  en een model.
Nu we authentication gaan doen gaan we extra packages instaleren om het ons makkelijker te maken.
instaleer deze packages met deze commands (documentatie zie links)
	1. npm i jsonwebtoken @types/jsonwebtoken --> https://www.npmjs.com/package/jsonwebtoken
	2. npm i cookie-parser @types/cookie-parser --> https://www.npmjs.com/package/cookie-parser
	3. npm i bcrypt @tpes/bcrypt -->https://www.npmjs.com/package/bcrypt
je imports zouden er dan zo moeten uitzien

```ts
import { Request, Response } from "express";
import { User } from "../models/userModel";
import bcrypt from "bcrypt";
import jwt from "jsonwebtoken";
import { JWT_SECRET, NODE_ENV } from "../config/env";
import validator from "validator";
```

###### login

We maken de standaard geëxporteerde functie (bv register)
wat heeft een register nodig zetten we in de req.body
the bare minimum is naam,email,password als je meer wilt zoals bv adress moet je dit deffinieren in je model/ req.body maar we houden het hier op de bare minimum.

Wat we ons moeten afvragen is "bestaat deze user al ?"
om te zoeken moeten we een user kunnen vinden, 
hier moet de functie op wachten dus is het await User.findeOne({email}) 
we zoeken 1 email op in de tabel met emails omdat dit altijd uniek is.
daarna kunnen we via een if statement vragen of deze bestaat.


```ts
export const register = async (req: Request, res: Response) => {
  try {
	const { name, email, password } = req.body;

const user = await User.findOne({ email });

    if (user) {
      res.status(403).json({ message: "User already exists" });
      return;
    }

} catch (error: unknown) {
    if (error instanceof Error) {
      res.status(500).json({ message: error.message });
    } else {
      res.status(500).json({ message: "Something went wrong" });
    }
  }
```

###### passwoord req + hashing
Nu we weten dat een user gemaakt kan worden gaan we het de min-requirement voor het passwoord definiëren via validator en daarna hashen met bcrypt
met validator kunnen we makkelijk weergeven wat de min-requirements zijn voor ons passwoord
dit is hoe je met validator parameters kan geven, er zijn nog meerdere parameters (zie link hierboven voor meer info)

```ts
 const isStrongPassword = validator.isStrongPassword(password, {
      minLength: 10,
      minLowercase: 1,
      minUppercase: 1,
      minNumbers: 1,
      minSymbols: 1,
    });
```

Om te het passwoord dat de gebruiker heeft meegegeven te hashen gaan we bcrypt gebruiken
dit is vrij simpel  zoals je hieronder kan zien (eerste regel code)
daarna geven we mee als het geen sterk paswoord is dat we een foutmelding geven (if statement)
```ts
const hashedPassword = await bcrypt.hash(password, 10);
    if (!isStrongPassword) {
      res.status(403).json({ message: "Password is not strong enough" });
      return;
    }
```

als alles goed is zou je onderstaande moeten hebben
```ts
export const register = async (req: Request, res: Response) => {
  try {
	const { name, email, password } = req.body;

const user = await User.findOne({ email });

    if (user) {
      res.status(403).json({ message: "User already exists" });
      return;
    }
	 const isStrongPassword = validator.isStrongPassword(password, {
      minLength: 10,
      minLowercase: 1,
      minUppercase: 1,
      minNumbers: 1,
      minSymbols: 1,
    });

    const hashedPassword = await bcrypt.hash(password, 10);

    if (!isStrongPassword) {
      res.status(403).json({ message: "Password is not strong enough" });
      return;
    }
} catch (error: unknown) {
    if (error instanceof Error) {
      res.status(500).json({ message: error.message });
    } else {
      res.status(500).json({ message: "Something went wrong" });
    }
  }
```

bij de variable "user" zit het **NIET gehashte password** dit moeten we aanpassen
dus we maken een "nieuwe" user aan dat we aan de databank gaan meegeven met het gehashte paswoord.

er zijn 2 manieren
1. waar je specifiek meegeeft wat je nodig hebt of 
2. via de spread operator.

```ts
manier 1...
const newUser = await User.create({
      name,
      email,
      password: hashedPassword,
    });
manier 2...
        const newUser = awaitUser.create({...req.body,password:hashedPassword}); 
```

###### cookies ![[Pasted image 20250211011007.png|50]] and token ![[Pasted image 20250211010525.png|50]]

Om een login te registreren gebruiken we cookies en een token
in het kort we steken een token in een "server" cookie
nu de nieuwe user geregistreerd is kunnen

we maken een variablen "token" waar we de id van mongo DB en het mailadress insteken hier komt onze .env variable jwt_secret te pas we geven ook een waarde toe hoe lang hij geldig is.
boven "token" stellen we ons de vragen indien geen JWT_SECRET aanwezig geven we een foutmelding.

daarna geven we als respons een cookie die geven we de naam token en token als variablen met parameters max age is in miliseconden uitgedrukt.

daarna geven we een object terug zonder passwoord aangezien dit gevoelige info is "const userOBj" in dit geval als voorbeeld

als alles goed is kan je nu een res.status 201 terug geven.
```ts
 if (!JWT_SECRET) {
      res.status(500).json({ message: "JWT_SECRET is not defined" });
      return;
    }

    const token = jwt.sign(
      { _id: newUser._id, email: newUser.email },
      process.env.JWT_SECRET as string,
      { expiresIn: "1d" }
    );

    res.cookie("token", token, {
      maxAge: 1000 * 60 * 60 * 24,
      httpOnly: true,
      secure: NODE_ENV === "production" ? true : false,
      sameSite: "lax",
    });

    const userObj = {
      _id: newUser._id,
      name: newUser.name,
      email: newUser.email,
      avatar: newUser.avatar,
    };

    res.status(201).json({ status: "success", data: userObj })
```

hieronder de volledige code 

```ts

export const register = async (req: Request, res: Response) => {
  try {
    // name,email,password van body
    const { name, email, password } = req.body;
    // bestaat deze gebruiker al?
    const user = await User.findOne({ email });
    if (user) {
      res.status(403).json({ message: "User already exists" });
      return;
    }
    const isStrongPassword = validator.isStrongPassword(password, {
      minLength: 10,
      minLowercase: 1,
      minUppercase: 1,
      minNumbers: 1,
      minSymbols: 1,
    });

    const hashedPassword = await bcrypt.hash(password, 10);
    if (!isStrongPassword) {
      res.status(403).json({ message: "Password is not strong enough" });
      return;
    }
    const newUser = await User.create({
      name,
      email,
      password: hashedPassword,
    });
    //    const newUser = awaitUser.create({...req.body,password:hashedPassword}); dit is ook een manier

    if (!JWT_SECRET) {
      res.status(500).json({ message: "JWT_SECRET is not defined" });
      return;
    }

    const token = jwt.sign(
      { _id: newUser._id, email: newUser.email },
      process.env.JWT_SECRET as string,
      { expiresIn: "1d" }
    );
	1. 
    res.cookie("token", token, {
      maxAge: 1000 * 60 * 60 * 24,
      httpOnly: true,
      secure: NODE_ENV === "production" ? true : false,
      sameSite: "lax",
    });
    const userObj = {
      _id: newUser._id,
      name: newUser.name,
      email: newUser.email,
      avatar: newUser.avatar,
    };

    res.status(201).json({ status: "success", data: userObj });
  } catch (error: unknown) {
    if (error instanceof Error) {
      res.status(500).json({ message: error.message });
    } else {
      res.status(500).json({ message: "Something went wrong" });
    }
  }
};
```


##### login

We maken terug een standaard gexporteerde functie voor de login.
wat hebben we nodig als we inloggen email/gebruikersnaam en een passwoord.
dus dit hebben we dan dan ook in de body nodig.
Dan zoeken we we op de email/gebruikersnaam omdat deze uniek moet zijn.
en steken we die in de variabele user.
daarna checken we of er een user is al dan of niet indien geen user geven we een status 404 weer

```ts
export const login = async (req: Request, res: Response) => {
  try {
    const { email, password } = req.body;
    
    const user = await User.findOne({ email });

    if (!user) {
      res.status(404).json({ message: "user does not exist" });
      return;
    }
  
  } catch (error: unknown) {
    if (error instanceof Error) {
      res.status(500).json({ message: error.message });
    } else {
      res.status(500).json({ message: "Something went wrong" });
    }
  }
};
```

daarna moeten we het passwoord ontcijferen 
dit kunnen we ook met bcrypt.compare
indien 

```ts 
export const login = async (req: Request, res: Response) => {
  try {
    const { email, password } = req.body;
    await User.findOne({ email });
    const user = await User.findOne({ email });

    if (!user) {
      res.status(404).json({ message: "user does not exist" });
      return;
    }
  
    const isValid = await bcrypt.compare(password, user.password);

    if (!isValid) {
      res.status(401).json({ message: "Unauthorized" });
      return;
    }
  
    if (!JWT_SECRET) {
      res.status(500).json({ message: "JWT_SECRET is not defined" });
      return;
    }

    const token = jwt.sign(
      {
        _id: user._id,
        email: user.email,
      },
      JWT_SECRET as string,
      { expiresIn: "1d" }
    );

    res.cookie("token", token, {
      maxAge: 1000 * 60 * 60 * 24,
      httpOnly: true,
      secure: NODE_ENV === "production" ? true : false,
      sameSite: "lax",
    });

    const userObj = {
      _id: user._id,
      name: user.name,
      email: user.email,
      avatar: user.avatar,
    };

  

    res.status(200).json({ status: "success", data: userObj });
  } catch (error: unknown) {
    if (error instanceof Error) {
      res.status(500).json({ message: error.message });
    } else {
      res.status(500).json({ message: "Something went wrong" });
    }
  }
};
```

##### logout






#### userController
Maak een controller indien deze nog niet gemaakt is genaamd "userController.ts".

zoals bij de vorige stap controllers import onderstaande

```ts
import { Request, Response } from "express";
import { User } from "../models/userModel";
```









