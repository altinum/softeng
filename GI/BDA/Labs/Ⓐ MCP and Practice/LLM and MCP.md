# Building an MCP Service in ASP.NET Core – Step by Step

In this guide we build our own MCP server in Visual Studio, make it reachable from outside using Dev Tunnels, and then connect it to Claude so the LLM can call our own C# functions.

**What you will need:**

- Visual Studio 2022 (17.5 or newer) with the _ASP.NET and web development_ workload
- .NET 8 SDK or newer
- A Microsoft or GitHub account (for Dev Tunnels)
- A Claude account in which you can add a custom connector
- An Azure subscription (for publishing)

---

## 0. Introduction

### What is MCP and what can it be used for?

**MCP (Model Context Protocol)** is an open standard that connects LLM-based applications (Claude, ChatGPT, IDE assistants, etc.) to external tools and data sources in a uniform way. Think of it as “USB-C for AI”: you write a server once, and any client that supports MCP can use it.

An MCP server can expose three kinds of things:

|Element|Purpose|Example|
|---|---|---|
|**Tools**|Functions and actions the LLM can call|“Create a ticket in the bug tracker”, “roll a die”|
|**Resources**|Readable data that the model receives as context|Documents, database records, files|
|**Prompts**|Ready-made, parameterizable prompt templates|A “code review request” template|

Typical use cases:

- **Accessing company systems:** CRM, ERP, ticketing systems, internal APIs – the model works from your own data.
- **Taking actions:** you can not only ask questions but also act (send an email, modify a record, start a deployment).
- **Developer workflows:** query a database schema, read logs, or control CI/CD from a coding assistant.
- **Automation:** connect multiple systems with a natural-language instruction.

> [!important] **Security note:** an MCP server is like handing an API to an LLM. Always think carefully about which operations you allow, and in production environments authentication is mandatory (see section 8).

### What are voice OSes? What does the future hold?

A **voice OS** (a voice-based operating system / interaction layer) is an interface where **speech is the primary input**, while the screen, mouse and keyboard are secondary. It is not a single product but a direction: the assistant is not an application inside the device, but the entry point to the system itself.

Why has this become realistic now?

- Modern speech recognition and synthesis allow natural, low-latency conversation, including interruptions.
- LLMs understand intent, so there is no need to learn fixed command words.
- **MCP provides the “hands”**: through MCP, a voice assistant can do real things (book a calendar slot, place an order, control the smart home, query company systems).

Where things are heading (a direction, not a prediction):

1. **Ambient, always-available assistants:** in the car, earbuds, smart glasses, on the phone – wherever hands and eyes are busy.
2. **Capabilities instead of apps:** the user doesn’t open an app but states the goal; in the background the assistant calls tools (MCP servers).
3. **Multimodality:** voice + image + screen together (e.g. “look at this with the camera and book a service appointment”).
4. **A new task for developers:** services must be exposed in an _agent-friendly_ way (clear tool descriptions, safe permissions), since the “user” is increasingly an AI agent.
5. **Open questions:** privacy (always-listening devices), voice authentication (deepfake risk), reliability, and who controls the entry point.

---

## 1. Creating the project

The easiest way to build an MCP application in Visual Studio is as an **ASP.NET Core Web API project, using .NET 8 or newer**. You can later publish it to Azure App Service (Azure Web App), so your MCP server will be available as a public HTTPS endpoint.

1. Start Visual Studio and choose **Create a new project**.
2. Search for `ASP.NET Core Web API`, then click **Next**.
3. Project name, for example: `FunMcpServer`. **Next**.
4. Framework: **.NET 8.0** (or newer).
5. Settings:
    - **Configure for HTTPS:** enabled
    - **Enable OpenAPI support:** not needed (you can turn it off)
    - **Use controllers:** not needed (MCP doesn’t require them)
6. **Create**.

The template may include a `WeatherForecast` sample; you can safely delete it, as it is not needed.

---

## 2. Enabling Dev Tunnels

To test our MCP service, Claude or ChatGPT must be able to reach our web application. However, a web application running on your local machine and started from Visual Studio is not reachable from the open internet. This is where **Dev Tunnels** helps: Visual Studio binds a public HTTPS address (`https://something-7237.euw.devtunnels.ms`) to your machine’s `localhost` port.

### 2.1. Setup

