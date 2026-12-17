# Ingest checklist (new transcript, document or change request)

1. Copy the raw file to docs/00-sources/ unchanged.
2. Note known transcription errors in glossary.md.
3. Extract requirements -> requirements.md (new IDs, source with timestamp/section, status).
4. Extract gaps, ambiguities, exceptions -> gap-tracker.md.
5. Compare with existing sources -> conflicts.md (do not resolve silently).
6. Compare with existing decisions: does anything confirm, contradict or invalidate a DEC-? Update status and "Client validated".
7. Update questions-for-client.md; remove answered items.
8. List affected module specs; mark them "needs review".
9. Summarise changes for the user and ask for approval before editing specs.
