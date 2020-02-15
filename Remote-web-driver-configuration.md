To execute your selenium code using a remote web driver inside a container please do the required

## Installation
Install Docker Desktop

## Standalone Remote Drivers

Pull in the respective docker images. You can run your code on selected stand alone remote chrome, firefox driver or you can use selenium grid to spin up corresponding nodes in order to run your tests.

Pull in the required image if you want to run your tests in a standalone firefox container<br>
`docker pull selenium/standalone-firefox`

Pull in the required image if you want to run your tests in a standalone chrome container<br>
`docker pull selenium/standalone-chrome`

## Run standalone remote driver containers

`docker run -d -p 4444:4444 -v /dev/shm:/dev/shm selenium/standalone-chrome:3.141.59-zirconium` <br>
`docker run -d -p 4444:4444 -v /dev/shm:/dev/shm selenium/standalone-firefox:3.141.59-zirconium`