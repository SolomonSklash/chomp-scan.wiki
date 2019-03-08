# Wordlists

A variety of wordlists are used, both for subdomain bruteforcing and content discovery. Daniel Miessler's [Seclists](https://github.com/danielmiessler/SecLists) are used heavily, as well as Jason Haddix's [lists](https://gist.github.com/jhaddix). Different wordlists can be used by passing in a custom wordlist or using one of the built-in named argument lists below.

#### Subdomain Bruteforcing
| Argument Name | Filename | Word Count | Description |
| ------ | ------ | ------ | ------ |
| short | subdomains-top1mil-20000.txt | 22k | From Seclists |
| long | sortedcombined-knock-dnsrecon-fierce-reconng.txt | 102k | From Seclists |
| huge | huge-200k.txt | 199k | Combination I made of various wordlists, including Seclists |

#### Content Discovery
| Argument Name | Filename | Word Count | Description |
| ------ | ------ | ------ | ------ |
| small | big.txt | 20k | From Seclists |
| medium | raft-large-combined.txt | 167k | Combination of the raft wordlists in Seclists |
| large | seclists-combined.txt | 215k | Larger combination of all the Discovery/DNS lists in Seclists |
| xl | haddix_content_discovery_all.txt | 373k | Jason Haddix's all content discovery list |
| xxl | haddix-seclists-combined.txt | 486k | Combination of the two previous lists |
