# A sample MCP server 

## Documentation of TypeScript SDK

[Quickstart: Build a weather server](https://github.com/modelcontextprotocol/typescript-sdk/blob/main/docs/server-quickstart.md)

## Run

```
npm i
```

```
npm run build
```

## Check

Press *Ctrl Shift P* - MCP: List Servers, find *weather* MCP. Start server.

## Use

Open CoPilot (*Ctrl shift I*) and make a prompt like:

```
@get-forecast New York
```

```
@get-alert Seattle
```

## Inspect

`npm run inspect`

Select transport type *STDIO* and connect. Use available tools. Input some test data and check the output.

### Inspector docs

[MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector)