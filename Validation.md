Depending on the situation, payloads may be submitted the to gamification platform. They are sent through HTTP requests. The processing of HTTP requests may cause validation errors. This typically occurs when processing POST/PUT requests. On such occasions, error descriptions are sent back as the response payload.

## Errors

- [CompilableJavaScript](#CompilableJavascript)
- [NotNull](#NotNull)
- [Pattern](#Pattern)
- [Size](#Size)

### CompilableJavascript <a name="CompilableJavascript"></a>

The JavaScript function does not compile.

### NotNull<a name="NotNull"></a>

The field is missing.

### Pattern<a name="Pattern"></a>

The field value does not match a pattern.

### Size<a name="Size"></a>

The field value is too short/long.

## Feedback

A feedback is returned to the request emitter when the request validation results to a validation error. This feedback lists all the errors which made the validation failed. Each error is described in a very convenient way so the request emitter may know exactly why the validation failed. The description includes the reason of the error, its location, the type of the location and a message providing more information regarding the reason of the error.
