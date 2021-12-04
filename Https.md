The Https class is used for creating and starting a secure webserver.

For https we need a certificate, a tutorial for creating a usable certificate can be found [here](https://docs.microsoft.com/en-us/dotnet/core/additional-tools/self-signed-certificates-guide)

### Example
```cs
using WebBeaver;
class Program
{
	static void Main(string[] args)
	{
		Http server = new Http(80);
                // A https server needs a certificate
                server.Certificate(new X509Certificate2("/path/to/cert.pfx", "cert_password")); 
		server.Start();
	}
}
```