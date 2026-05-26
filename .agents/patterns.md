# AI Patterns

## API Conventions
- Base path: /api/v1
- Cursor pagination: cursor + limit, returns next_cursor
- Error format: {"code": "", "message": "", "details": {}}
- Audit logging on admin edits

## Data Conventions
- UUID v4 for IDs
- Timestamps in UTC
- Status fields for soft delete

## Docs Conventions
- Use relative links
- Keep sections concise
- Update cross-references when adding new docs
