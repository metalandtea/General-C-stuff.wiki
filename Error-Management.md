## Error Codes
```c
typedef enum{
    ERR_DEFAULT,
    ERR_BUFFER_NULL,
    ERR_BUFFER_OUT_OF_BOUNDS,
    ERR_DS_FULL,
    ERR_DS_EMPTY_ON_CALL,
} ERROR_CODE;
```
## Functions

```c
void throwError(int _error_code);
```
Print the error to terminal(based on error code) and exit with exit code `_error_code`.
```c
void throwWarning(int _error_code);
```
print the error but do not exit with the exit code.

