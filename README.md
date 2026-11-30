<div align="center">

# 3 B Q G

`API / BACKEND / C# / LUA / DEVOPS`

![FiveM](https://img.shields.io/badge/FIVEM-DEVELOPMENT-000000?style=for-the-badge&logoColor=white)

**SYSTEMS OVER SURFACE.**

</div>

---

### 01 / DEVELOPER PROFILE

```yaml
alias: 3bqg
platform: FiveM
specialties: [API, Backend, C#, Lua, DevOps]
```

### 02 / SERVER PORTFOLIO

<table>
<tr><td width="50%" align="center"><img src="assets/district-773.png" width="280" alt="District 773 logo"/><br/><b>District 773</b><br/><code>FiveM Development</code></td><td width="50%" align="center"><b>South Central V1</b><br/><code>FiveM Development</code></td></tr>
<tr><td align="center"><img src="assets/rockbottom.png" width="280" alt="RockBottom logo"/><br/><b>RockBottom Roleplay</b><br/><code>FiveM Development</code></td><td align="center"><img src="assets/2fargone.png" width="180" alt="2FarGone logo"/><br/><b>2FarGone Rz</b><br/><code>Private Group Redzone</code></td></tr>
<tr><td align="center"><b>The Park RolePlay</b><br/><code>FiveM Development</code></td><td align="center"><img src="assets/a-day-in-la.png" width="140" alt="A Day In La logo"/><br/><b>A Day In La</b><br/><code>FiveM Development</code></td></tr>
</table>


### TECHNICAL PROJECT BREAKDOWN

> Code excerpts are illustrative portfolio examples, not verified extracts from original server repositories. Development focus descriptions should be confirmed against actual contributions.

---

#### 01 — District 773

`CHICAGO-INSPIRED ROLEPLAY / BACKEND ENGINEERING`

The project centers on an urban Chicago-inspired multiplayer environment. My development focus is modular resource initialization, centralized server logic and player-session lifecycle management. The following example illustrates a server-side session registry that exposes shared state through a resource export.

```lua
local Sessions = {}
AddEventHandler("playerJoining", function()
    local src = source
    Sessions[src] = {
        identifier = GetPlayerIdentifierByType(src, "license"),
        connected = os.time(),
        state = "active"
    }
end)
AddEventHandler("playerDropped", function()
    Sessions[source] = nil
end)
exports("GetSession", function(src)
    return Sessions[src]
end)
```

The architecture separates session lifecycle management from independent gameplay resources, reducing duplicated state and supporting consistent backend execution.

---

#### 02 — South Central V1

`LOS ANGELES-INSPIRED ROLEPLAY / PERSISTENCE`

My development focus is persistent character information, asynchronous database operations and server-authoritative gameplay. This example demonstrates character retrieval using parameterized queries and a restricted response payload.

```lua
RegisterNetEvent("sc:character:load", function()
    local src = source
    local license = GetPlayerIdentifierByType(src, "license")
    if not license then return end
    local character = MySQL.single.await(
        "SELECT id, name FROM characters WHERE license = ? LIMIT 1",
        { license }
    )
    if not character or GetPlayerIdentifierByType(src, "license") ~= license then return end
    TriggerClientEvent("sc:character:loaded", src, character)
end)
```

The example requires oxmysql and a compatible character schema. Production deployment also requires rate limiting and character-selection authorization.

---

#### 03 — RockBottom Roleplay

`MULTIPLAYER ROLEPLAY / C# SYSTEMS ENGINEERING`

My development focus is resource interoperability, modular execution and runtime diagnostics. This C# example demonstrates lifecycle monitoring for resource initialization and termination.

```csharp
using System;
using CitizenFX.Core;

public class ResourceMonitor : BaseScript
{
    public ResourceMonitor()
    {
        EventHandlers["onResourceStart"] += new Action<string>(OnStart);
        EventHandlers["onResourceStop"] += new Action<string>(OnStop);
    }
    private void OnStart(string resource) =>
        Debug.WriteLine($"[RBRP::CORE] INITIALIZED -> {resource}");
    private void OnStop(string resource) =>
        Debug.WriteLine($"[RBRP::CORE] TERMINATED -> {resource}");
}
```

Lifecycle instrumentation supports debugging, deployment verification and isolation of resource failures.

---

#### 04 — 2FarGone Rz

`PRIVATE GROUP REDZONE / ACCESS CONTROL`

A private, group-exclusive redzone server rather than a public roleplay community. My development focus is controlled access, lightweight resource execution and responsive combat-oriented multiplayer synchronization. This example illustrates permission-based connection gating.

```lua
AddEventHandler("playerConnecting", function(name, _, deferrals)
    local src = source
    deferrals.defer()
    Wait(0)
    deferrals.update("[2FG] Verifying authorization...")
    local authorized = IsPlayerAceAllowed(src, "2fg.private.access")
    Wait(0)
    if not authorized then
        deferrals.done("[2FG] Private group access required.")
        return
    end
    deferrals.done()
end)
```

Access depends on server-configured ACE permissions. The private environment avoids unnecessary public-roleplay framework overhead.

---

#### 05 — The Park RolePlay

`COMMUNITY ROLEPLAY / NUI INTEGRATION`

My development focus is interconnected gameplay resources and browser-based user interfaces. This JavaScript example illustrates asynchronous NUI requests and event-driven interface updates.

```javascript
const request = async (endpoint, payload = {}) => {
    const response = await fetch(
        `https://${GetParentResourceName()}/${endpoint}`,
        {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify(payload)
        }
    );
    if (!response.ok) throw new Error("[PARK::NUI] Request failed");
    return response.json();
};
window.addEventListener("message", ({ data }) => {
    if (data.action === "interface:update") {
        document.body.dataset.status = data.status;
    }
});
```

The interface requires corresponding Lua NUI callbacks, validated inputs and server-side authorization for privileged actions.

---

#### 06 — A Day In La

`LOS ANGELES-INSPIRED ROLEPLAY / API ENGINEERING`

My development focus is external service interoperability, backend infrastructure and deployment configuration. This example illustrates authenticated asynchronous HTTP communication with an external service.

```lua
local API = {
    endpoint = GetConvar("adila_api_url", ""),
    token = GetConvar("adila_api_token", "")
}
function API.request(route, payload, callback)
    PerformHttpRequest(API.endpoint .. route, function(status, response)
        if status < 200 or status >= 300 then
            callback(nil, status)
            return
        end
        local ok, data = pcall(json.decode, response)
        callback(ok and data or nil, status)
    end, "POST", json.encode(payload), {
        ["Content-Type"] = "application/json",
        ["Authorization"] = "Bearer " .. API.token
    })
end
```

The integration requires a configured HTTPS endpoint, trusted routes and server-only credentials. Secrets must never be committed to a public repository.

---

### 03 / TECHNICAL STACK

![Lua](https://img.shields.io/badge/Lua-000000?style=for-the-badge&logoColor=white&logo=lua)
![C%23](https://img.shields.io/badge/C%23-000000?style=for-the-badge&logoColor=white&logo=dotnet)
![API](https://img.shields.io/badge/API-000000?style=for-the-badge&logoColor=white)
![Backend](https://img.shields.io/badge/Backend-000000?style=for-the-badge&logoColor=white)
![DevOps](https://img.shields.io/badge/DevOps-000000?style=for-the-badge&logoColor=white)

### 04 / CONNECTIONS

`DISCORD` .3bqg / 3bqg  
`GITHUB` [3bqg](https://github.com/3bqg)

---

<div align="center">

`BUILD. DEVELOP. DEPLOY.`

</div>
