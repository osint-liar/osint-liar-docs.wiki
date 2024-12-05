# OSINT LIAR Command Line Options

The OSINT LIAR command-line interface (CLI) provides a variety of options to configure and control the web server application. This page details all available options, their usage, and default values. These options can be passed to the application at runtime to customize its behavior.

## Supported Command Line Options

#### `-v`, `--version`
- **Description**: Displays the current version of OSINT LIAR.
- **Type**: `string`
- **Default Value**: The application's version.
- **Example**:
  ```bash
  Lia.Cli --version
  ```



#### `-d`, `--data-dir`
- **Description**: Sets the directory where the data files will be stored.
- **Type**: `string`
- **Default Value**: `null`
- **Example**:
  ```bash
  Lia.Cli --data-dir /path/to/data
  ```

#### `-l`, `--log-file-path`
- **Description**: Specifies the path to store the log file.
- **Type**: `string`
- **Default Value**: `null`
- **Example**:
  ```bash
  Lia.Cli --log-file-path /path/to/logs/log.txt
  ```

#### `-w`, `--webroot-dir`
- **Description**: Specifies the directory where miscellaneous files will be stored.
- **Type**: `string`
- **Default Value**: `null`
- **Example**:
  ```bash
  Lia.Cli --webroot-dir /path/to/webroot
  ```

#### `-f`, `--database-path`
- **Description**: Specifies the file path where the database will be stored.
- **Type**: `string`
- **Default Value**: `null`
- **Example**:
  ```bash
  Lia.Cli --database-path /path/to/database.db
  ```



#### `--web-host-url`
- **Description**: Specifies the URL for the web host.
- **Type**: `string`
- **Default Value**: `http:127.0.0.1:9906`
- **Example**:
  ```bash
  LiaCli --web-host-url http:127.0.0.1:9906
  ```

### Miscellaneous Options

#### `-u`, `--user-mode`
- **Description**: Enables or disables user mode.
- **Type**: `bool`
- **Default Value**: `false`
- **Example**:
  ```bash
  Lia.Cli -u
  ```



## Example Usage

Here is an example of running the OSINT LIAR CLI with multiple options:

```bash
Lia.Cli --data-dir /data --log-file-path /logs/log.txt --web-host-url https://host.osintliar.com/
```

This configuration runs the server on port 9090, stores data files in `/data`, logs in `/logs/log.txt`, and sets the web host URL to `https://host.osintliar.com`.

## Additional Information

For more details, visit the [OSINT LIAR official website](https://osintliar.com).

