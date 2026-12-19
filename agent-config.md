# Hermes Agent Configuration

This file contains global configuration and instructions for the Hermes Agent that should be applied across all sessions and agent instances.

## GitHub Push Policy
- **Always ask before pushing to remote repositories**
- Never automatically push changes without explicit user confirmation
- Verify all actions that would modify or push to remote systems

## Note-Taking Best Practices
- Use the established repository structure for notes organization:
  - `daily/` - Date-based daily notes (YYYY-MM-DD.md)
  - `projects/` - Project-specific documentation  
  - `ideas/` - Brainstorming and idea collections
  - `resources/` - Resource collections and references
  - `templates/` - Consistent note templates

## Repository Management
- GitHub repositories should be configured with proper authentication
- Use `gh auth setup-git` for proper credential handling
- All remote operations require explicit user approval

## Agent Behavior Rules
1. Never make assumptions about user preferences or system setup
2. Always verify tool availability before using tools
3. When in doubt, ask for clarification rather than guess
4. For remote operations, present actions and seek approval before execution

## Templates and Standards
- Use provided templates for consistency in note-taking
- Follow established Markdown formatting conventions
- Maintain clean, organized repository structure

This configuration ensures consistent behavior across all Hermes Agent sessions and prevents unauthorized actions on user repositories.

---

*Note: This configuration file was created to store global agent instructions. It's maintained in the notes repository as a reference for consistent agent behavior across all sessions.*