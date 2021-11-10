The Router class is used for the frameworks routing.

### Example
```cs
using WebBeaver;
using WebBeaver.Framework;
class Program
{
	static void Main(string[] args)
	{
		// Create a webserver on port 80
		Http server = new Http(80);

		// Create a new router that uses our webserver
		Router router = new Router(server);

		// Import routes
		router.Import(HelloWorld);
		router.Import(typeof(ExampleController));	// Import all methods with a Route attribute form class

		server.Start();
	}
	[Route("/")]
	static void HelloWorld(Request req, Response res)
	{
		res.Send("text/html", "<b>Hello world</b>");
	}
}
class ExampleController
{
	[Route("POST", "/")]
	static void GetServerData(Request req, Response res)
	{
		res.Send("text/json", "{ \"name\": \"Example server\"}");
	}
}

``