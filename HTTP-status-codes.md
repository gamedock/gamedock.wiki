**HTTP status codes** are returned when processing HTTP requests. Some of these codes refer to errors, others refer to normal behaviors.

The gamification platform is likely to return the following HTTP status codes depending on the context.

- **200 - OK**. This code is returned when GET/PUT requests are successfully processed. The requested/submitted is returned as the response payload.

- **201 - Created**. This code is returned when POST requests are successfully processed. The response sets the HTTP Location header. This header targets the created resource. The created resource is returned as the response payload.

- **202 - Accepted**. This code is returned when POSTed events are successfully processed by the event processing engine.

- **204 - No Content**. This code is returned when DELETE request are successfully processed. The target resource is deleted.

- **404 - Not found**. This code is returned when GET/PUT/DELETE request failed. The targeted resource was not found.

- **409 - Conﬂict**. This code is returned when POST/PUT requests failed. Data integrity generated a conflict.

- **422 - Unprocessable Entity**. This code is returned when POST/PUT requests failed. Invalid payloads were submitted.

- **500 - Internal Server Error**. This code is returned when an internal server error occurs.

Other than these HTTP status code, the gamification platform does not provide additional information in case of encountered error.