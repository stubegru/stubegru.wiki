Every PHP backend script should return a JSON object with at least the following properties:

````json
{
"status" : "success|error",
"message" : "description of the operation"
}