# Reading configuration

```
library(YAML)

config <- yaml.load_file("my_config_filename.yaml")

# access and print the properties
print(c(config$user, config$pw, config$host, config$db))
```