1. Open the project and, in the dropdown next to the **Start** button on the top toolbar, select the **http** or **https** profile (instead of the **IIS Express** profile).
2. Click the **Debug target** dropdown and choose: **Dev Tunnels (no active tunnel) → Create A Tunnel…** (If you don’t see it: enable Dev Tunnels support under _Tools → Options → Environment → Preview Features_, or update Visual Studio.)
3. In the dialog that appears, enter:
    - **Account:** sign in with a Microsoft or GitHub account
    - **Name:** e.g. `fun-mcp`
    - **Tunnel Type:** _Temporary_ (for a quick test) or _Persistent_ (the address stays the same, so you don’t have to reconfigure it in Claude on every start)
    - **Access:** **Public**. This is important: Claude’s server cannot sign in with your Microsoft account, so only a public tunnel will work.
4. **OK**. The tunnel is now active in the Debug target list.
5. Start the project (**F5**, or **Ctrl+F5** without debugging). If Visual Studio asks, allow the use of the tunnel.
6. You can see the public address in the **Output** window (_Show output from: Dev Tunnels_) or in the browser’s address bar, for example: `https://fun-mcp-7237.euw.devtunnels.ms`

The address of the MCP endpoint, after step 3, will be: **`https://<your-tunnel>.devtunnels.ms/mcp`**

> **Tip:** if the project’s `launchSettings.json` file contains multiple profiles, check that the profile assigned to the tunnel is the one that is running.

### 2.2. Testing

First you need to check that the tunnel itself works, then that the MCP server responds (you can try the latter once steps 3–4 are done).

**a) Tunnel reachability**

Open the public address in a browser, preferably in an incognito window. On the first visit, Dev Tunnels may show a warning page (an anti-phishing interstitial): click **Continue**. If your own application responds (even with a 404), the tunnel is alive.

> The warning page only appears for requests coming from a browser; it is not an obstacle for MCP clients (Claude). When calling from your own tool, you can bypass it with the `X-Tunnel-Skip-AntiPhishing-Page: true` header.

**b) Quick check with curl**

```bash
curl -X POST https://<your-tunnel>.devtunnels.ms/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'
```

If the response is JSON (or an SSE event) containing the `serverInfo` and `capabilities` fields, the MCP server is working. For further calls that retrieve the tool list, you need to send back the `Mcp-Session-Id` header from the response.

**Common errors:**

|Symptom|Likely cause|
|---|---|
|401 / sign-in page|The tunnel does not have _Public_ access|
|The address is unreachable|The project is not running, or the profile assigned to the tunnel was not the one started|
|404 at the `/mcp` address|The `app.MapMcp("/mcp")` line is missing|
|406 Not Acceptable|The `Accept: application/json, text/event-stream` header is missing|

---

## 3. Installing the NuGet package

Install the `ModelContextProtocol.AspNetCore` NuGet package. Out of the box, this package takes care of producing the MCP-compliant API endpoints that the LLM can connect to.

**In Visual Studio:** _Project → Manage NuGet Packages… → Browse_, find the `ModelContextProtocol.AspNetCore` package and install it. (If you can’t find it, check the **Include prerelease** option.)

**From the command line:**

```bash
dotnet add package ModelContextProtocol.AspNetCore
```

Insert these lines into `Program.cs` at the appropriate places.

```csharp
builder.Services
    .AddMcpServer()
    .WithHttpTransport()
    .WithToolsFromAssembly();
```

```csharp
app.MapMcp("/mcp");
```

### What are these lines for?

|Line|Role|
|---|---|
|`AddMcpServer()`|Registers the MCP server services in the dependency injection (DI) container. This is the foundation of MCP handling.|
|`WithHttpTransport()`|Enables HTTP-based transport (Streamable HTTP, plus legacy SSE compatibility). Without it, the MCP server would only work with local, stdio-based clients, while Claude connects remotely over HTTP.|
|`WithToolsFromAssembly()`|Scans the assembly (the compiled code of the project) and automatically registers every class marked with the `[McpServerToolType]` attribute, including the methods marked with `[McpServerTool]`. This way you don’t have to list the tools by hand.|
|`app.MapMcp("/mcp")`|Maps the MCP endpoint to the given route. Clients reach the server at this address (`https://…/mcp`).|

### Complete `Program.cs` in a minimal example

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddMcpServer()
    .WithHttpTransport()
    .WithToolsFromAssembly();

var app = builder.Build();

app.MapMcp("/mcp");

