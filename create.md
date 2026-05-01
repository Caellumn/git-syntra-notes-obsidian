#react #crud #create
```JSX
function submitHandler(e){
e.preventDefault() // geen page refresh
const myFormData = new FormData(e.target)
const value = myFormData.get("name")
const gem = myFormData.get("gemeente")
addFriend(newFriend)
}

function addFriend(str){
//.push werkt niet!!!!
setFriends([...frinds,{id:Math.random().toString(32).substring(2),isNice:true,name:str}]);
}


<form action="" onSubmit={subtmitHandler}  />
<input type="text" name="name"/>
const value = myFormData.get("gemeente")
```