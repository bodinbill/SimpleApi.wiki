Items API Endpoint:


**Get page of items.**
~~~~
GET /items?pageInfo.pageNumber=1&pageInfo.pageSize=10&keyword={keyword}&tag={tag}
Host: localhost:8080
~~~~

**Get item.**
~~~~
GET /items/${id}
Host: localhost:8080
~~~~

**Create item.**
~~~~
POST /items
Host: localhost:8080
Content-Type: application/json
{
	"title" : "TEST",
	"imageUrl" : "https://media.gettyimages.com/vectors/tokyo-un-japan-vector-id689270778",
	"content" : "Neque porro quisquam est qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit",
	"tags" : ["A", "B"]
}
~~~~

**Update item.**
~~~~
POST /items/{id}
Host: localhost:8080
Content-Type: application/json
{
	"title" : "TEST",
	"imageUrl" : "https://media.gettyimages.com/vectors/tokyo-un-japan-vector-id689270778",
	"content" : "Neque porro quisquam est qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit",
	"tags" : ["A", "B"]
}
~~~~

**Delete item.**
~~~~
POST /items/{id}
Host: localhost:8080
Content-Type: application/x-www-form-urlencoded

_a=delete
~~~~