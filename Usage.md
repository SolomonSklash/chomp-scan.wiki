# Usage
## General Usage
Chomp Scan allows you to use multiple tools in a chain, feeding the results of one into the next. Depending on the usage mode, you can pick which tools to use. You can also select a range of other options, like whether to use HTTP or HTTPS to access URLs, what output directory to use, what wordlists to use, etc.

Chomp Scan begins with the domain name you would like to scan. During every run, subdomain enumeration will be performed. This generates the input for all other tools. This can be done with one of the three built-in named wordlists, SHORT, LONG, and HUGE, or with a custom wordlist you provide.

## Phases

## Modes
There are 4 primary modes or ways of Chomp Scan. They are:
* The CLI
* The config file
* Non-interactive mode
* Interactive mode

### The CLI

The complete list of flags is below:
```
chomp-scan.sh -u example.com -a d short -cC large -p -o path/to/directory

Usage of Chomp Scan:
        -u domain
                 (required) Domain name to scan. This should not include a scheme, e.g. https:// or http://.
	-L config-file
                 (optional) The path to a config file. This can be used to provide more granular control over what tools are run.
        -d wordlist
                 (optional) The wordlist to use for subdomain enumeration. Three built-in lists, short, long, and huge can be used, as well as the path to a custom wordlist. The default is short.
        -c
                 (optional) Enable content discovery phase. The wordlist for this option defaults to short if not provided.
        -C wordlist
                 (optional) The wordlist to use for content discovery. Five built-in lists, small, medium, large, xl, and xxl can be used, as well as the path to a custom wordlist. The default is small.
        -s
                 (optional) Enable screenshots using Aquatone.
        -i
                 (optional) Enable information gathering phase, using subjack, CORStest, S3Scanner, bfac, whatweb, wafw00f, and nikto.
        -p
                 (optional) Enable portscanning phase, using masscan (run as root) and nmap.
        -I
                 (optional) Enable interactive mode. This allows you to select certain tool options and inputs interactively. This cannot be run with -D.
        -D
                 (optional) Enable default non-interactive mode. This mode uses pre-selected defaults and requires no user interaction or options. This cannot be run with -I.
                            Options: Subdomain enumeration wordlist: short.
                                     Content discovery wordlist: small.
                                     Aquatone screenshots: yes.
                                     Portscanning: yes.
                                     Information gathering: yes.
                                     Domains to scan: all unique discovered.
        -b wordlist
                 (optional) Set custom domain blacklist file.
        -X wordlist
                 (optional) Set custom interesting word list.
        -o directory
                 (optional) Set custom output directory. It must exist and be writable.
        -a
                 (optional) Use all unique discovered domains for scans, rather than interesting domains. This cannot be used with -A.
        -A
                 (optional, default) Use only interesting discovered domains for scans, rather than all discovered domains. This cannot be used with -a.
		-H
                 (optional) Use HTTP for connecting to sites instead of HTTPS.
        -h
                 (optional) Display this help page.
```
### The config file
See the [config file](https://github.com/SolomonSklash/chomp-scan/wiki/Configuration-File) wiki page for details.
### Non-Interactive Mode
### Interactive Mode