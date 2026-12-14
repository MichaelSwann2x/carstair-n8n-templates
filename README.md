# Carstair n8n Templates

Curated, improved, and production-oriented n8n workflow templates.

Focus: agency, SaaS, local business, and AI automation packs. Cleaned of secrets, hardened with error handling patterns, and ready for local LLM (Ollama) where useful.

This is not a mirror of public collections. Templates here are selected, improved, and wrapped for real shipping.

## Structure

```
n8n-templates/
  agency/
  saas/
  local-business/
  ai-agents/
  shared/
```

Each workflow JSON is importable. Every folder has a short SETUP.md.

## How to use

1. Import JSON into your n8n instance (self-hosted or cloud).
2. Fill credentials in the CONFIG sticky or credential manager.
3. Test with sample data.
4. Activate.

## Design rules applied

- Explicit CONFIG node or sticky for all keys
- Error workflow patterns documented
- Local LLM fallback notes where relevant
- No hardcoded personal data
- Fully working examples, not stubs

## Sources & credit

Built on patterns from public n8n communities (including enescingoz/awesome-n8n-templates and others). All templates rewritten and hardened under Carstair standards.

MIT. Ship your own versions.
