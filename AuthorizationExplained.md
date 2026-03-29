# Authorization Explained: When to Use RBAC, ABAC, ACL & More
![alt text](image-192.png)

Authorization is the step that comes after authentication.

One a login request is approved, meaning the system knows who the user is, the next question becomes: What are the allowed to do?

That's where authorization kicks in. It's the foundation of controlling access, enforcing security, and proctecting privacy across modern systems.

![alt text](image-193.png)

In this post, you’ll learn how real applications manage permissions using the 3 most common authorization models — RBAC, ABAC, and ACL — plus how tools like OAuth2 and JWTs help enforce these rules in production.

# What Is Authorization?

Authorization is the process of determining which actions or resources a user is allowed to access after they’ve been authenticated.

- Authentication = Who is this user?

- Authorization = What are they allowed to do?

![alt text](image-194.png)

## Real-World Example
![alt text](image-195.png)
Authentication confirms your identity.
But whether you can push code, review pull requests, or delete a repo, that’s all defined by GitHub’s authorization rules.

# The 3 Main Authorization Models

Most systems use one or a combination of the following models:
 ![alt text](image-196.png)

## 1. Role-Based Access Control (RBAC)
In RBAC, users are assigned roles, and roles have specific permissions.

- Admin → full access
- Editor → can update content
- Viewer → read-only

![alt text](image-197.png)

RBAC is widely used because it’s simple, scalable, and easy to manage. You’ll see it in systems like Stripe dashboards, CMS tools, and most admin panels.

## 2. Attribute-Based Access Control (ABAC)

ABAC defines access based on user or resource attributes, and even contextual factors like time or location.
![alt text](image-198.png)

This makes it highly flexible. You could:
- Restrict access to features by department
- Limit actions to certain hours
- Combine user and resource metadata for precise policies

## 3. Access Control Lists (ACL)
In ACL-based systems, each resource has its own list of permissions for specific users or groups.
![alt text](image-199.png)

Example: In Google Drive, every file has its own ACL defining who can view, comment, or edit. This approach is highly granular, but harder to scale when managing millions of resources — unless well-abstracted.

# How Real Apps Use Authorization
Here’s how popular platforms implement these models:
- GitHub: Combines RBAC (owner, collaborator) with repo-level permissions
- Stripe: Defines roles like developer, support, or billing admin
- Firebase: Uses a rule-based engine where developers define access conditions for each resource (a flexible mix of RBAC + ABAC)

# OAuth2: Delegated Authorization
OAuth2 is a protocol that lets users grant access to their data in one system to another system without sharing their credentials.

Example: You let a third-party app read your GitHub repos. GitHub doesn’t give them your password; it gives them a token with specific permissions.
OAuth2 defines that flow securely.

![alt text](image-200.png)

This is known as delegated authorization, and it’s used in “Login with Google”, “Connect to Slack”, and many APIs.

# Token-Based Authorization (JWTs, Bearer Tokens)

After a user logs in, most systems issue an access token (often a JWT) that contains key information like:

- User ID
- Roles or scopes
- Expiration time

![alt text](image-201.png)

When the client sends this token with a request, the backend:

1. Verifies it

2. Reads the claims

3. Checks what actions the user is allowed to perform (using RBAC, ABAC, etc.)

*Tokens carry identity, but your backend defines permission logic.*

Tokens are a transport mechanism, not a decision-making engine.

## Putting It All Together
Authorization isn’t just about who got in, it’s about controlling what happens after.

To recap:

- RBAC: Define roles and assign permissions (simple, scalable)
- ABAC: Use attributes and conditions for fine-grained rules
- ACL: Attach access lists to each resource (granular, but harder to scale)
- OAuth2 and JWTs: Enforce those rules across systems and clients

Most real systems blend these models to balance flexibility, performance, and security.




