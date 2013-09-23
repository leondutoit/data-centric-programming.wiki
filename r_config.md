
Note: in R you need the final line of the YAML file to be a blank new line.

# Reading configuration

```
library(YAML)

config <- yaml.load_file("my_config_filename.yaml")

# access and print the properties
print(c(config$user, config$pw, config$host, config$db))
```

# Using configuration files

To avoid having to copy files from other repositories and to avoid secrets from ending up in your source code you can create a symbolic link to the file and reference the symbolic link instead of the file in your script. For example

```
$ ln -s <path_to_file_with_credentials> <name_of_symbolic_file>
```

