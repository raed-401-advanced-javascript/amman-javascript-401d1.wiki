The Router API is a REST API exposed by the Admin Node Manager. The Router API provides a mechanism for routing API requests intended for API Servers, the intended API Server may be:

local to the Admin Node Manager
remote from the Admin Node Manager
As the Node Manager is the only process that can communicate directly with an API Server all requests intended for an API Server must pass through the Router API on the Admin Node Manager. Examples of APIs intended for API Servers which get routed via the Router API include the Traffic Monitor API, the Monitoring API etc.

