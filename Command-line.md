## Usage

```
$ rss-funnel [OPTIONS] <SUBCOMMAND>
```

### Options:

- `--config`: Path to the configuration file. (Required)

### Subcommands:

1. **Server:**

   ```
   $ rss-funnel server [OPTIONS]
   ```

   - Starts the server with the specified configuration.

   **Server Configuration Options:**
   
   - `--config`: Path to the server configuration file.
   - `--watch`/`-w`: Watch the configuration file and reload on changes.
   - `--inspector-ui=false`: Disable the inspector UI.
   

2. **Test:**

   ```
   $ rss-funnel test [OPTIONS] <ENDPOINT>
   ```

   - Tests the specified endpoint with the given configuration options.

   **Test Configuration Options:**
   - `--config`: Path to the test configuration file.
   - `--source`: Source URL for the endpoint.
   - `--limit_filters`: Limit the first N filter steps to run.
   - `--limit_posts`: Limit the number of items in the feed.
   - `--compact_output`: Compact the XML output.
   - `--quiet`: Do not print XML output.

## Configuration File

The configuration file is a YAML file containing information about feed definitions and server settings.

**Example:**

```yaml
endpoints:
  - path: "/example"
    # ... endpoint configuration ...
```

## Server Configuration

The server configuration includes settings for running the server.

**Example:**

```
$ rss-funnel server --config /path/to/config.yaml
```

## Testing an Endpoint

To test a specific endpoint, use the following command:

```
$ rss-funnel test --config /path/to/config.yaml <ENDPOINT>
```
