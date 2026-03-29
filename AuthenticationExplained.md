# Authentication Explained: When to Use Basic, Bearer, OAuth2, JWT & SSO
![alt text](image-184.png)
Before a system can authorize or restrict anything, it needs to know the identity of the requester.
![alt text](image-185.png)
That's what authentication does - it verifies that person or system trying to access your app is legit.
In this post, you'll learn how modern apps handle authentication, from basic tokens to OAuth flows and Single Sign-On.

## What is Authentication?

Authentication is the first gate.

Before you can access data or perform actions, the system needs to know who you are.
![alt text](image-186.png)
Once identity is confirmed, the the system can move on to what you're allowed to do - that's authorization, which we'll cover on the next lession.

## Basic Authentication

Basic authentication is the oldest method, username and password are encoded and sent with every request.
![alt text](image-187.png)
It's simple, but insecure unless wrapped in HTTPs. That's why it's almost never used in production anymore.

## Bearer Tokens

Beare tokens are more secure. Instead of a password, you send a token with each request.
![alt text](image-188.png)
The server checks the token and, if valid, grants access.

This is the standard approach in API design today. It's fast, stateless, and because of thatm it's easy to scale.

## OAuth2 and JWTs

OAuth2 is a protocol that lets users log in through a trusted provider - like Google or GitHub - without sharing paswords with your app.

![alt text](image-189.png)

The provider gives you an access token, usually in the form of a JWT, which is a signed object that contains user info.

JWTs are also stateless, which means you don't need to store sessions. The server just verifies the token and reads the data inside.

## Access and Refresh Token

Modern systems use short-lived access tokens for API calls and long-lived refresh tokens to stay logged in.
When the access token expires, the refresh token quietly gets a new one behind the scenes.
![alt text](image-190.png)
This way, users don’t have to log in again, and your system stays secure.

## Single Sign-On (SSO) and Identity Protocols

SSO lets users log in once and access multiple services.

Behind the scenes, it’s powered by identity protocols like OAuth2 and SAML.

![alt text](image-191.png)

OAuth2 is used in most modern apps, like “Login with Google.”

SAML is older and XML-based, but still common in companies that use things like Salesforce or internal dashboards.

These are identity protocols, meaning they define how apps securely exchange user login info.

