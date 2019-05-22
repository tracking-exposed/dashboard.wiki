# Usage Guide - tracking.exposed dashboard

## How do i retrieve my authentication token?

1. Install [fbTREX web-extension](https://facebook.tracking.exposed);
2. Have a valid Facebook account, and use it with the browser where the fbTREX extension is installed;
3. Click on "Your data" section, this will open an URL in your browser;
4. The token is part of the URL, for a simple copy-paste, click on the tab "Control your data".


## Configuration

You can either build minimal configuration files (with _name_ and _token_) by running `python3 src/wizard.py` or create the files manually. The files are stored in the folder config and must be called from the folder with the option `-c config/filename`. The default format is ArgParse format: `--arg value` for each line,for example `--name JohnDoe`. Config files should contain at least a value for `token`. For each user, a separate file should be created. It can contain the values of `name`, `token` and `path` (default savepath).<br>If you create the config files yourself, you can refer to this page for the full description of valid syntax: https://pypi.org/project/ConfigArgParse/

## download.py
The file download.py allows to download a specified subset of the data available for a specific token, and outputs a csv or json in the outputs folder by default. Default amount of posts retrieved is 400. This datasets are to be used with other visualization scripts (so you don't have to download your data each the time). There is a 10 minutes cache on the API so if you don't see the data you are looking for just wait or delete the `.apicache` folder.

#### Example

`python3 src/download.py --token 00a0a0a000a0a000a0a0a0a0a0a0a0a`
or
`python3 src/download.py -c config/JohnDoe -a 1000`

#### Arguments
```  
  -h, --help            show this help message and exit
  -n NAME, --name NAME  name for your facebook profile
  -t TOKEN, --token TOKEN
                        token of your fbtrex user
  -c CONFIG, --config CONFIG
                        config file path
  -p PATH, --path PATH  path to save to (default "outputs")
  -s START, --start START
                        start date for harmonizer. default is a week ago. Format: 2019-01-01
  -e END, --end END     end date for harmonizer. default is today. Format: 2019-01-01
  --no-csv              do not output a csv
  --json                output a json file
  -a AMOUNT, --amount AMOUNT
                        amount of entries (posts seen) to fetch from api
  --skip SKIP           amount of entries (posts seen) to skip
  --api-source API_SOURCE
                        Choose among: summary or stats.
```

## status.py
To log the status of data collection for your token.

#### Example
`
python3 src/status.py --token yourtokenhere
`

#### Arguments


## info.py
To get useful informations about your own user and you usage of facebook.

#### Example
`
python3 src/info.py --token yourtokenhere
`

#### Arguments