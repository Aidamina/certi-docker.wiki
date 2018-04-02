# Build instructions

Create the certi-builder image, make sure to set the version to one that has sources downloadable from: http://download.savannah.gnu.org/releases/certi/

`docker build --build-arg CERTI_VERSION=3.5.1 -t aidamina/certi-docker:3.5.1 .`
