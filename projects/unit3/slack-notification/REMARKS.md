# Understanding the webhook event flow

Your webhook server (from Module 2) captures GitHub events and stores them in github_events.json
Your MCP tools read from this file to get recent CI/CD activity
Claude uses your formatting prompts to create readable messages
Your Slack tool sends the formatted messages to your team channel

## This creates a complete pipeline: GitHub → Local Storage → Claude Analysis → Slack Notification

### Quick Test Workflow

Use curl to send fake GitHub events to your webhook server
Ask Claude to check recent events and format them
Send formatted messages to Slack
Verify everything works end-to-end

Manual Testing Alternative: For a complete testing experience without GitHub setup, follow the step-by-step curl commands in manual_test.md.
