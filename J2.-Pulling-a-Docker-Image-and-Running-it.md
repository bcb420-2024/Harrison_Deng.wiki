# Pulling the Docker Image and Running it With Port and Volume Mappings

This entry is a continuation of the previous journal entry where Docker was installed.

1. To begin, I had to pull the image from Docker Hub by running the command `docker pull risserlin/bcb420-base-image:winter2024`.
2. I then instantiated a container by running `docker run -e PASSWORD=<password> -v ${pwd}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024`
3. The installation was tested for functionality by using a browser to navigate to `http://localhost:8787` and logging in with the previously set password and the username `rstudio`.

## Problems I Ran Into

- Mainly, the `docker run` command kept failing due to using the wrong volume mapping syntax. I was running the `docker` command in PowerShell and `"${pwd}":/home/rstudio/projects` which resulted in Docker throwing the error `docker: invalid reference format.`. After changing the volume mapping to `${pwd}:/home/rstudio/projects` (removing the quotations), the issue was resolved.