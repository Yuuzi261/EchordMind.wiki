### FAQ
- **Why doesn’t the bot respond in servers?**
  - It’s currently configured for DMs only (`message.guild is not None` check).
- **How does memory work?**
  - Short-term memory tracks recent turns; long-term memory stores summaries.

### Troubleshooting
- **Bot Not Responding**:
  - Check logs for errors.
  - Verify `DISCORD_BOT_TOKEN` and `GEMINI_API_KEY`.
- **Memory Issues**:
  - Ensure ChromaDB path (`data/`) is writable.