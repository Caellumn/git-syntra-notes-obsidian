maak een component
bv UserPosts
--> rafce
ook een component userAlbums
--> rafce
en ook een component userMap
--> rafce

codeer wat hard geceerde dat

app.tsx
 de post/albums/kaart zijn niet de kinderen van layout om te redneeren
 die moeten gerenderd worden in users
<Layout>
<Route path="users/:id etc.... maar >
	RoutePath="post" element={<userPosts/>}/>
	RoutePath="albums" element={<userAlbums/>}/>
	RoutePath="kaart" element={<userMap/>}/>
</Route>
</Layout>


users.tsx
import {Outlet} from 
<ul>
	<li><NavLink to=={`/users/${id}/posts`}>Posts</li>
	<li><NavLink to=={`/users/${id}`}/album>album</li>
	<li><NavLink to=={`/users/${id}`}/kaart>Kaart</li>