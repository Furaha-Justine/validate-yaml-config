# YAML Configuration Lab

## Overview
A YAML configuration file for a sample web application.

## Configuration
The file defines three sections: application details (name, version, environment), server settings (host and port), and database connection info (engine, host, port, credentials).

## Validation
- YAML validated using [jsonformatter.org/yaml-validator](http://jsonformatter.org/yaml-validator)
- JSON validated using [jsonlint.com](https://jsonlint.com)

## JSON Conversion
Converted to JSON using the `yq` command line tool:

```bash
yq -o=json app-config.yaml > app-config.json
```

## Validate Screenshots

![YAML Validation](assets/Screenshot1.png)

![JSON Validation](assets/Screenshot2.png)

---

## Author

GitHub: https://github.com/Furaha-Justine