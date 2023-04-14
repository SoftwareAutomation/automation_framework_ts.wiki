

***

## getRequest
```/**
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

Here's a breakdown of the documentation:

Makes a GET request to the specified endpoint with optional payload and headers. - This line provides a brief summary of what the function does.

@param endpoint - The API endpoint to request. - This line documents the endpoint parameter, which is a required string or endpoints enum value representing the API endpoint to request.

@param payload - Optional payload data to send with the request. - This line documents the payload parameter, which is an optional string or object representing the payload data to send with the request.

@param headers - Optional headers to include in the request. - This line documents the headers parameter, which is an optional object representing the headers to include in the request.

@returns A Promise that resolves with the Response object returned by the API. - This line documents the return value of the function, which is a Promise that resolves with the Response object returned by the API.

***