app.Run();
```

> You don’t need the `AddControllers`, `AddOpenApi`, `UseAuthorization`, etc. lines from the template; feel free to delete them. It is also recommended to leave out `UseHttpsRedirection()` when using Dev Tunnels, because the tunnel already provides HTTPS and the redirect sometimes causes confusion.

---

## 4. Creating sample functions

For testing, we expose these functions to the LLM. Create a new class file (for example `Tools/FunTools.cs`) and copy the following code into it:

```csharp
[McpServerToolType]  
public class FunTools  
{  
    private static readonly string[] Excuses =  
    [  
        "The cat lay down on the keyboard and deleted half the project.",  
        "The build ran fine on my machine, the CI server just didn't believe it.",  
        "It worked yesterday, but today I think the computer got offended.",  
        "The merge conflict was so beautiful that I didn't dare touch it.",  
        "The cloud was forecasting rain, so I didn't deploy."  
    ];

    [McpServerTool(Name = "roll_dice"), Description("Dice roll. You can specify the number of sides and the number of rolls.")]  
    public object RollDice(  
        [Description("Number of sides on the die (2-1000)")] int sides = 6,  
        [Description("How many times to roll (1-20)")] int count = 1)  
    {  
        sides = Math.Clamp(sides, 2, 1000);  
        count = Math.Clamp(count, 1, 20);

        var rolls = Enumerable.Range(0, count)  
            .Select(_ => RandomNumberGenerator.GetInt32(1, sides + 1))  
            .ToArray();

        return new { Sides = sides, Rolls = rolls, Sum = rolls.Sum() };  
    }

    [McpServerTool(Name = "flip_coin"), Description("Coin flip: heads or tails.")]  
    public string FlipCoin() =>  
        RandomNumberGenerator.GetInt32(2) == 0 ? "Heads" : "Tails";

    [McpServerTool(Name = "generate_password"), Description("Generate a random password.")]  
    public string GeneratePassword(  
        [Description("Length (8-64)")] int length = 16,  
        [Description("Include special characters")] bool symbols = true)  
    {  
        length = Math.Clamp(length, 8, 64);  
        var chars = "abcdefghijkmnopqrstuvwxyzABCDEFGHJKLMNPQRSTUVWXYZ23456789";  
        if (symbols) chars += "!@#$%&*?";

        return new string(Enumerable.Range(0, length)  
            .Select(_ => chars[RandomNumberGenerator.GetInt32(chars.Length)])  
            .ToArray());  
    }

    [McpServerTool(Name = "random_excuse"), Description("Developer excuse, for when the deadline slipped again.")]  
    public string RandomExcuse() =>  
        Excuses[RandomNumberGenerator.GetInt32(Excuses.Length)];

    [McpServerTool(Name = "pick_one"), Description("Against indecision: picks one from the given options.")]  
    public string PickOne(  
        [Description("Comma-separated options, e.g.: pizza, goulash, sushi")] string options)  
    {  
        var items = options.Split(',', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries);  
        return items.Length == 0  
            ? "Please provide at least one option!"  
            : items[RandomNumberGenerator.GetInt32(items.Length)];  
    }  
}
```

### How does it work?

- **`[McpServerToolType]`**: you use this to mark the class that contains MCP tools. `WithToolsFromAssembly()` finds these.
- **`[McpServerTool(Name = "…")]`**: you use this to mark the individual methods. `Name` is the tool’s identifier, which the LLM sees.
- **`[Description("…")]`**: this is **the most important part**. The LLM uses it to decide when and how to use the tool, so it should be precise and unambiguous. The same applies to the parameter descriptions.
- **Parameters and default values**: the client derives a JSON schema from these. Thanks to the default values (e.g. `sides = 6`), a parameter can be omitted.
- **`Math.Clamp`**: always validate input, because the LLM can send any value.
- **`RandomNumberGenerator`**: cryptographically secure randomness, so it is also suitable for password generation. The password character set deliberately omits easily confused characters (`l`, `I`, `O`, `0`, `1`).

> **Note:** the password generator is for demonstration purposes. Do not send sensitive data through an LLM, and keep in mind that the generated password will appear in the conversation.

Restart the project, then, as in section 2.2, verify in the Inspector that the 5 tools appear and work.

---

## 5. Setting it up in Claude

In Claude, you can add an MCP server as a **custom connector**. (In Claude’s interface you will see this name instead of “plugin”.)

### 5.1. Adding the connector

Prerequisite: the project is running, the Dev Tunnel is active and _Public_, and the `/mcp` endpoint works in the Inspector.

1. Open Claude (claude.ai or the desktop app) and go to **Settings → Connectors**.
2. Click the **Add custom connector** button.
3. Enter:
    - **Name:** `Fun Tools` (any name)
    - **Remote MCP server URL:** `https://<your-tunnel>.devtunnels.ms/mcp` (It is important that `/mcp` is at the end of the path.)
