## What is RBAC?
* RBAC stands for Role Based Access Control. 
* RBAC basically boils down to giving each user a role.
### What can you do with a role?
##### With user roles in place you can control not only what the user has permission to and access to ( like if they can see a page meant for admins).
* Broken down even further that means you can control if a button would appear on a page to edit text in an app if they were an editor, or if a delete button appears for admins where as the “user” role would only be able to view the document. 
* You can also set up pages that check if the user is an admin upon loading a page and if they aren’t have it render a page that just says “you don’t have permission to view this page” so that even if they have the URL to the admin page they can’t access it without being logged into an admin account. 
Overall this feels exactly like What we did before when we were authenticating users and assigning roles so I think the tricky part will just be how that interacts with react. 