Installing Chomp Scan is intended to be easy and straightforward. An installer script, `installer.sh`, is included, and installation is as simple as running it and adding `$HOME/go/bin` to your $PATH. This can be done for Bash by running `source ~/.profile`, as the installer adds this to `~/.profile` for you.

You can verify that your path is correct by running `echo $PATH` and making sure that you see `/home/YOUR_USER/go/bin` in it.

### Supported Distributions
Chomp Scan currently supports:
* Kali Linux
* Debian 9
* Ubuntu 18.04

### Go
Chomp Scan uses multiple tools written in Go and thus requires a working Go installation. Go is installed via the install script to make installation easier. If you already have a working Go install, you can comment out the `install_go` function in the installer under your distribution.

### Tools Directory
All the tools that are pulled from Github and installed are placed in ~/bounty/tools. This directory is created for you by the install script. You can change this location by modifying the `TOOLS` variable.

### Paths
Chomp Scan requires the tools it uses to be in a known place and checks for them before running. If you would like to run them from different directories, you will need to modify the various PATH variables at the top of `chomp-scan.sh`, as well as the PATH checks further down.
```
   # Tool paths
   SUBFINDER=$(command -v subfinder);
   SUBJACK=$(command -v subjack);
   FFUF=$(command -v ffuf);
   WHATWEB=$(command -v whatweb);
   WAFW00F=$(command -v wafw00f);
   GOBUSTER=$(command -v gobuster);
   CHROMIUM=$(command -v chromium);
   NMAP=$(command -v nmap);
   MASSCAN=$(command -v masscan);
   NIKTO=$(command -v nikto);
   INCEPTION=$(command -v inception);
   WAYBACKURLS=$(command -v waybackurls);
   SUBLIST3R=~/bounty/tools/Sublist3r/sublist3r.py;
   DNSCAN=~/bounty/tools/dnscan/dnscan.py;
   ALTDNS=~/bounty/tools/altdns/altdns.py;
   MASSDNS_BIN=~/bounty/tools/massdns/bin/massdns;
   MASSDNS_RESOLVERS=resolvers.txt;
   AQUATONE=~/bounty/tools/aquatone/aquatone;
   BFAC=~/bounty/tools/bfac/bfac;
   DIRSEARCH=~/bounty/tools/dirsearch/dirsearch.py;
   SNALLY=~/bounty/tools/snallygaster/snallygaster;
   CORSTEST=~/bounty/tools/CORStest/corstest.py;
   S3SCANNER=~/bounty/tools/S3Scanner/s3scanner.py;
```