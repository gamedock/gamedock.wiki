## Pagination

**Pagination** mechanism is provided in order to deal with collections of resources that can grow. For performance and efficiency reasons, it is not always possible to get the list of resources in a single HTTP request. Pagination solves this issue. API's users can retrieve chunks of collection by specifying **URLs parameters**, meaning query strings.

- **page**: the page number,
- **size**: the number of items,

Generated HTTP responses return custom HTTP headers which give an insight about the pagination applied to the requested collection of resources.

- **X-Pagination-Page**: the current page,
- **X-Pagination-Page-Size**: the current page size,
- **X-Pagination-Page-Total**: the total of items.

Here is an example of pagination mechanism usage:

```
GET /applications?page=1&size=5 HTTP/1.1
HOST: http://localhost:8080/api 
```

## Sorting

**Sorting** mechanism is provided in order to sort the requested collection of resources. The sorting mechanism requires a criteria through which resources are sorted. This criteria relies, on one hand, on one or more resource attributes. On the other hand, it requires the sorting direction, meaning to sort in **asc**ending or **desc**ending order. API's users can apply data sorting by specifying **URLs parameters**, meaning query strings. 

- **sort**: the resource properties which act as the sorting criteria.

Here is an example of sorting mechanism usage:

```
GET /applications?sort=name,desc HTTP/1.1
HOST: http://localhost:8080/api 
```