5 pijlers
	1. database
	2. authenticatie
	3. storage
	4. edge functions (zorgt ervoor dat iemand uit america niet van een server van zaventem data moet ophalen)
	5. realtime

om json token mee te geven
ga naar settings --> data api

## generate types

1. npx supabase init (alles van deno no antwoorden)


2. (nog aan te passen)
	npx supabase gen types typescript --project-id "dbnscbupdpgjnsvwqdiy" --schema public > database.types.ts
	dit maakt een file aan in de root van de pagina "project id aan te passen
	project id te vinden op supabase
	project settings --> General --> project ID
	  2.b indien dit niet werkt door access token
		 npx supabase login en herhaal vorige stap

https://avatar.iran.liara.run


