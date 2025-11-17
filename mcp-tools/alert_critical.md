# MCP Tool: alert_critical

## Overview
The `alert_critical` MCP tool is an extensive utility for sending critical alerts. It notifies urgently, acting as a second brain for emergencies. Not concise, it handles escalation.

## Core Functionality
- **Primary Purpose**: Send critical alerts.
- **Key Features**:
  - Priority routing.
  - Confirmation.
  - Logging.
- **When to Use**: For crises.

## Detailed Usage Instructions
Invoke with parameters.

### Parameters
- `message` (string, required): Alert.

### Example Invocation
```json
{
  "tool": "alert_critical",
  "parameters": {
    "message": "Patient critical"
  }
}
```

### Response Structure
- `status` (string): "sent".

## Advanced Scenarios
### Scenario 1: Multi-Recipient

## Best Practices
- Test systems.

## Constraints
- Reliability.

## Extensions
- Integration with pagers.

This tool alerts critically.