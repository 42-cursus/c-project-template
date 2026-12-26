# c-project-template

> Starting point for new 42 C projects.

42 School work.

## Build / Setup

Fetch the `libft` submodule:

```sh
git submodule update --init
```

In the `Makefile`, replace the `foobar` values of `NAME`, `HEADER` and `SRC`, then run `make`.

Optional commit message hook (adds an emoji prefix):

```sh
cp hooks/prepare-commit-msg .git/hooks/
chmod +x .git/hooks/prepare-commit-msg
```

## Usage

| Command | Effect |
|---------|--------|
| `make` | Build |
| `make debug` | Build with AddressSanitizer |
| `make run ARG="..."` | Rebuild and run |
| `make clean` / `make fclean` / `make re` | Clean / remove all / rebuild |

## Structure

- `Makefile`: project Makefile
- `libft/`: [libft](https://github.com/42-cursus/libft) submodule
- `hooks/`: Git hook
- `subjects/`: put subject files here
