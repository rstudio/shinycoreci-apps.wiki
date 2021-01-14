## This worked for: 

| Author       |          Date |                  Machine |   Test Run |
| ------       |          ---- |                  ------- | -----------|
| Nick Strayer | Jan 13th, 2021| Macbook running Catalina | Shiny 1.6  |

## About:  
These instructions are for running r-devel-san tests on a Mac. Shiny is run through Docker and the tests are viewed through a local browser on the machine. 

_Note: Make sure Docker is given enough memory or else things will fail without nice messages._

## Steps

**Start docker container and forward both the ports for the testing wrapper app (8080) and for the hosted apps viewed in iframe (8000).**
```bash
docker run --rm -ti -p 8080:8080 -p 8000:8000 wch1/r-debug 
```

_Following lines are all run inside the docker container_

**Get a github PAT by running `usethis::get_github_pat()` from your local machine and then add it in the container:**
```bash
echo "GITHUB_PAT=<MY_GITHUB_PAT>" >> ~/.Renviron
# We need a newline at end of file
echo "" >> ~/.Renviron
```

**Clone the apps repo, enter it, and then startup RDevelSan**

```bash
git clone --depth=1 https://github.com/rstudio/shinycoreci-apps.git
cd shinycoreci-apps

RDsan
```

**From in the just opened r session**
```r
pak::pkg_install('rstudio/shinycoreci')

shinycoreci::test_in_browser(port = 8080, port_background = 8000, host = "0.0.0.0")
```
_Note: Sometimes callr just fails when installing packages, retrying a few times seems to get it working. If you're particularly bold, set verify=FALSE to speed things up._
