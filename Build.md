# Build instructions

Create the certi-builder image, make sure to set the version to one that has sources downloadable from: http://download.savannah.gnu.org/releases/certi/

`docker build -f Build --build-arg CERTI_VERSION=3.5.1 -t aidamina/certi-builder:latest .`

Build the binaries for certi using certi-builder (they will be stored on the `bin` directory on the host machine)

`docker run -it -v bin:/install aidamina/certi-builder:latest`

Build the docker image using the binaries provided in the `bin` folder set earlier

`docker build -t aidamina/certi:3.5.1 .`