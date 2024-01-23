# Account Set Up
Date January 10, 2024
Time expected: 2 hours
Actual time: 1.5 hours

# Steps
1. Created an issue at [BCB420 Issues](https://github.com/bcb420-2024/Student-Wiki/issues), set up Wiki Page and the first Journal entry page.
2. Download Docker from the [Official Website](https://www.docker.com/products/docker-desktop/).
3. Open the windows terminal and type in the following but change the password and the location of the file to where I want:
`docker run -e PASSWORD=changeit  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024`


# Reference and Citations (if any)
[Docker Base image](https://hub.docker.com/r/risserlin/bcb420-base-image)
