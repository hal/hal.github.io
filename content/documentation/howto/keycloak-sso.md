---
title: "Keycloak SSO"
date: 2018-06-19T11:29:20+01:00
description: "Describes how HAL authentication works with Keycloak SSO"
icon: "/img/shield.png"
toc: true
weight: 40
---
{{< callout warning >}}
This page describes the Keycloak adapter subsystem, which is deprecated. Newer WildFly versions secure the management console using the built-in `elytron-oidc-client` subsystem instead. See the [WildFly documentation](https://docs.wildfly.org/) for details.
{{</ callout >}}

When WildFly is configured to authenticate users with Keycloak SSO, HAL supports authentication as follows:

- HAL redirects the login attempt to the Keycloak server and, if successful, redirects back to HAL.
- HAL provides a logout option that calls the Keycloak logout page. It is displayed under the username in the header.
- HAL displays basic Keycloak settings on the Access Control page.
- HAL displays a link to the user profile on the Keycloak server.
- HAL points the Access Control link on the homepage to the Keycloak server URL.

The WildFly access control mechanism for managing users and roles should be disabled, because users and roles are managed in the Keycloak server. However, RBAC continues to work in WildFly to fine-tune permissions.

**How to set up WildFly to use Keycloak authentication**

- [How to install the Keycloak WildFly adapter binaries](https://www.keycloak.org/docs/latest/securing_apps/index.html#jboss-eap-wildfly-adapter)

**Warning**

- Authentication only works with standalone servers, as the WildFly Keycloak adapter doesn't support domain mode.

# Login attempt

{{< imgflow src="/img/documentation/keycloak-auth.png" float="right" >}}
When users access the HAL management console, they are redirected to the Keycloak server, which presents the login form.

{{</ imgflow >}}

# Access Control

{{< imgflow src="/img/documentation/access-control-sso.png" float="left" >}}

The Access Control top-level category shows basic Keycloak settings:

- User information
- Keycloak server URL
- Keycloak account profile
- Realm name
- Realm public key

If RBAC is not enabled, a warning at the top informs the user that there is no role-based access control and offers an option to enable it.

The "Logout" option is available in the header.

{{</ imgflow >}}

# Account Profile

{{< imgflow src="/img/documentation/keycloak-acct-mgmt.png" float="right" >}}

To view and edit basic user information, use the link on the Access Control page, which redirects to the Keycloak account page. This page lets users:

- Edit name and email.
- Change password.
- List all login sessions.
- Log out of all sessions.
- List the Keycloak applications the user is entitled to log in to.

{{</ imgflow >}}

# Keycloak Adapter Subsystem

{{< imgflow src="/img/documentation/keycloak-subsystem.png" float="left" >}}

The Keycloak adapter subsystem can be managed using the HAL model browser, which provides full management capabilities for the subsystem.

{{</ imgflow >}}

