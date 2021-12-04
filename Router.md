The Router class is used for the frameworks routing.

### Methods
* Import(Type classType);
* Import<Class>();
* Import(Action<Request, Response> method);
* Static(string path);

### Events
* middleware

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

                // All static file requests will go to the 'public' folder
		router.Static("public"); 

                // Will log request exceptions to the log folder within the project/dll folder
		router.Log(Http.rootDirectory + "/logs");

                // Redirect requests to 500 page if there is an error
		router.onRequestError += (req, res) =>
		{
				res.SendFile("/view/500.html");
		};

                // Add a middleware to for example check if we have a token in the url
		router.middleware += (req, res) =>
		{
			// Continue the request if we have a token in the url query
			if (req.Query.ContainsKey("Token")) return true;
			return false; // Stop the request
		};

		// Import routes
		router.Import(HelloWorld);
		router.Import<ExampleController>();// Import all methods with a Route attribute form class                
                //router.Import(typeof<ExampleController>()) // Same as Import<ExampleController>()

		server.Start();
	}
	[Route("/")]
	static void HelloWorld(Request req, Response res)
	{
		res.SendFile("/view/index.html");
	}
}
class ExampleController
{
	[Route("/")]
	static void GetServerData(Request req, Response res)
	{
		res.Send("text/json", "{ \"name\": \"Example server\"}");
	}
}

```