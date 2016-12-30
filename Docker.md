I created a Docker branch for demonstrating an isolated build environment. In it I also added the option of JUnit testing. 

To run the docker environment you have to install docker. Then you can build the image with `docker build -t frcBuild .` And then run it with ```docker run -v `pwd\`:/src -it frcBuild sh``` It'll pop you into a shell. You can edit your code in your normal editor. 

To compile you can run `ant -f docker.xml compile`

To deploy is `ant -f docker.xml deploy`

And to test would be `ant -f docker.xml test`