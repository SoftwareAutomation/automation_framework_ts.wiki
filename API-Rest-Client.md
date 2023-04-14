
***

## getRequest


`/**`
 `* Makes a GET request to the specified endpoint with optional payload and headers.`
 `* `
 `* @param endpoint - The API endpoint to request.`
 `* @param payload - Optional payload data to send with the request.`
 `* @param headers - Optional headers to include in the request.`
 `* @returns A Promise that resolves with the Response object returned by the API.`
 `*/`
```export const getRequest = async (endpoint: endpoints | string, payload: string | object, headers?: object): Promise<Response> => {
    return (payload && headers) ? await request.get(endpoint).set(headers).send(payload)
        : payload ? await request.get(endpoint)
            .send(payload) : await request.get(endpoint)
}

This Makes a GET request to the specified endpoint with optional payload and headers. 
@param endpoint - The API endpoint to request. - This line provides documentation for the '**_endpoint_**' parameter, which is a necessary string or an enum value from the 'endpoints' enumeration representing the API endpoint to be requested."

@param payload - Optional payload data to send with the request. - This line provides documentation for the '**_payload_**' parameter, which is an optional string or object representing the payload data to send with the request.

@param headers - Optional headers to include in the request. - This line provides documentation for the '**_headers_**' parameter, which is an optional object representing the headers to include in the request.

@returns A Promise that resolves with the Response object returned by the API. - This line provides documentation for the '**_return_**' value of the function, which is a Promise that resolves with the Response object returned by the API.

***

## postRequest
### `postRequest(endpoint: endpoints, payload: string | object, headers?: object): Promise<Response>`

Sends a POST request to the specified endpoint with optional payload and headers.

#### Parameters
- `endpoint` (type: `endpoints`): The API endpoint to send the POST request to.
- `payload` (type: `string | object`, optional): Optional data to include in the request body.
- `headers` (type: `object`, optional): Optional HTTP headers to send with the request.

#### Return value
A Promise that resolves with the `Response` object returned by the API.

#### Example usage
```typescript
const response = await postRequest('/api/users', { name: 'John', age: 30 }, { Authorization: 'Bearer abc123' });
console.log(response.status); // 201
console.log(response.body); // { id: 123, name: 'John', age: 30 }

***

