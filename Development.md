# C/C++ development
The following examples require the following headers to be included:
```
#include <stdlib.h>
#include <stdio.h>

#include <liblnk.h>
```

Most of the functions return 1 if successful or -1 on error. The close function is an exception since it returns 0 if successful or -1 on error. More details about the return values can be found in liblnk.h

## Allocate file structure
```
liblnk_error_t *error = NULL;
liblnk_file_t *file   = NULL;

if( liblnk_file_initialize(&file, &error) != 1 )
{
    fprintf(stderr, "Unable to initialize file.\n");

    liblnk_error_free(&error);

    exit(EXIT_FAILURE);
}
```

When calling the liblnk_file_initialize function the file argument must refer to NULL to allocate and initialize a file structure. The error argument is optional and can be NULL. 

The function will return 1 if successful or -1 on error. On error an the library creates an error structure except if error is NULL e.g.
```
liblnk_file_initialize(&file, NULL)
```

The error structure must be freed by calling the liblnk_error_free function.

## Free file structure
```
if( liblnk_file_free(&file, &error) != 1 )
{
    fprintf(stderr, "Unable to free file.\n");

    liblnk_error_free(&error);

    exit(EXIT_FAILURE);
}
```

The function will return 1 if successful or -1 on error. File is set to NULL. The function will also close the file if it was opened.

## Open file
```
filename = "Calculator.lnk";

if( liblnk_file_open(file, filename, LIBLNK_OPEN_READ, &error) != 1 )
{
    fprintf(stderr, "Unable to open file.\n" );

    liblnk_file_free(&file, NULL);
    liblnk_error_free(&error);

    exit(EXIT_FAILURE);
}
```

Liblnk provides both narrow and wide character string functions for filenames. The wide character equivalent of the open function is liblnk_file_open_wide. By default liblnk will only enable wide character string support on Windows since other operating systems have build-in support for UTF-8 narrow character strings.

To compile with wide character support add --enable-wide-character-type=yes to configure, e.g.:
```
./configure --enable-wide-character-type=yes
```

Or on Windows define WINAPI and either ``` _UNICODE ``` or ``` UNICODE ```

When wide character string support is enabled LIBLNK_HAVE_WIDE_CHARACTER_TYPE is defined in <liblnk/features.h>

## Open file-like object
**TODO describe**

liblnk allows to be compiled with file-like object support using libbfio.
The liblnk configure script will automatically detect if a compatible version of libbfio is available.

When libbfio is support is enabled LIBLNK_HAVE_BFIO is defined in <liblnk/features.h>

## Close file
```
if( liblnk_file_close(file, &error) != 0 )
{
    fprintf(stderr, "Unable to close file.\n" );

    liblnk_file_free(&file, NULL);
    liblnk_error_free(&error);

    exit(EXIT_FAILURE);
}
```

## Get local path
**TODO describe**

liblnk_file_get_utf8_local_path

Internally liblnk uses both ASCII and Unicode (UTF-16 little-endian) strings, as stored in the LNK file. ASCII strings in a LNK file contain an extended ASCII string using the codepage of the system it was created on. The liblnk_set_ascii_codepage function allows to set the required codepage for reading and writing. The default codepage is Windows 1252.

Unsupported extended characters are replaced to the Unicode replacement character (U+fffd).

## Also see
* liblnk.h
* man 3 liblnk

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

lnk_file.open("Calculator.lnk")

lnk_file.close()
```

Note that the explicit call to close is not required.

## Open file-like object
```
import pylnk

file_object = open("Calculator.lnk", mode="rb")

lnk_file = pylnk.file()

lnk_file.open_file_object(file_object)

lnk_file.close()
```

Note that the explicit call to close is not required.

## Also see
```
import pylnk

help(pylnk)
help(pylnk.file)
```