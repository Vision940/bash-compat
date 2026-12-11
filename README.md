<p align="center">
  <a href="https://github.com/VisionEngine">
    <img src="https://raw.githubusercontent.com/VisionEngine/.github/main/assets/vision-engine.png"
         alt="Vision Engine" width="400">
  </a>
</p>

# bash-compat

[![CI](https://github.com/Vision940/bash-compat/actions/workflows/ci.yml/badge.svg)](https://github.com/Vision940/bash-compat/actions/workflows/ci.yml)

## Install
Source bash-compat in .bashrc to make the `bash-compat` command available locally.

The bash-compat file can also be made executable and added to your PATH to be run like a normal command.

## Documentation
    bash-compat [-v VER[,VER] [-v VER ...]] [-p PKG[,PKG] [-p PKG ...]] [-m MINVER] [-h] CALL

        bash-compat tests provided CALL with every major/minor version of bash since 3.0

        -v: limit versions to VER(s) specified (comma separated or multiple -v options)

        -p: install specified PKG(s)           (comma separated or multiple -p options)

        -m: test for all versions >= MINVER

        -h: print this help


        bash-compat runs commands from ${BC_WORKDIR:-$PWD} mounted as /testdir

        bash-compat inserts CALL into a heredoc script run in a container for the specified version

        bash-compat will exit if CALL fails to execute for the currently running version

## GitHub Actions
`bash-compat` can be run as an action in CI testing.

```yaml
- uses: actions/checkout@v4

- uses: Vision940/bash-compat@v1.0.0
  with:
    command: 'echo "$BASH_VERSION"'
```

The action inputs are the same as the CLI inputs. The valid action input fields are:

    min-version
    versions      (comma-separated)
    packages      (comma-separated)
    command       (required)

The action simply passes the inputs provided to the `bash-compat` command, and it succeeds if the command succeeds on all specified versions.

The repository in which the action is running is mounted as `/testdir`.

Docker is required in the action runner for `bash-compat` to work.

## Examples
`bash-compat -v 4.4,3.0 'bash /testdir/script.sh'`

`bash-compat -v 3.1 -m 4.2 'echo $BASH_VERSION'`

`bash-compat -m 5.3 '{ test=${ ls; }; echo $test; }'`

`bash-compat -v 5.3 'test=${ ls; }; echo $test'`

`bash-compat -p sed -p gawk '{ sed --help; gawk --help; }'`

`bash-compat help echo`

`bash-compat fail this`

`bash-compat -h`


## Notes
bash-compat uses the env var `CONTAINER_RUNTIME` to run the containers (default `sudo docker`)

bash-compat uses the default image for `bash:MAJOR.MINOR` for the `CONTAINER_RUNTIME` specified

