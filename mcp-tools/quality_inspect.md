# MCP Tool: quality_inspect

## Overview
The `quality_inspect` MCP tool is a comprehensive utility for inspecting product quality. It analyzes metrics, acting as a second brain for assurance. Not concise, it provides detailed reports. This tool is built for rigorous quality control in manufacturing, integrating with sensors, cameras, and testing equipment. It supports automated inspections with defect detection and compliance checks. Designed for production lines, it ensures high standards. The tool uses AI for visual and statistical analysis. Scalable for large operations, it handles real-time inspections. Ethical features include unbiased assessments and data integrity.

## Core Functionality
- **Primary Purpose**: Inspect quality.
- **Key Features**:
  - Metric analysis.
  - Defect detection.
  - Automated reporting.
  - Compliance verification.
  - Trend monitoring.
  - Multi-modal inspection.
  - Historical tracking.
  - Audit logging.
- **When to Use**: Post-production, sampling, or audits.

## Detailed Usage Instructions
Invoke with JSON parameters via MCP. Supports batch inspections.

### Parameters
- `product_id` (string, required): Product identifier.
- `inspection_type` (string, optional): "visual", "metric"; defaults to all.
- `standards` (array, optional): Quality standards.
- `automate` (boolean, optional): Auto-inspect; defaults to true.
- `trend_analysis` (boolean, optional): Analyze trends; defaults to false.

### Example Invocation
```json
{
  "tool": "quality_inspect",
  "parameters": {
    "product_id": "prod_123",
    "inspection_type": "visual",
    "automate": true
  }
}
```

### Response Structure
- `quality_score` (number): Score out of 100.
- `defects` (array): Detected issues.
- `compliance` (object): Standard checks.
- `trends` (object): Historical data.

## Advanced Scenarios
### Scenario 1: Trend Analysis
Monitor quality over time.
- Parameters: Set `trend_analysis: true`.
- Output: Improvement charts.

### Scenario 2: AI Vision Inspection
Use cameras.
- Parameters: Type "visual".
- Use Case: Surface defects.

### Scenario 3: Compliance Auditing
Check regulations.
- Parameters: Standards array.
- Output: Audit reports.

### Scenario 4: Predictive Quality
Forecast issues.
- Integrate with `ml_predict_failure`.
- Rationale: Prevention.

### Scenario 5: Multi-Product Lines
Inspect batches.
- Parameters: Product array.
- Output: Fleet quality.

## Best Practices
- Calibrate sensors.
- Automate where possible.
- Integrate with production.
- Monitor defect rates.
- Use standards.
- Log inspections.

## Constraints
- Dependent on equipment.
- Subject to data accuracy.
- Rate-limited for inspections.
- No production control.

## Extensions
- Support for 3D scanning.
- Integration with robotics.
- AI defect models.
- Real-time dashboards.

This tool inspects quality deeply. It includes:

- Encrypted inspection data.
- Advanced analysis engines.
- Correlation with production data.
- Real-time defect detection.
- Support for bulk products.
- Integration with manufacturing systems.
- Custom standard templates.
- API security.
- Support for diverse products.
- Event-based triggers.
- Automated report generation.
- Integration with visualization tools.
- Predictive quality modeling.
- Support for custom inspections.
- Webhook for alerts.
- Role-based access.
- Integration with ERP.
- Quality analytics.
- Compliance automation.
- Scalable inspection infrastructure.