# Installing papergarden

papergarden is a hosted MCP server. There is nothing to download, build or run, and no API key:
add the server's URL to the MCP client and let the user sign in.

1. Add a remote MCP server named `papergarden` with transport Streamable HTTP and the URL
   `https://papergarden.ai/mcp`. For clients that use a JSON settings file:

   ```json
   {
     "mcpServers": {
       "papergarden": {
         "type": "streamableHttp",
         "url": "https://papergarden.ai/mcp"
       }
     }
   }
   ```

2. Without a token the server answers HTTP 401 with a `WWW-Authenticate` header. The client then
   starts OAuth 2.1 sign-in (dynamic client registration, PKCE): the user signs in or makes a free
   account with their email in the browser, and the client retries.
3. Check it works: call `get_guide` with `{"topic": "all"}`. It returns the book-making guide;
   read it before making a book.

Making books costs nothing to set up. Pictures papergarden paints use image credits, and a printed
book is paid on papergarden.ai; the user always pays there, never in the chat.

More: https://papergarden.ai/llms.txt
