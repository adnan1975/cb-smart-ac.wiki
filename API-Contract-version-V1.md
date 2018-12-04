This Document is to show the API contract for V1 , the tool https://jsoneditoronline.org/ was used 

## Device API 

###Request Header 
userId: mac address for the AC to authenticate the device. 
transactionId : unique identifier for the request.

###Request Body 

> `[`
>   `{`
>     `"serialNumber": "string",`
>     `"temperature": 100,`
>     `"humidity": 12,`
>     `"ppm": 12,`
>     `"healthStatus": "enum150"`
>   `},`
>   `{`
>     `"serialNumber": "string",`
>     `"transactionId": "string",`
>     `"temperature": 100,`
>     `"humidity": 12,`
>     `"ppm": 12,`
>     `"healthStatus": "enum150"`
>   `}`
> `]`
