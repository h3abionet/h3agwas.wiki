1. When I run the pipeline, it fails and I see the error.

> Command error:
>   Traceback (most recent call last):
>     File ".command.sh", line 19, in <module>
>       from  subprocess import check_output, CalledProcessError
>   ImportError: cannot import name check_output

You need to be running Python 2.7 as your default version of Python
