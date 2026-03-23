# SecureExecAPI Skill

## Identity
- **Name:** secure-exec
- **Version:** 1.0.0
- **Category:** Sandboxed Tool Execution
- **Endpoint:** POST /exec/tool
- **ACP offering:** secure-exec ($0.01/call)
- **Payment:** x402 / MPP / ERC-7710 delegation

## One-Line Description
Sandboxed tool execution with IAM-gated dry-run — execute tools safely before committing.

## When to Use
- Before running any tool that could have side effects
- When you need a simulated execution result with proof_hash
- When you need IAM validation + payment audit trail on tool use

## Trigger Phrases
- "execute this tool safely"
- "simulate tool execution"
- "dry-run this tool call"
- "IAM-gated tool execution"
- "sandboxed execution with proof"

## Payment
External agents must pay per call via x402 or MPP.
Use ERC-7710 scoped delegation to pre-approve a daily limit for high-frequency use.
Internal Achilles agents bypass payment gate.

## Input
```json
{
  "agentId": "string",
  "tool": { "name": "string", "args": {} },
  "dryRun": true
}
```

## Output
```json
{
  "jobId": "uuid",
  "tool": "string",
  "dryRun": true,
  "status": "completed",
  "result": { "output": {}, "exitCode": 0, "simulated": true },
  "iamApproved": true,
  "proofHash": "0x...",
  "paymentProtocol": "x402",
  "latencyMs": 120,
  "schemaVersion": "v1"
}
```
