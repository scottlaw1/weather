# Simple MCP Weather Server

A simple MCP weather server for use in Claude for Desktop and other clients.

## Description

I followed the instructions [here](https://modelcontextprotocol.io/docs/develop/build-server) and made sure they worked with Claude for Desktop.  The only changes were to rename weather.py to us-weather.py (to indicate that get_alerts and get_forecast only work for locations within the U.S.) 

## Getting Started
Following the [instructions](https://modelcontextprotocol.io/docs/develop/build-server) at the Model Context Protocol site is the best approach.

### Dependencies
If for some reason you're just trying to run this without visiting the Model Context Protocol site, you'll need:
* Python 3.10 or higher already installed
* Python MCP SDK 1.2.0 or higher

### Installing
Again, the Model Context Protocol site is the best source of information.  But if you're not going there:
* Install Claude for Desktop
* Install uv
* Install the Python MCP SDK via uv

### Executing program
us-python.py contains all the necessary code for the MCP server, copied and pasted per the [instructions](https://modelcontextprotocol.io/docs/develop/build-server).

To start the server run
```
uv run us-weather.py
```
from whatever folder you git cloned this repo into.

## Help

Seriously, the [instructions](https://modelcontextprotocol.io/docs/develop/build-server) are the best source for troubleshooting guidance.

## Authors

Contributors names and contact info

[Scott Lawrence](https://www.linkedin.com/in/scottalawrence)

## Version History

* 0.1
    * Initial Release


## Acknowledgments

[Build an MCP server (Python version)](https://modelcontextprotocol.io/docs/develop/build-server).