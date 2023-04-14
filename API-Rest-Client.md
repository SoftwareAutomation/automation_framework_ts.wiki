
$${\color{lightblue}Light \space Blue}$$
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
This Makes a GET request to the specified endpoint with optional payload and headers. 
@param endpoint - The API endpoint to request. - This line provides documentation for the $${\color{lightblue}**endpoint**}$$''parameter, which is a necessary string or an enum value from the 'endpoints' enumeration representing the API endpoint to be requested."

@param payload - Optional payload data to send with the request. - This line provides documentation for the <mark style="background-color: lightblue>'**payload**'</mark> parameter, which is an optional string or object representing the payload data to send with the request.

@param headers - Optional headers to include in the request. - This line provides documentation for the <mark style="background-color: lightblue>'**headers**'</mark> parameter, which is an optional object representing the headers to include in the request.

@returns A Promise that resolves with the Response object returned by the API. - This line provides documentation for the < style="background-color: lightbluemark>**return**</mark> value of the function, which is a Promise that resolves with the Response object returned by the API.

***
