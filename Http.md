The Http class is used for creating and starting a webserver.

### Example
```cs
using WebBeaver;
class Program
{
	static void Main(string[] args)
	{
		Http server = new Http(80);
		server.Start();
	}
}
```