##GET: getting most featured items (public)
/items/get-featured

##GET: searching for items (public)
/items/search
query params{
  typed: string, 
  ...filters
}

##POST: posting item(guarded by jwt guard) 
/items/create
{
  ...item information
}

##PATCH DELETE: editing, deleting item (guard by authentication, guard by item modify guard(to create!) )
/items/:id/{edit|delete}
{...modifications}

##GET: getting item(public)
/item/:id

## PATCH: buying an item(guard by authentication)
/item/:id



#-------------admin panel --------------------
!! all guarded by roles guard(only admin role)
CRUD operations on stores
CRUD operations on games
adding and removing users
removing items



