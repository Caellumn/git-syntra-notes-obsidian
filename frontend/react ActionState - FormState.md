


## useActionState
kan aleen maar in een client component

useActionstate verwacht 2 argumenten eerste de functie en dan de initial state

```ts


type Message = {
typ:string,
message:string
}


const initState:Message ={type:"" ,message:""}
useActionState(handleAddAction,initState )
const [message,action,isPending] = useActionState(handleAdd,initState)


```


## useFormState

```ts
"use client"

const TodoRemoveButton = () => {
const {pending} = useFormStatus()
return (
<Button
	variant="somethin"
	size ="icon"
	disabled = {pending}
	classname:"something"
	>
)
{pending ?<LoaderPinwheel /> : <Thrash2 className="something"}
}
```

connectdb.ts
de conectie hier maken
en die gebruiken we in de queries.ts

queries.ts

alle queies geven een Promise alles behalve de GET geeft void 


 1 get all 
	export const getAllTodos = async () :Promise =>{
		try{
			const conn = await connect();
			const [rows] = await.conn.query("SELECT* FROM todo")
			return rows;
		} catch (error){
			throw error
		}
	},
		["todos"],
		{tags["todos"]}

	
 2 post
 INSERT SQL
 3 toggle
 TOGGLE SQL 
4 delete

DELETE SQL

server actions

add
toggle
delete

app/api/todos /routets
exports a get function that uses getAll

enkel de get steek je in de route.ts 

## route.ts



## types
onderscheid maken tussen types voor database of applicatie

export interface TodoDB extends RowDataPacket  {
id:number,
task:string,
checked:number
}

export type Todo = {
id:number,
task:string
checked:boolean
}

door in querries op [rows] te mappen en uit te spreiden kan je de checked:boolean omvormen tot een true false
door checked te vergeljken met 1 pakken we alles van todoDB over naar type todo door alles de checked true of false te laten zetten

return rows.map((r)=> ({...r,checked: r.checked  == =1 }))



## nu onze routes.ts


```ts

import {NextRespone} from "next/server"
import {getAllTodos} from "./queries"

export async funtion GET(){
try{
const todos = await getAllTodos();
return NextResponse.json(todos),{status:200};
} catch (error){
return NextResponse.json({
error:error instanceof Error ? error.message : "unkown error"
}, {status:500})
;}
}
```

## serveractions.ts


```ts
"use server" //dit erbij zetten anders doet hij dit in de client en werkt het niet
export async function handleAddAction (initialState: fd:FormData):Promise<> {
const task = fd.task("task) as string;
if{(task.trim().length ===0)
return {type "error", message: "task mag niet leeg zijn"}
}

if (task.trim().length>100){
return {
type"error
,message:"task mag ni langer dan 100 karakters zijn eh kut!"
}
const vuilewoorden :['dirty','Filthy','Shit'];
return {type:"error",message:"ni vloeken eh kut"}
}
await addTodo(task)
}

//geeft niets terug werkt met useFormStatus
//geeft enkel pending terug
export async function handleToggleAction (fd:FormData):Promise<void> {

}


//geeft niets terug werkt met useFormStatus
//geeft enkel pending terug
//deleteTodo is fan de queries
export async function handleDeleteAction (fd:FormData):Promise<void> {
	const id = fd.get('id') as string:
	await deleteTodo(Number(id));
	//revalidate the tags zodat we live update krijgen
}

```


voor de delete knop

zet een form rond de knop
met als action handleToggleAction

```ts

//importeer de handleRemove van de queries
<form action ={handleToggleAction}>
<input type "hidden" name="id" value="1"/>
<button/>
</form>
```

voor de toggle

```ts
// importeer de handleToggle van de queries

<form action ={handleHandleAction}>
<input type "hidden" name="id" value="1"/> //input type hidden zodat we de id kunnen vinden
<button/>
</form>
```


## summary
db connect maken
queries maken
verschil zetten in types tussen db type en client type
in routet.ts de get function 
server actions functions maken voor de functies te maken die we gebruiken in de components/buttons

form maken rond de buttons
hidden input maken zodat we id kunnen binnenkrijgen.

zeker de actions gebruiken in de forms


de buttons steeks je allemaal in aparte componenten
zodat alles server side blijft maar de buttons client side werken

