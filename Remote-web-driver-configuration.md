To execute your selenium code using a remote web driver inside a container please do the required

###Step-1
Install docker in your system

###Step-2
Pull in the respective docker images. You can run your code on selected stand alone remote chrome, firefox driver or you can use selenium grid to spin up corresponding nodes in order to run your tests.

Pull in the required image if you want to run your tests in a standalone firefox container
`docker pull selenium/standalone-firefox`

Pull in the required image if you want to run your tests in a standalone chrome container
`docker pull selenium/standalone-chrome`