# Main options
```
```
# Logging options
```
# Logging settings
# Supported log levels:
#   0=>None(no messages)
#   1=>Infomation(only errors and warning are recorded)
#   2=>Verbose(including errors, warnings, and verbose logs)
#   3=>Debug(including errors, warnings and all debugging messages)
# The following lines will enable this experimental logging feature.
log-level 3
log /tmp/libtpm2-pk11.log
```
`stderr` and `stdout` can be used as keywords here. For example:
```
log-level 3
log stderr
```