4. **Add**.

> **For Team and Enterprise plans**, the connector must first be added by an organization owner: _Organization settings → Connectors → Add → Custom → Web_. After that, members can connect to it on their own **Settings → Connectors** page. Similarly, in ChatGPT the setting can be found among the custom connectors (apps/connectors) after enabling Developer mode; the exact menu items may change, so it is worth following the current documentation there.

### 5.2. Using it in a conversation

1. Start a new conversation.
2. In the **+** menu next to the input field (or the tools/connectors menu), turn on the **Fun Tools** connector.
3. Try it out in natural language:
    - “Roll three six-sided dice and add up the result.”
    - “Generate a 24-character password with special characters.”
    - “We can’t decide: should it be pizza, goulash or sushi?”
    - “Give me an excuse for why the project is late.”
4. On the first call, Claude may ask for your approval to use the tool. Allow it once or always.
5. In the response you will see which tool Claude called, and with what parameters.

### 5.3. Troubleshooting

|Problem|What to do|
|---|---|
|Error when adding the connector|Check the URL (`https`, `/mcp` at the end) and that the tunnel is _Public_|
|The tools do not appear|Restart the project, then reconnect in the connector settings|
|You changed the tools, but Claude still sees the old ones|Remove the connector and add it again, or toggle it off and on|
|The tunnel address is different on every start|Use a _Persistent_ tunnel|
|Claude does not use the tool|Refine the `[Description]` texts, or explicitly ask it to use the tool|

---

## 6. Publishing to Azure App Service (optional)

Dev Tunnels is only meant for development. For lasting use, publish the server:

1. In Solution Explorer, right-click the project → **Publish…**
2. Target: **Azure → Azure App Service (Windows or Linux)**
3. Select an existing App Service, or create a new one (**Create new**).
4. **Publish**.
5. The resulting address is: `https://<appname>.azurewebsites.net/mcp`. Enter this in Claude as the connector URL instead of the Dev Tunnels address.

---

## 7. Adding your own tool (practice)

Extend the `FunTools` class with a tool of your own, for example:

```csharp
[McpServerTool(Name = "get_server_time"), Description("The current server time in UTC, in ISO 8601 format.")]
public string GetServerTime() => DateTime.UtcNow.ToString("O");
```

Restart the application, refresh the connector in Claude, and ask: “What time is it on the server?”

More ideas:

- Call an external REST API (weather, exchange rate) with `HttpClient`, via DI
- Database queries (with read-only permissions!)
- Add **Resources** or **Prompts** (`[McpServerResourceType]`, `[McpServerPromptType]`)

---

## 8. Production use – security and best practices

- **Authentication:** a public MCP endpoint without authentication can be called by anyone. For a production server that serves sensitive functions, use OAuth 2.1-based authentication (Claude supports the OAuth flow for custom connectors).
- **Least privilege:** expose only the data and operations that are truly needed. Think through write/delete operations separately.
- **Input validation:** always treat parameters coming from the LLM as untrusted data.
- **Prompt injection:** text returned from an external source (a web page, an email) may contain hidden instructions aimed at the LLM. Do not give a model a tool that could be used to cause harm, without approval, following such an instruction.
- **Logging and throttling:** log the calls, and apply rate limiting.
- **Good descriptions:** a tool’s name and `Description` are the “user interface” for the LLM. Keep them short and unambiguous, and describe the format of the parameters.
- **Tunnel hygiene:** when development is finished, stop or delete the tunnel; don’t leave your machine publicly accessible unnecessarily.

---

## Summary

1. Create an ASP.NET Core Web API project
2. Set up a Dev Tunnel (_Public_), test with the Inspector
3. Install `ModelContextProtocol.AspNetCore`, add `AddMcpServer` + `MapMcp`
4. Write tools using attributes and good descriptions
5. Add a custom connector in Claude using the `/mcp` address
6. Publish to Azure and introduce authentication for production use