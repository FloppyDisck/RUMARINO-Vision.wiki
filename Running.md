## Server Configuration File

The server configuration file is meant to be a json file following some guidelines, an example config can be seen inside the executable_module folder. In short all configs follow this standard:
```json
{
  "config": [
    {
      "module": "Module Name",
      --OTHER_PARAMS_HERE--
    }
  ]
}
```

## Starting the server

To display the help page:

```bash
vision_http_server [-h, --help]
```

To actually run the server:

```bash
vision_http_server --config /path/to/config.cfg
```