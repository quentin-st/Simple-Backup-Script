# Simple-Backup-Script
The purpose of this script is to offer a generic way to backup files or databases or whatever and send those backups to remote hosts.

## Prerequisites
This script relies on the Python modules listed in `requirements.txt` (`paramiko` and `sentry-sdk`):

```bash
# Create venv
python3 -m venv ./.venv

# Activate
source .venv/bin/activate

# Install requirements
.venv/bin/pip install -r requirements.txt
```

To receive alert e-mails, the `mail` command must also be installed (for example `sudo apt install mailutils`).

## How does it work?
There are two customizable steps in this process:

### Backup
This step copies files or dumps databases and puts everything in a single .tar.gz file.
All the logic behind this is contained within a plugin. If you cannot find a suitable plugin (check [`/plugins`](/plugins) dir)
for the content you're trying to save, don't hesitate to create a pull request.

A plugin is quite simple: all it does is to run commands to create the single file, and return its complete file path.
It also contains a `clean` function to delete temporary files created during its execution.

### Transfer
Once everything is ready, let's upload the files to each remote. We can either upload backup files to remote targets, or copy them in a local directory.

#### Remote (SFTP) target configuration
We recommend *SSH Public Key Authentication* (password authentication is also supported, see [Remote (SFTP)](#remote-sftp) below):

1. Generate SSH private (`~/.ssh/id_ed25519`) & public (`~/.ssh/id_ed25519.pub`) keys if not already done:

    ```bash
    ssh-keygen -t ed25519
    ```

2. Copy the public key on the remote server (replace `user` & `123.45.56.78`)

    ```bash
    ssh-copy-id -i ~/.ssh/id_ed25519.pub user@123.45.56.78
    ```

    If `~/.ssh/id_ed25519.pub` is your default and only ssh key, you can omit the `-i` option and simply use

    ```bash
    ssh-copy-id user@123.45.56.78
    ```

3. Successfully connect without any password

    ```bash
    ssh user@123.45.56.78
    ```

> In both remote and local modes, you have to make sure that the user has the right to write in destination directory.

#### Amazon S3
Simple-Backup-Script supports uploading files to an S3 bucket (either Amazons, or any S3-compatible provider).

1. Install the pip dependency:
    ```bash
    .venv/bin/pip install --upgrade boto3
    ```

2. Configure the credentials ([see boto3 documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/quickstart.html#configuration)):
    ```bash
    mkdir ~/.aws
    vim ~/.aws/credentials
    ```
    ```
    [my-profile-name]
    aws_access_key_id = YOUR_ACCESS_KEY
    aws_secret_access_key = YOUR_SECRET_KEY

    # optional:
    region = eu-west-par
    endpoint_url = https://s3.eu-west-par.io.cloud.ovh.net
    s3 =
      signature_version = s3v4
    request_checksum_calculation = when_required
    response_checksum_validation = when_required
    ```

## Configuration
Copy or rename `config-sample.json` to get `config.json`.

> Note: we switched from `config.py` to `config.json`. Use `.venv/bin/python backup.py --migrate` to create `config.json`.

> The JSON examples below contain `//` comments for explanation. JSON does not allow comments: remove them in your `config.json`.

### Emails
You can receive an e-mail when a backup fails for any reason. Just customize the `alert_emails` array
with one or more email addresses. A null, empty array (`[]`) or single empty string array value (`[""]`) will disable
this feature.

```json
"alert_emails": ["john@doe.com", "it@doe.com", "accounting@doe.com"],
```

E-mails are sent with the system `mail` command (see [Prerequisites](#prerequisites)).
Once done, run the `.venv/bin/python backup.py --test-mails` command to check if it works fine.

### Sentry reporting
Errors can be reported to Sentry:

```json
"sentry_dsn": "https://123456789abcdef@o1237.ingest.sentry.io/1234567"
```

### Ping monitoring
A URL can be called (HTTP `GET`) at the end of the backup process, for example to use [Healthchecks.io](https://healthchecks.io)
or [Uptime Kuma](https://github.com/louislam/uptime-kuma) push monitors:

```json
"ping_url": "https://hc-ping.com/your-uuid"
```

The URL is only called when all backups succeeded: configure your monitor to alert you when the ping does not come.
A null value disables this feature.

### Encryption
Backups can be encrypted with [age](https://github.com/FiloSottile/age) before they are sent to the targets.
Install it (for example `sudo apt install age`), then add one or more recipients (age or SSH public keys, every recipient will be able to decrypt the file):

```json
"encryption_age_recipients": ["age1ql3z7hjy54pw3hyww5ayyfg7zqgvc7w3j2elw8zmrj2kg5sfn9aqmcac8p", "ssh-ed25519 AAAA..."]
```

Generate a key pair with `age-keygen -o key.txt`: and keep the private key **away from target servers**: you need it to restore a backup:

```bash
# Locally:
age-keygen -o key.txt
# Public key: age18q74yqfekff3va4dwcgvje8q70uffs4h5nprk65affuz43edkefsj8ne3r

cat key.txt
```

```bash
# To decrypt the backup file:
age -d -i key.txt -o backup.tar.gz backup.tar.gz.age
```

### Backup profiles
You can add as many backup profiles as you wish in the `backups` list.

```json
"backups": [
    {
        "name": "my_backup",    // That's the backup name: no special chars nor spaces please
        "profile": "mysql",     // That's the name of the plugin ("mysql", "filesystem" or whatever)

                                // The whole backup node is sent to the plugin:
        "databases": ["myDb"]   // here are some specific keys
    }
]
```

Check [`config-sample.json`](config-sample.json) for some examples: it contains a sample configuration for each plugin.
See [Plugin-specific considerations](#plugin-specific-considerations) for the keys of each plugin.

### Targets
Each backup profile will then be sent/copied to every target configured in the `targets` list. A target can either be one of the following:

> Note: backups rotation (`days_to_keep`) is only supported by the `remote` and `s3` targets.
> Setting `days_to_keep` to `-1` will disable backups rotation.

> **Important note**: the `"dir"` directory must only contain backups from this instance. Any other file could be deleted during backups rotation.

Once done, run the `.venv/bin/python backup.py --test-config` command to check if everything's OK.

#### Remote (SFTP)
```json
{
    "type":     "remote",
    "host":     "bkup.domain.com",  // Can either be a local/remote IP address
    "port":     22,                 // Optional, default 22
    "user":     "john",
    "dir":      "/home/john/backups/",
    "days_to_keep": 7,              // You can override global days_to_keep for each target

    // Optional, only if you don't use SSH keys:
    "password":      "j0hn",              // Password in clear text
    "password_file": "/home/me/.sftp_pw", // or read it from a file (takes precedence over "password")

    "disable_hostkey_checking": false     // Optional: set to true to skip host key verification (unsafe)
}
```

#### Local (simple copy)

```json
{
    "type":     "local",
    "dir":      "/home/john/backups/"
}
```

#### FTP
```json
{
    "type":     "ftp",
    "host":     "bkup.domain.com",  // Can either be a local/remote IP address
    "port":     21,                 // Optional, default 21
    "user":     "john",
    "password": "j0hn",
    "dir":      "/home/john/backups/"
}
```

#### S3

```json
{
    "type": "s3",
    "bucket": "my-server-backups",            // Bucket name
    "profile": "my-.aws/credentials-profile", // Name of the profile in your .aws/credentials file (fallbacks to "default")
    "days_to_keep": 7                         // You can override global days_to_keep for each target
}
```

## Usage
You can either run it in its interactive mode (default), or specify the backup profile you want to run:

```bash
# Interactive mode:
.venv/bin/python backup.py

# or
.venv/bin/python backup.py --backup my_backup

# or all:
.venv/bin/python backup.py --all
```

You can also target a single target by specifying its index in the targets list:

```bash
.venv/bin/python backup.py --all --target 0
```

To update the script to its latest version (runs `git pull`, so it only works in a git clone):

```bash
.venv/bin/python backup.py --self-update
```

You can configure a daily cron using `crontab -e`: add the following line to the cron file.
Tip: use [cronic](https://habilis.net/cronic/) from `moreutils` (`sudo apt install moreutils`) so that cron notifies you
on error, but still include the full script output.

```
0 0 * * * cronic /home/user/Simple-Backup-Script/.venv/bin/python /home/user/Simple-Backup-Script/backup.py --all
```

### Temporary directory
The `filesystem`, `mysql` and `postgresql` plugins build their archive in a temporary directory, `/tmp` by default.
If `/tmp` is too small for your backups (it's often a size-limited `tmpfs`), point the `TMPDIR` environment variable
to a directory on a larger disk:

```bash
TMPDIR=/var/tmp/backups .venv/bin/python backup.py --all
```

In a crontab:

```
0 0 * * * TMPDIR=/var/tmp/backups cronic /home/user/Simple-Backup-Script/.venv/bin/python /home/user/Simple-Backup-Script/backup.py --all
```

The directory must exist and be writable by the user running the script, otherwise Python silently falls back to `/tmp`.

## Plugin-specific considerations
### Filesystem
Archives a list of directories. Each directory is archived in its own `.tar.gz` file inside the backup archive.

```json
{
    "name": "my_filesystem_backup",
    "profile": "filesystem",
    "directories": [
        "/etc/nginx",                  // A single directory
        "/var/www/*",                  // Each sub-directory of /var/www
        "-/var/www/not-this"           // Exclude a directory selected by a previous pattern
    ]
}
```

### File
Sends a single existing file as-is (for example a backup created by another tool).

```json
{
    "name": "my_file_backup",
    "profile": "file",
    "path": "/var/opt/gitlab/backups/gitlab_config_*"  // A file path. A "*" is allowed in the file name only
}
```

If more than one file matches, only the first one found is sent.

### MySQL
```json
{
    "name": "my_mysql_backup",
    "profile": "mysql",
    "databases": ["myDb1", "mydb2"],  // Or "*" for all databases (except system databases)
    "database_user": "backups",
    "database_password": "p4ssw0rd"
}
```

### PostgreSQL
```json
{
    "name": "my_postgresql_backup",
    "profile": "postgresql",
    "databases": ["myDb"],
    "database_user": "backups"        // Optional, defaults to the database name
}
```

We have to be careful about authorizations. You'll have to create a `.pgpass` file in the cron user's home directory with the
following syntax: `hostname:port:database:username:password`, for example:

```
localhost:5432:db_name:db_user:password
```

In doubt, you can check postgres's port with `sudo ss -plunt | grep postgres`.

Then, `chmod 600 /home/cron_user/.pgpass`. Running `ls -al /home/cron_user/` must look like this afterwards:

```bash
-rw-------  1 cron_user cron_user   [...] .pgpass
```

## Permissions

When building your profiles list, please be aware of permissions issues that may arise.
Your (unprivileged) backups user should be able to access all the files that are referenced in this script's
configuration file.
For database dumps, it's recommended to create a specific user with limited roles (SELECT & LOCK should be fine).

For filesystem archives, you can use ACLs to grant permissions: (replace `USER="backups"` with the name of your Unix user)

```bash
function set_acl() {
    # set ACL on var folder if necessary
    USER="backups"
    FOLDER="$1"
    ACL=$(getfacl "$FOLDER" | grep -E "$USER:..x$" -ic)
    if [[ "$ACL" != 4 ]]; then
        echo "setting missing ACLs on $FOLDER"
        setfacl -R -m u:"$USER":rX "$FOLDER" && setfacl -dR -m u:"$USER":rX "$FOLDER"
    fi
}

set_acl "my/path/to/backup"
```
