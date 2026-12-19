# Securing an MCP Server Endpoint

[← Back to API Index](../reference.md)

---

## KB Topic: Securing an MCP Server Endpoint

### Description
SmartClient can expose your DataSources to AI agents as an MCP (Model Context Protocol) server, where each operation on each DataSource becomes a callable tool. Every such call runs the full [Declarative Security](declarativeSecurity.md#kb-topic-declarative-security) system: the same `requiresAuthentication`, `requiresRole` and `ownerIdField` rules that protect your DataSources from browsers protect them from agents, and there is nothing MCP-specific to configure to get that. Tool listings are filtered by those same rules, so an agent is shown only the tools the authenticated user could actually invoke: the model is not offered operations that are certain to fail, and the shape of data a user cannot reach is not disclosed to them.

What you must supply is the authenticated user.

#### Authentication is a layer in front, not part of MCP
Declarative Security is the shared part: it reads the user and roles from the request and applies your rules, regardless of what put them there. What differs between callers is how identity gets onto the request in the first place.

In a browser application, that is already solved and nothing here changes it: the user logs in once, Tomcat maintains a stateful servlet session, and every subsequent `IDACall` request arrives carrying that session's identity automatically.

An agent has no session and no cookie, so there is nothing to carry. Each MCP request stands alone and presents a credential of its own -- normally an OAuth 2.0 bearer token -- so something has to turn that credential into a user and roles. That is a Servlet Filter mapped to the MCP endpoint's URL, and it is an application concern: identify the user from the token, then wrap the incoming request in a `com.isomorphic.servlet.ISCHttpServletRequest` and call its `setUserPrincipal()` and `setUserRoles()` methods before passing it on down the filter chain. That is the whole integration. Those two calls are what `getRemoteUser()` and `isUserInRole()` report downstream, so everything in Declarative Security then just works, with nothing further to wire up.

Such a filter is an addition scoped to the endpoints whose callers authenticate per request -- your MCP endpoint, and a stateless REST endpoint if you expose one. It does not replace session-based login, and has no effect on the browser traffic of an existing application.

Three dialogs are commonly confused with this, and none of them is shown by your server:

*   the agent's own “allow this tool to run?” confirmation, which is user interface in the agent application, and which your server never learns about;
*   the login and consent screens of an OAuth authorization server, shown in a browser that the _agent_ opens, to a server that is not yours;
*   a browser session's login form, which is irrelevant here: an agent is not a browser and holds no cookie.

Your endpoint's only responsibility in that flow is to answer an unauthenticated request in a way that tells the agent where to go to authenticate, which is covered below.
#### Tokens are an OAuth concern, not a SmartClient one
Standing up or connecting to an authorization server, and validating and reading the tokens it vends, are OAuth 2.0 matters that have nothing to do with your DataSources, and are specified by the Model Context Protocol rather than left to each server to invent. The specification treats an MCP server as an OAuth 2.0 _resource server_ — it validates tokens and never issues them — and covers what your endpoint owes a real MCP client: how to answer an unauthenticated request so the agent can discover where to authenticate, how to verify that a token was issued for your endpoint and not some other service, and which status codes to return. See [Authorization](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization) and its companion [Security Best Practices](https://modelcontextprotocol.io/specification/2025-06-18/basic/security_best_practices).

**Serve the endpoint over HTTPS.** A bearer token is a password in a header.

During development, a filter that maps a handful of well-known token strings to fixed users and roles makes every Declarative Security path testable with no identity provider at all.

#### Behavior worth knowing
A request with no credential at all is _unauthenticated_, not rejected: it reaches the DataSource and is then refused by `requiresAuthentication`, so the failure arrives as an authorization failure from the operation rather than as an HTTP `401` from the endpoint. That is correct, and is also why a filter that answers an unauthenticated request with the discovery `401` the specification describes gives agents a considerably better experience.

### See Also

- [declarativeSecurity](declarativeSecurity.md#kb-topic-declarative-security)

---
