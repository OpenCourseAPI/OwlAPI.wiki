This page contains the info on the two data scrapers that power OwlAPI. In particular, the advanced scraper needs an additional component known as ChromeDriver to be installed on the user's machine.

## Setup for Advanced Scraper

First download the latest version of ChromeDriver for your machine [here](https://sites.google.com/a/chromium.org/chromedriver/downloads).

Alternatively if you run MacOS with homebrew you can type
> `brew install chromedriver`

In your `.bashrc` or `.zshrc`, you will need to export an environment variable for Python to read. Point the path to the location where you installed Chromedriver.

```
export CHROMEDRIVER=~/chromedriver
```

