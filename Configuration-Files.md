# Configuration Files

Octo-matic uses configuration files in YAML format. These files contain information about server IP addresses, ports, additional services, web properties accounts and pretty much everything you ever need to tame the beast. This is also a manual step wherein you must manually perform updates, changes and reviews to the details of the file. Hence, an understanding of the various options and details is necessary.

### Environment Variables

In addition to the data in config files, octo-matic also uses environment variables for sensitive information. These could be your AWS, Mandrill or any other API key authentications or other details you would not want to be present in the config files. Not all config have environment variables. The ones which have are explicitly specified in the following document.

# Config structure

## config.yml

## kong_config.yml

## app specific config