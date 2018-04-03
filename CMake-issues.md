Replace `SHARED` into `MODULE`
```
add_library(tpm2-pk11 SHARED ${SRC_LIST})
```

```
add_library(tpm2-pk11 MODULE ${SRC_LIST})
```