## Use MCP servers
MCP server is a tool that allows you to connect to external APIs and services, enabling your agent to perform actions beyond just generating text. For example, you can use an MCP server to access databases, call web services, or interact with other applications.

You can use the agent builder to discover and configure featured MCP servers, connect to existing MCP servers or build a new MCP server from scaffold.

> [!NOTE]
> Using MCP servers may require either [Node](https://nodejs.org/en/download) or [Python](https://www.python.org/downloads/) environment. AI Toolkit will validate your environment to ensure that the required dependencies are installed.
> After installing, please use the command `npm install -g npx` to install `npx`. If you prefer Python, we recommend using [`uv`](https://docs.astral.sh/uv/getting-started/installation/)

### Configure a featured MCP server
AI Toolkit provides a list of featured MCP servers that you can use to connect to external APIs and services.

To configure an MCP server from featured selections, follow these steps:
1. In the **Tools** section, select **+ MCP Server**, and then select **+ Add server** in the Quick Pick.
2. Select **Use Featured MCP Servers** from the dropdown list.
3. Choose an MCP server that meets your needs.
![Featured_server](https://github.com/user-attachments/assets/890e0b6f-fa62-4e48-aab1-00e1862c2ad9)

For servers that are ready to use, AI Toolkit will prompt you to select tools and add to your agent afterwards.

For servers that are marked with **(Configuration Required)**:
1. You will be prompted to enter the required configurations in the `mcp.json` file.
   ![config_server](https://github.com/user-attachments/assets/2b5d7cef-98ff-42b0-83e9-fec77bf178cd)

2. Follow the guidelines to configure the server:
   1. [Filesystem](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem#npx)
   2. [GitHub](https://github.com/modelcontextprotocol/servers/tree/main/src/github#npx)
   3. [Google Maps](https://github.com/modelcontextprotocol/servers/tree/main/src/google-maps#npx)
   4. [Sqlite](https://github.com/modelcontextprotocol/servers/tree/main/src/sqlite#uv-1)
3. After finishing the configuration, go back to Agent Builder and select **+ MCP Server** to locate the server you added from the list.
4. Select the server and proceed to add tools.

### Use an existing MCP server
To use an existing MCP server, follow these steps:
1. In the **Tools** section, select **+ MCP Server**, and then select **+ Add server** in the quick pick.
2. Select **Connect to an Existing MCP Server**
3. Select an option from the dropdown list to specify how you want to connect to the MCP server:
   - **Command (stdio)**: Run a local command that implements the MCP protocol
   - **HTTP (server-sent events)**: Connect to a remote server that implements the MCP protocol
4. Select tools from the MCP server if there are multiple tools available.
5. Enter your prompts and select **Run** to test the connection.

![mcp_existing](https://github.com/user-attachments/assets/61d77c93-baa4-42e5-b895-c25737c28b18)


AI Toolkit also provides a scaffold to help you build a new MCP server. The scaffold includes a basic implementation of the MCP protocol, which you can customize to suit your needs.

### Build a new MCP server
To build a new MCP server, follow these steps:
1. In the **Tools** section, select **+ MCP Server**, and then select **+ Add server** in the quick pick.
2. Select **Create a New MCP Server**
3. Select a programming language from the dropdown list: **Python** or **TypeScript**
4. Select a folder to create the new MCP server project in.
5. Enter a name for the MCP server project.


After you create the MCP server project, you can customize the implementation to suit your needs. The scaffold includes a basic implementation of the MCP protocol, which you can modify to add your own functionality.

You can also use the agent builder to test the MCP server. The agent builder will send the prompts to the MCP server and display the response.

Follow these steps to test the MCP server:

> [!NOTE]
> To run the MCP Server in your local dev machine, you will need: [Node.js](https://nodejs.org/) or Python installed on your machine.
1. Open VS Code Debug panel. Select `Debug in Agent Builder` or press `F5` to start debugging the MCP server.
2. Use AI Toolkit Agent Builder to test the server with the following prompt:
   1. System Prompt: You are a weather forecast professional that can tell weather information based on given location.
3. The server will be automatically connected to Agent Builder.
4. Select `Run` to test the server with the prompt.

![mcp_debug](https://github.com/user-attachments/assets/a2063709-d9ae-4ccf-b774-34b5c6d15649)
