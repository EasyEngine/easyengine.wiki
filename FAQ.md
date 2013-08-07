### 1. EE Auto Completion Does Not Work

Run following command to fix this
```bash
source /etc/bash_completion.d/ee
```

### 2. How To Enable Yes In Packages/Software Install

Open The following file in your favorite text editor and set `apt-get-assume-yes=true`

```
vim /etc/easyengine/ee.conf
```

### 3. How To Fix GPG Key Issue

Open The following file in your favorite text editor and set `gpg-keys-fix=true`

```
vim /etc/easyengine/ee.conf
```
