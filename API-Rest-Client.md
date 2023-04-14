
***

## getRequest


``` typescript
/**
 * Makes a GET request to the specified endpoint with optional payload and headers.
 * 
 * @param endpoint - The API endpoint to request.
 * @param payload - Optional payload data to send with the request.
 * @param headers - Optional headers to include in the request.
 * @returns A Promise that resolves with the Response object returned by the API.
 */
export const getRequest = async (endpoint: endpoints | string, payload: string | object, headers?: object): Promise<Response> => {
    return (payload && headers) ? await request.get(endpoint).set(headers).send(payload)
        : payload ? await request.get(endpoint)
            .send(payload) : await request.get(endpoint)
}
```

This Makes a GET request to the specified endpoint with optional payload and headers. 
@param endpoint - The API endpoint to request. - This line provides documentation for the '**_endpoint_**' parameter, which is a necessary string or an enum value from the 'endpoints' enumeration representing the API endpoint to be requested."

@param payload - Optional payload data to send with the request. - This line provides documentation for the '**_payload_**' parameter, which is an optional string or object representing the payload data to send with the request.

@param headers - Optional headers to include in the request. - This line provides documentation for the '**_headers_**' parameter, which is an optional object representing the headers to include in the request.

@returns A Promise that resolves with the Response object returned by the API. - This line provides documentation for the '**_return_**' value of the function, which is a Promise that resolves with the Response object returned by the API.

***

## postRequest

### Code Sample:
``` typescript
/**
 * Sends a POST request to the specified endpoint with the given payload and headers (if provided).
 *
 * @param endpoint Specifies the endpoint to which the request should be sent.
 * @param payload Specifies the data to be sent as the request payload. This can be a string or an object.
 * @param headers Specifies any additional headers to be included in the request.
 * @returns A Promise that resolves to a Response object representing the response from the server.
 */
export const postRequest = async (
  endpoint: endpoints,
  payload: string | object,
  headers?: object
): Promise<Response> => {
  return headers ?  await request.post(endpoint).set(headers).send(payload) : await request.post(endpoint).send(payload)
}
```
### Function definition 
This example defines a function named postRequest that takes three parameters: endpoint, payload, and headers (optional). The endpoint parameter specifies the URL of the endpoint to which the request should be sent. The payload parameter specifies the data to be sent as the request payload, which can be either a string or an object. The headers parameter is an optional object that specifies any additional headers to be included in the request.

The function returns a Promise that resolves to a Response object representing the response from the server. Inside the function, it sends a POST request to the specified endpoint with the given payload and headers using the request library. If the headers parameter is not provided, it sends the request without any additional headers.
***

