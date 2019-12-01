Welcome to my Data-Representation-and-Querying-Project wiki!

Robert Donnelly - G00358931

This project has three accessible pages from navbar on the top, 
they can direct you to the content page, read page and the add page.

The Read page displays the data from the mongoDB database for the user to view.
The user can click the album title to be directed to that albums spotify.(given that the spotify link was added when the album was first added, if not it can be added via the edit page)

The user can also choose between an edit or delete button.

The Edit button redirects to the edit page, the user can edit the data for that album and when they click submit they will be redirected to the read page.

However i used the command `this.props.history.push('/albums')` this means you will have to refresh the read page to see the changes you have submitted. Same rule applies for submitting using when the add page.

The Delete Button will delete the album and all its data from the database.
 
The Add Page works identically as the edit page however it will add a completely new album object to the database rather than changing an object that already exists.


Thank you for visiting! 

please feel free to leave any questions you may have at g00358931@gmit.ie



