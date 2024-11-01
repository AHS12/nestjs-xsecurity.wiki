# Security Best Practices

## Core Security Principles

### Token Management

1. **Token Lifetime**
   - Keep tokens short-lived (10 seconds recommended)
   - Never store tokens in localStorage or cookies
   - Generate new tokens for each request
   ```typescript
   // Good Practice
   const token = generateXSecurityToken(secret, 10); // 10 seconds

   // Bad Practice - Too Long
   const token = generateXSecurityToken(secret, 3600); // 1 hour
   ```

2. **Secret Key Management**
   - Use strong, random secrets
   - Minimum 32 characters length
   - Rotate secrets regularly
   ```typescript
   // Generate secure secret
   import crypto from 'crypto';
   const secret = crypto.randomBytes(32).toString('hex');
   
   // Configure in environment
   XSECURITY_SECRET=your-very-long-and-secure-secret-key
   ```

### Rate Limiting

1. **Production Settings**
   ```typescript
   XSecurityModule.register({
     rateLimit: {
       enabled: true          // exclusively only enable/disable rate limit
       maxAttempts: 3,        // Stricter limits in production
       decayMinutes: 5,       // Longer lockout period
       cleanupInterval: 1,    // Frequent cleanup
     }
   });
   ```

## Environment-Specific Configuration

### Development
```typescript
// development.env
XSECURITY_ENABLED=true
XSECURITY_MAX_ATTEMPTS=5
XSECURITY_DECAY_MINUTES=1
```

### Production
```typescript
// production.env
XSECURITY_ENABLED=true
XSECURITY_MAX_ATTEMPTS=3
XSECURITY_DECAY_MINUTES=5
```

## Route Protection

1. **Exclude Public Routes**
   ```typescript
   XSecurityModule.register({
     exclude: [
       '/health',
       '/metrics',
       '/public/*',
       /^\/docs\/.*/,
     ],
   });
   ```

2. **Critical Endpoints**
   ```typescript
   // Stricter rate limiting for authentication endpoints
   XSecurityModule.register({
     rateLimit: {
       maxAttempts: 3,
       decayMinutes: 10,
     },
   });
   ```

## Related Topics

- See [[Token Management]] for detailed token handling
- Check [[Rate Limiting]] for rate limit configuration
- Refer to [[Troubleshooting]] for common issues
- Review [[Environment Variables]] for secure configuration