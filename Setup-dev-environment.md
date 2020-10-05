## Install Hugo

### Windows 

* Run the following commands on Powershell.

* Install Chocolatey:
  ```
  Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
  ```

* Download Hugo:
  ```
  choco install hugo-extended -confirm
  ```

### Linux and mac

* With brew, you can use this command.

  ```
  brew install hugo
  ```

For more info [see these instructions to install Hugo](https://gohugo.io/getting-started/installing/).

## Run the project

### To work on Hugo (site contents)

```
hugo server
```

### To modify the site structure/theme

* Alternative 1: Run **_run-dev.ps1** script using [Powershell](https://equilaterus.github.io/wikilaterus/wiki/Programming-Powershell.html).

* Alternative 2:

  * Open the folder *themes/tranquilpeak*.
  * Execute:

    ```
    # Just the first time
    npm install
    
    # Always
    npm run start
    ```

  * On a different command prompt, on the root folder execute:

    ```
    hugo server -w --noHTTPCache --disableFastRender -v
    ```