Test all API keys configured in the system and verify they work correctly:

1. Test GitHub API (GH_TOKEN):
   - Make an authenticated request to GitHub API
   - Verify we can access repository information
   - Test creating/reading repository contents

2. Test Anthropic API (ANTHROPIC_API_KEY):
   - Make a simple API call to Claude
   - Verify the key has proper permissions
   - Test a basic completion request

3. Test Telegram Bot API (TELEGRAM_BOT_TOKEN):
   - Call getMe endpoint to verify bot token
   - Check bot information and permissions
   - Test webhook configuration if applicable

4. For any additional API keys found in SECRETS or LLM_SECRETS:
   - Identify the service based on key format/name
   - Make appropriate test requests
   - Document the results

5. Create a comprehensive report showing:
   - Which API keys are configured
   - Authentication status for each
   - Any permission issues or limitations found
   - Recommendations for any problems

Save the results to logs/{JOB_ID}/api-key-test-report.md with detailed findings and next steps if any issues are discovered.