# Introduction

Not sure if Stormpath Laravel Auth Driver is for you? Read along, and I’ll help you decide whether or not Stormpath Laravel Auth Driver is a good fit for your project!

## What does this library do?

This library will allow you to replace the built in auth drivers used inside of Laravel and replace them with Stormpath. This allows you to use all the existing Auth facade features that you are already use but communicate with Stormpath instead of your local database. Using this drop in auth driver will make it so your application will have very limited to no code changes at all for authentication.

## What is Stormpath?
Stormpath is a hosted API service for creating and managing user accounts. Stormpath manages the following tasks for your application:

* Create & Edit user accounts and user data.
* Organize users with groups and roles.
* Store data on user objects.
* Securely store all user data (compliance)
* Customize group permissions (groups, roles, etc.).
* Handle complex authentication and authorization patterns.
* Log users in via social login with Facebook and Google OAuth.
* Generate and authenticate OAuth2 password grant tokens.

Stormpath is used as a simple REST API, over HTTP. This means that we can operate in almost any software environment. For instance, if you wanted to create a new user account with a given an email address and password, you could send Stormpath an `HTTP POST` request and Stormpath would create a new user account for you, and store it securely on Stormpath’s cloud service.

## Who Should Use Stormpath
Stormpath is a great service, but it’s not for everyone!

You might want to use Stormpath if:

* You want to make user creation, management, and security as simple as possible 
* User security is a top priority. We’re known for our security.
* Scaling your userbase is a potential problem (Stormpath handles scaling your users transparently).
* You need to store custom user data along with your user’s basic information (email, password).
* You would like to have automatic email verification for new user accounts.
* You would like to configure and customize password strength rules.
* You’d like to keep your user data separate from your other applications to increase platform stability / availability.
* You are building a service oriented application, in which multiple independent services need access to the same user data.
* You are a big organization who would like to use Stormpath, but need to host it yourself (Stormpath has an on-premise system you can use internally).
* Basically, Stormpath is a great match for applications of any size where security, speed, and simplicity are top priorities.

You might **NOT** want to use Stormpath if:

* You are building an application that does not need user accounts.
* Your application is meant for internal-only usage.
* You aren’t worried about user data / security much.
* You aren’t worried about application availability / redundancy.
* You want to roll your own custom user authentication.

Want to use Stormpath? OK, great! Let’s get started!