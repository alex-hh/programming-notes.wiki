https://python-packaging.readthedocs.io/en/latest/index.html

## Cli tools

Use console_scripts.

See huggingface accelerate for an example. accelerate <command_name> works
because of console script [here](https://github.com/huggingface/accelerate/blob/main/setup.py), with an entrypoint [here] (https://github.com/huggingface/accelerate/blob/71660af12368595fa8e351d17f3ab5ff289ef3c5/src/accelerate/commands/accelerate_cli.py)