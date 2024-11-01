# Troubleshooting

## Common Issues and Solutions

### Token Related Problems

1. **"Invalid Token" Errors**
   - **Problem**: Requests fail with "Invalid XSECURITY token" message
   - **Common Causes**:
     - Token has expired (default is 10 seconds)
     - Wrong secret key being used
     - Token generated incorrectly
   - **Solutions**:
     - Verify your secret key is correctly set in environment variables
     - Ensure you're generating a new token for each request
     - Check if your server and client time are synchronized

2. **Token Expiring Too Quickly**
   - **Problem**: Valid requests fail because tokens expire before request completes
   - **Solutions**:
     - Slightly increase the token expiry time in configuration
     - Check for network latency issues
     - Ensure requests are sent immediately after token generation

### Rate Limiting Issues

1. **Getting Rate Limited Too Often**
   - **Problem**: Users receive "Too many requests" errors too frequently
   - **Common Causes**:
     - Rate limit settings too strict
     - Multiple users behind same IP
     - Development testing triggering limits
   - **Solutions**:
     - Adjust rate limit settings for your use case
     - Consider different limits for development/production
     - Clear rate limit cache if testing

2. **Rate Limit Not Resetting**
   - **Problem**: Rate limit doesn't reset after the specified time
   - **Solutions**:
     - Verify your rate limit decay time configuration
     - Check server time settings
     - Restart the application if needed


## Providing Information

When reporting issues, include:
- Package version
- Basic configuration (without sensitive data)
- Error messages
- Steps to reproduce
- Environment (development/production)

## Additional Resources

- Review [[Configuration Options]] for settings help
- Check [[Security Best Practices]] for recommendations
- See [[Token Management]] for token handling details
- Visit [[Rate Limiting]] for rate limit information