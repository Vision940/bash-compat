# bash-compat
## Install
Source bash-compat in .bashrc to make the `bash-compat` command available locally.

The bash-compat file can also be made executable and added to your PATH to be run like a normal command.

## Documentation
    bash-compat [-v VER[,VER] [-v] VER ...]] [-p PKG[,PKG] [-p] PKG ...]] [-m MINVER] [-h] CALL

        bash-compat tests provided CALL with every major/minor version of bash since 3.0

        -v: limit versions to VER(s) specified (comma separated or multiple -v options)

        -p: install specified PKG(s)           (comma separated or multiple -p options)

        -m: test for all versions greater than MINVER

        -h: print this help


        bash-compat links $PWD into /testdir in the tested containers for script calls

        bash-compat inserts CALL into a heredoc script run in a container for the specified version

## Examples
`bash-compat -v 4.4,3.0 'bash /testdir/script.sh'`

`bash-compat -m 5.3 '{ test=${ ls; }; echo $test; }'`

`bash-compat -v 5.3 'test=${ ls; }; echo $test'`

`bash-compat -p sed -p gawk '{ sed --help; gawk --help; }'`

`bash-compat help echo`

`bash-compat fail this`

`bash-compat -h`


## Notes
bash-compat uses the env var `CONTAINER_RUNTIME` to run the containers (default `sudo docker`)

bash-compat uses the default image for `bash:MAJOR.MINOR` for the `CONTAINER_RUNTIME` specified

