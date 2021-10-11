# BlueBubbles Server REST API

**NOTE: The REST API is currently only compatible with https Ngrok or Dynamic DNS connections with valid SSL certificates (when used in a Browser). We hope to add support for LocalTunnel in the near future. If you plan to use the REST API in a non-browser, it should work as expected

**NOTE 2: The REST API requires server version 0.2.0 or greater.

## API Documentation

Documentation and Postman Collection can be found here:

https://documenter.getpostman.com/view/765844/UV5RnfwM

## Authentication

Most requests require authentication. Simply add the query parameter `guid` (aliases include `password` & `token` to the end of the request URL, with the server password as the value.

For example: `https://some-url.ngrok.io/api/v1/ping?guid=password`

## Response Format

All requests are returned with the basic format as below:

```
{
    status: (int) Status Code,
    message: (String) Status Message,
    data: (Variable)
}
```

Or in the case of an error:

```
{
    status: (int) Status Code,
    message: (String) Status Message,
    error: {
        type: (String) Error Type,
        error: (String) Error Message
    },
    data?: (any)
}
```