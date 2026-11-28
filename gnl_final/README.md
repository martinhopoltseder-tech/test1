*This activity has been created as part of the 42 curriculum by <login1>.*

# Get Next Line

## Description

Get Next Line is a C project from the 42 curriculum. It implements
`char *get_next_line(int fd);`, which returns one line per call from a file
descriptor, including the terminating newline when present. It works with
regular files and standard input (`fd = 0`). At the end of the input, or on a
read/allocation error, the function returns `NULL`.

The project introduces static local variables, file descriptors, dynamic memory
allocation and incremental reading.

## Project Files

| File | Purpose |
| --- | --- |
| `get_next_line.c` | Main function, reading loop and cleanup helper. |
| `get_next_line_utils.c` | String and line extraction helpers. |
| `get_next_line.h` | Prototypes, includes and compile-time definitions. |
| `README.md` | Project documentation and algorithm explanation. |

A separate `main.c` and `xfiles.txt` may be created locally for testing; they
are not part of the required source files for submission.

## Algorithm and Design Choices

The function uses a **static pointer named `stash`** to retain text already read
but not yet returned. A normal local pointer would not preserve its value
across calls. This is necessary because one `read()` call may read beyond the
first newline.

1. Validate the file descriptor and `BUFFER_SIZE`.
2. Look for the separator in `stash`. If it is already present, do not read
   again; the next line is already available.
3. Otherwise, read up to `BUFFER_SIZE` bytes at a time into a temporary buffer.
   Add a `\0` terminator after the bytes actually received and append them to
   `stash` using newly allocated memory.
4. Stop reading as soon as the separator is found, the end of input is reached,
   or a read error occurs. A positive short read is not necessarily EOF.
5. Allocate `line` containing the first line, including the separator if one
   exists. Allocate `rest` containing any characters after the separator.
6. Free the old `stash`, assign the newly allocated `rest` to `stash`, and
   return `line`. The caller owns `line` and must free it.
7. On EOF with no remaining characters, return `NULL`. On errors, release
   allocated memory and return `NULL`.

For example, with `BUFFER_SIZE=8`, a first read of `"Hallo\nWe"` produces
`line = "Hallo\n"` and stores `"We"` for the next call. The next read can
complete `"Welt\n"`. The implementation therefore avoids reading the entire
file into memory before returning lines.

The mandatory implementation uses one static `stash` and is intended for one
file descriptor at a time; it does not maintain independent state for multiple
interleaved file descriptors.

## Helper Functions

| Function | Responsibility | Similar Libft concept |
| --- | --- | --- |
| `gnl_free` | Free a pointer and return `NULL`. | `free` (libc) |
| `gnl_read` | Read chunks and accumulate them in `stash`. | No direct equivalent |
| `gnl_strlen` | Count characters up to `\0`. | `ft_strlen` |
| `gnl_find_sep` | Find a character and return a pointer to it or `NULL`. | `ft_strchr` |
| `gnl_join` | Allocate a concatenation of two strings. | `ft_strjoin` |
| `gnl_line` | Allocate the first line through the separator. | `ft_substr` |
| `gnl_rest` | Allocate the text following the separator. | `ft_substr` |

The helper implementations are tailored to this project and are not
necessarily exact replacements for the Libft functions listed above.

## Buffer Size and Separator

The header supplies a default buffer size if none is given at compilation:

```c
# ifndef BUFFER_SIZE
#  define BUFFER_SIZE 42
# endif

# define SEPARATOR '\n'
```

`BUFFER_SIZE` controls the maximum number of bytes requested per `read()` call.
It can be overridden with `-D BUFFER_SIZE=n`. The `SEPARATOR` macro centralizes
the character used for splitting lines; the mandatory 42 behavior requires it
to remain `\n`. Changing it to another character is only an extension or
experiment, not the required Get Next Line behavior. The string terminator
`\0` must not be changed.

## Instructions

Create a local test file named `main.c` (with your usual 42 file header) and
use the following example to read a file to completion:

```c
#include "get_next_line.h"
#include <fcntl.h>

int	main(void)
{
	int		fd;
	char	*line;

	fd = open("xfiles.txt", O_RDONLY);
	if (fd == -1)
		return (1);
	line = get_next_line(fd);
	while (line != NULL)
	{
		write(1, line, gnl_strlen(line));
		free(line);
		line = get_next_line(fd);
	}
	close(fd);
	return (0);
}
```

Create `xfiles.txt` containing multiple lines, then compile:

```sh
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 \
    get_next_line.c get_next_line_utils.c main.c -o gnl
./gnl
```

To test the default size, omit `-D BUFFER_SIZE=42`. Also test with
`-D BUFFER_SIZE=1` and `-D BUFFER_SIZE=9999`.

To test standard input, replace the `open(...)` assignment in the local test
program with `fd = 0;`, recompile, run `./gnl`, type a line and press Enter.
Send EOF with Ctrl+D on a Unix terminal. The test program may then close
file descriptor 0 as it exits.

## Memory Management and Testing

`gnl_join`, `gnl_line` and `gnl_rest` allocate memory. The old stash and
temporary buffers must be freed when no longer needed; the returned line must
be freed by the caller. Test empty inputs, blank lines, long lines, input
without a final newline, EOF, invalid descriptors, read errors and allocation
failures. Memory-checking tools can help detect leaks and invalid accesses.

The `.c` and `.h` source files must comply with the 42 Norm, including the
standard 42 header, the function length limit and the formatting rules.
Markdown itself is not a C source file and is not checked by Norminette as C.
The test program is illustrative and should be kept separate from the required
submission files.

## Resources and AI Use

- 42 Get Next Line subject (version 1.3), mandatory part and README requirements.
- 42 Norm (version 4.1).
- The C/POSIX documentation for `read(2)`, `malloc(3)` and `free(3)`.
- AI assistance was used to explain C concepts (pointers, static storage,
  buffers and memory ownership), review the project structure, suggest test
  cases.
