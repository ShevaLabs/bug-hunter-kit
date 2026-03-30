# SaaS User Management Testing Checklist

## Authentication

### Sign Up
- [ ] Email validation (format, uniqueness)
- [ ] Password strength requirements enforced
- [ ] Password confirmation match
- [ ] Email verification required before access
- [ ] Rate limiting on registration (prevent spam)
- [ ] CAPTCHA on repeated attempts
- [ ] Welcome email sent
- [ ] Trial/start plan auto-assigned

### Login
- [ ] Valid credentials grant access
- [ ] Invalid credentials show generic error (no user enumeration)
- [ ] Account lockout after N failed attempts
- [ ] Remember me functionality
- [ ] Session timeout after inactivity
- [ ] Concurrent session handling
- [ ] Force logout from all devices
- [ ] OAuth/SAML SSO integration

### Password Management
- [ ] Forgot password email sent
- [ ] Reset link expires after time/use limit
- [ ] Old password cannot be reused (history)
- [ ] Password change requires current password
- [ ] Notification email on password change

## User Roles & Permissions

### Role Hierarchy
| Role | Typical Permissions |
|------|-------------------|
| Super Admin | Full system access, billing, user management |
| Admin | User management, settings, no billing |
| Manager | Team management, reports, limited settings |
| User | Basic functionality, own data only |
| Viewer | Read-only access |

### Permission Testing
- [ ] Role assignment restricts/allows expected actions
- [ ] UI elements hidden for unauthorized permissions
- [ ] API endpoints reject unauthorized requests (server-side check)
- [ ] URL manipulation cannot bypass permissions
- [ ] Permission changes take effect immediately (no relogin required)
- [ ] Permission inheritance (group/team → user)

### Multi-Tenancy Isolation
- [ ] User A (Tenant 1) cannot access Tenant 2 data
- [ ] Admin of Tenant 1 cannot see Tenant 2 users
- [ ] Global admin can access all tenants (audit trail)
- [ ] Tenant-specific settings isolated
- [ ] Custom domains mapped correctly per tenant

## Team/Organization Management

### Invitations
- [ ] Invite by email (existing and new users)
- [ ] Invite link expiration
- [ ] Role pre-selection in invite
- [ ] Bulk invitation (CSV upload)
- [ ] Invite acceptance flow
- [ ] Duplicate invite handling

### Member Management
- [ ] Remove member (immediate access revocation)
- [ ] Transfer ownership
- [ ] Member activity log
- [ ] Deactivated vs. deleted accounts
- [ ] Data retention on member removal (reassign vs. delete)

### Groups/Teams
- [ ] Create/edit/delete groups
- [ ] Add/remove members from groups
- [ ] Permission templates for groups
- [ ] Nested groups (if supported)
- [ ] Group-based resource access

## Profile Management

### Basic Profile
- [ ] Edit name, email, avatar
- [ ] Email change requires verification
- [ ] Avatar upload (size, format limits)
- [ ] Profile visibility settings (public/organization/private)

### Preferences
- [ ] Language selection
- [ ] Timezone
- [ ] Date/time format
- [ ] Notification preferences (email, in-app, SMS)
- [ ] Theme (light/dark)

### Security Settings
- [ ] Two-factor authentication (TOTP, SMS, hardware key)
- [ ] Backup recovery codes
- [ ] Active sessions list + revoke
- [ ] Login history/audit log
- [ ] API key management (generate, revoke, scope)

## Audit & Compliance

### Audit Logging
- [ ] User creation logged
- [ ] Login/logout logged (IP, timestamp, user agent)
- [ ] Permission changes logged
- [ ] Data export logged
- [ ] Settings changes logged
- [ ] Log retention policy enforced
- [ ] Logs immutable (tamper-proof)

### Data Privacy (GDPR/CCPA)
- [ ] Right to access (export user data)
- [ ] Right to deletion (anonymize or hard delete)
- [ ] Consent management (marketing emails)
- [ ] Data processing agreement acknowledged
- [ ] Privacy policy acceptance tracked

## Impersonation & Support

### Admin Impersonation
- [ ] Super admin can impersonate user (for support)
- [ ] Impersonation logged separately
- [ ] Clear visual indicator during impersonation
- [ ] Cannot escalate privileges during impersonation
- [ ] Session terminates on impersonation end

## Edge Cases

- [ ] Deleted user email can be reused (after grace period?)
- [ ] User with pending invites deleted
- [ ] Last admin cannot remove self (ownership transfer required)
- [ ] SSO user tries password login (and vice versa)
- [ ] User disabled at tenant level vs. global level