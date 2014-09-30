# Python development

## Get version
```
import pylnk

pylnk.get_version()
```

## Open file
```
import pylnk

lnk_file = pylnk.file()

lnk_file.open("calc.lnk")

lnk_file.close()
```

**Note that the explicit call to close is not required.**

## Open file using a file-like object
```
import pylnk

file_object = open("calc.lnk", "rb")

lnk_file = pylnk.file()

lnk_file.open_file_object(file_object)

lnk_file.close()
```

**Note that the explicit call to close is not required.**

## Also see
```
import pylnk

help(pylnk)
help(pylnk.file)
```

