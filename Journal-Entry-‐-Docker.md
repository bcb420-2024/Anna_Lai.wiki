# Account Set Up
Date January 19, 2024
Time expected: 2 hours
Actual time: 2.5 hours

# Steps
1. Create a docker file that adds three libraries to the base Docker image. The resulting image can be found [here](https://hub.docker.com/u/laianna).

`docker login`

`docker tag risserlin/bcb420-base-image:winter2024 laianna/bcb420-base-image`

`docker push laianna/bcb420-base-image`

In the command line where the Dockerfile is located, run `docker build -t risserlin/bcb420-base-image:winter2024 .`

2. Open the url on the computer `http://localhost:8078/` to open the RStudio Console on the browser, localhost. 
3. Create an R notebook.
4. Construct matrices in the R notebook.
5. Push and submit the file to Git Hub. 

# File created
[Link to Docker file created](https://github.com/bcb420-2024/Anna_Lai/blob/main/Dockerfile)

[Link to basic RNotebook ](https://github.com/bcb420-2024/Anna_Lai/blob/main/Docker%20Journal.Rmd)

# Citations (if any)


