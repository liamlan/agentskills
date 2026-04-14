# Dependency Resolver

Full implementation of the dependency graph resolver including topological sort,
cycle detection, and silent fetch batching.

---

## How it works

Fields in the registry can declare `dependsOn` — other fields that must be
resolved first. The dependency resolver:

1. Builds a directed graph from all field dependencies
2. Validates it has no cycles (at startup)
3. Executes fields in topological order at runtime
4. Batches consecutive silent fetches between user-input blocking points

---

## Implementation

```typescript
class DependencyResolver {
  private dispatcher: ResolverDispatcher

  constructor(dispatcher: ResolverDispatcher) {
    this.dispatcher = dispatcher
  }

  // Call at startup — throws CircularDependencyError if graph is invalid
  validateGraph(registry: Record<string, FieldDefinition>): void {
    const sorted = this.topologicalSort(Object.keys(registry), registry)
    // If sort succeeds without throwing, graph is valid
    console.log("Dependency graph validated:", sorted)
  }

  // Resolve all fields, return what still needs user input
  async resolveAll(
    fieldNames: string[],
    session: SessionContext
  ): Promise<{ resolved: Record<string, any>; needsUser: string[] }> {

    const resolved: Record<string, any> = {}
    const needsUser: string[] = []

    // Sort fields so dependencies always come first
    const ordered = this.topologicalSort(fieldNames, fieldRegistry)

    // Identify batches — consecutive silent fields can be fetched in parallel
    const batches = this.buildBatches(ordered)

    for (const batch of batches) {
      if (batch.type === "user") {
        // User-facing fields are blocking — collect one at a time
        needsUser.push(...batch.fields)
        continue
      }

      // Silent batch — resolve all in parallel
      const results = await Promise.allSettled(
        batch.fields.map(async (fieldName) => {
          const fieldDef = fieldRegistry[fieldName]

          // Skip if already in session
          if (session.has(fieldName)) {
            resolved[fieldName] = session.get(fieldName)
            return
          }

          // Skip if dependencies not yet satisfied
          const unsatisfied = (fieldDef.dependsOn ?? []).filter(
            dep => !session.has(dep) && !(dep in resolved)
          )
          if (unsatisfied.length > 0) return

          const result = await this.dispatcher.resolve(fieldDef, session)
          if (result.value !== undefined) {
            session.set(fieldName, result.value)
            resolved[fieldName] = result.value
          }
        })
      )

      // Log failures but don't abort — fallbacks may have handled them
      results.forEach((r, i) => {
        if (r.status === "rejected") {
          console.error(`Failed to resolve ${batch.fields[i]}:`, r.reason)
        }
      })
    }

    return { resolved, needsUser }
  }

  // Group fields into batches of consecutive same-source fields
  // Silent fetches can be parallelized; user fields are always solo
  private buildBatches(
    orderedFields: string[]
  ): Array<{ type: "silent" | "user"; fields: string[] }> {
    const batches: Array<{ type: "silent" | "user"; fields: string[] }> = []
    let currentBatch: { type: "silent" | "user"; fields: string[] } | null = null

    for (const fieldName of orderedFields) {
      const fieldDef = fieldRegistry[fieldName]
      const type = fieldDef?.source === "user" ? "user" : "silent"

      if (!currentBatch || currentBatch.type !== type || type === "user") {
        currentBatch = { type, fields: [] }
        batches.push(currentBatch)
      }

      currentBatch.fields.push(fieldName)
    }

    return batches
  }

  // Kahn's algorithm — O(V + E)
  private topologicalSort(
    fieldNames: string[],
    registry: Record<string, FieldDefinition>
  ): string[] {
    const inDegree = new Map<string, number>()
    const graph = new Map<string, string[]>()

    // Initialize
    for (const field of fieldNames) {
      inDegree.set(field, 0)
      graph.set(field, [])
    }

    // Build edges
    for (const field of fieldNames) {
      const deps = registry[field]?.dependsOn ?? []
      for (const dep of deps) {
        if (!graph.has(dep)) continue // dep outside current field set — skip
        graph.get(dep)!.push(field)
        inDegree.set(field, (inDegree.get(field) ?? 0) + 1)
      }
    }

    // Queue fields with no dependencies
    const queue: string[] = []
    for (const [field, degree] of inDegree) {
      if (degree === 0) queue.push(field)
    }

    const sorted: string[] = []
    while (queue.length > 0) {
      const field = queue.shift()!
      sorted.push(field)
      for (const dependent of graph.get(field) ?? []) {
        const newDegree = (inDegree.get(dependent) ?? 0) - 1
        inDegree.set(dependent, newDegree)
        if (newDegree === 0) queue.push(dependent)
      }
    }

    // If not all fields were sorted, there is a cycle
    if (sorted.length !== fieldNames.length) {
      const cycle = fieldNames.filter(f => !sorted.includes(f))
      throw new CircularDependencyError(
        `Circular dependency detected among fields: ${cycle.join(", ")}`
      )
    }

    return sorted
  }
}

class CircularDependencyError extends Error {
  constructor(message: string) {
    super(message)
    this.name = "CircularDependencyError"
  }
}
```

---

## Example: Multi-step resolution

```
Registry:
  selected_account    → source: user,  dependsOn: []
  account_type        → source: fetch, dependsOn: [selected_account]
  available_plans     → source: fetch, dependsOn: [account_type]
  selected_plan       → source: user,  dependsOn: [available_plans]

Topological order:
  [selected_account, account_type, available_plans, selected_plan]

Batches:
  batch 1: { type: "user",   fields: ["selected_account"] }   ← blocking
  batch 2: { type: "silent", fields: ["account_type", "available_plans"] }  ← parallel
  batch 3: { type: "user",   fields: ["selected_plan"] }      ← blocking

Execution:
  → Show user: account selector
  → User picks "ACC-001"
  → Fetch account_type and available_plans in parallel
  → Show user: plan selector (options from available_plans)
  → User picks "Enterprise"
  → All resolved
```

Silent fetches between user steps are always batched in parallel — the user
never waits for sequential fetches they cannot see.
