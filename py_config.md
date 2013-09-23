# Reading configuration

```
import yaml

with open("my_config_file.yaml") as config:
    config = yaml.load(config)

# access and print configuration
print config["user"], config["pw"], config["host"], config["db"]

```
