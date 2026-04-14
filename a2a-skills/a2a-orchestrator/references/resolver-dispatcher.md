# Resolver Dispatcher

Full implementation of the resolver dispatcher, including MCP client pooling,
retry logic, timeout handling, and fallback chaining.

---

## Interface

All resolver types share the same contract. The dispatcher and the rest of the
orchestrator never need to know which type is running underneath.

```typescript
interface Resolver {
  resolve(params: Record<string, any>, session: SessionContext): Promise<ResolverResult>
}

interface ResolverResult {
  value?: any      // store in session silently
  options?: any[]  // drive UI dropdown/radio
  error?: string
}
```

---

## Dispatcher

```typescript
class ResolverDispatcher {
  private resolvers = new Map<string, Resolver>([
    ["function", new FunctionResolver()],
    ["api",      new APIResolver()],
    ["mcp",      new MCPResolver()]
  ])

  async resolve(fieldDef: FieldDefinition, session: SessionContext): Promise<ResolverResult> {
    const hydratedParams = this.hydrate(fieldDef.resolver.params ?? {}, session)

    try {
      const resolver = this.resolvers.get(fieldDef.resolver.type)
      return await this.withRetry(
        () => resolver.resolve({ ...fieldDef.resolver, params: hydratedParams }, session),
        fieldDef.retries ?? 0,
        fieldDef.timeoutMs ?? 5000
      )
    } catch (err) {
      if (fieldDef.fallback) {
        const fallbackResolver = this.resolvers.get(fieldDef.fallback.type)
        const fallbackParams = this.hydrate(fieldDef.fallback.params ?? {}, session)
        return await fallbackResolver.resolve(
          { ...fieldDef.fallback, params: fallbackParams },
          session
        )
      }
      throw err
    }
  }

  // Replace {{field_name}} tokens with resolved session values
  private hydrate(params: object, session: SessionContext): object {
    return JSON.parse(
      JSON.stringify(params).replace(
        /\{\{([\w.]+)\}\}/g,
        (_, key) => session.get(key) ?? ""
      )
    )
  }

  private async withRetry<T>(
    fn: () => Promise<T>,
    retries: number,
    timeoutMs: number
  ): Promise<T> {
    for (let i = 0; i <= retries; i++) {
      try {
        return await Promise.race([
          fn(),
          new Promise<never>((_, reject) =>
            setTimeout(() => reject(new Error("Resolver timeout")), timeoutMs)
          )
        ])
      } catch (err) {
        if (i === retries) throw err
      }
    }
    throw new Error("unreachable")
  }
}
```

---

## Function Resolver

For local functions or session accessors.

```typescript
class FunctionResolver implements Resolver {
  async resolve(params: ResolverParams, session: SessionContext): Promise<ResolverResult> {
    const fn = this.lookup(params.target)
    const result = await fn(params.params, session)
    return params.returns === "options"
      ? { options: result }
      : { value: result }
  }

  private lookup(target: string): Function {
    // e.g. "session.getAccountNumber" → session["getAccountNumber"]
    const [namespace, method] = target.split(".")
    const registry = { session, accountService, billingService }
    return registry[namespace][method].bind(registry[namespace])
  }
}
```

---

## API Resolver

For REST/HTTP calls.

```typescript
class APIResolver implements Resolver {
  async resolve(params: ResolverParams, session: SessionContext): Promise<ResolverResult> {
    const response = await fetch(this.buildUrl(params.target, params.params), {
      headers: { Authorization: `Bearer ${session.get("auth_token")}` }
    })

    if (!response.ok) throw new Error(`API error: ${response.status}`)

    const data = await response.json()
    return params.returns === "options"
      ? { options: data }
      : { value: data }
  }

  private buildUrl(target: string, params: Record<string, string>): string {
    // Map target name to base URL from service registry
    const baseUrl = serviceRegistry[target]
    const query = new URLSearchParams(params).toString()
    return `${baseUrl}?${query}`
  }
}
```

---

## MCP Resolver

For MCP tool calls. Uses a client pool — never open a new connection per call.

```typescript
class MCPResolver implements Resolver {
  async resolve(params: ResolverParams, session: SessionContext): Promise<ResolverResult> {
    const { server, tool, params: toolParams } = params

    // Get pooled client — creates one if not already open
    const client = await MCPClientPool.getClient(server)

    // Verify tool exists before calling
    const tools = await client.listTools()
    if (!tools.find(t => t.name === tool)) {
      throw new Error(`Tool "${tool}" not found on server "${server}"`)
    }

    const result = await client.callTool({ name: tool, arguments: toolParams })

    return this.normalize(result, params.returns)
  }

  private normalize(result: MCPToolResult, returns: "value" | "options"): ResolverResult {
    const content = result.content[0]

    if (content.type !== "text") {
      throw new Error("Unexpected MCP response type: " + content.type)
    }

    const parsed = JSON.parse(content.text)

    if (returns === "options") {
      if (!Array.isArray(parsed)) {
        throw new Error("MCP resolver expected array for options, got: " + typeof parsed)
      }
      return { options: parsed }
    }

    return { value: parsed }
  }
}
```

### MCP Client Pool

```typescript
class MCPClientPool {
  private static clients = new Map<string, MCPClient>()

  static async getClient(serverName: string): Promise<MCPClient> {
    if (!this.clients.has(serverName)) {
      const config = mcpServerRegistry[serverName]
      if (!config) throw new Error(`MCP server "${serverName}" not registered`)

      const client = new MCPClient(config)
      await client.connect()
      this.clients.set(serverName, client)
    }
    return this.clients.get(serverName)!
  }

  static async closeAll(): Promise<void> {
    for (const client of this.clients.values()) {
      await client.disconnect()
    }
    this.clients.clear()
  }
}
```

Register MCP servers at startup, not per-call:

```typescript
const mcpServerRegistry: Record<string, MCPServerConfig> = {
  "billing-mcp-server": {
    url: "https://billing.internal/mcp",
    authToken: process.env.BILLING_MCP_TOKEN
  },
  "account-mcp-server": {
    url: "https://accounts.internal/mcp",
    authToken: process.env.ACCOUNT_MCP_TOKEN
  }
}
```
