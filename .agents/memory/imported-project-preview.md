---
name: Imported project preview
description: Preview behavior after importing a complete exchange project archive
---

An imported full-stack project can render its frontend and pass a static production build even when the API workflow cannot stay up because the preview database has not been provisioned with the archive's schema.

**Why:** The frontend preview is independently useful for scoped UI work, while backend startup errors may come from missing relations rather than the UI change.

**How to apply:** Keep frontend-only work isolated from backend/database changes unless the user explicitly asks for environment or data setup; report API startup failures separately from UI verification.