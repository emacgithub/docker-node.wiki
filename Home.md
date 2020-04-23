## Create a node express docker image

1. Create hello world node express app
   * Create [package.json](https://github.com/emacgithub/docker-node/blob/master/package.json)<br/>
     `npm init`
   * install node express<br/>
     `npm i express --save`
   * create [index.js](https://github.com/emacgithub/docker-node/blob/master/index.js) file that runs hello world (see code base)
   * start the app and test<br/>
     `npm start`<br/>
     `localhost:8083`
   * Stop the app<br/>
      `Ctl-c`

2. Create a docker image of node express app
   * Create [Dockerfile](https://github.com/emacgithub/docker-node/blob/master/Dockerfile) that copies node express into the docker image (See code)
   * Create a [.gitignore](https://github.com/emacgithub/docker-node/blob/master/.dockerignore) and [.dockerignore](https://github.com/emacgithub/docker-node/blob/master/.dockerignore) file and put `node_modules` in them so it doesn't get committed to github and it doesn't copy it into the image since npm install will create it
   * Create Docker Image<br/>
     `docker build . -t nuttyoctopus/docker-node`

   * Stop the container
     `docker kill nuttyoctopus/docker-node`

3. Run docker image
   * Create Docker Container with port forwarding from port 8083 inside container to port 8100 outside of container <br/>
     `docker run -p 8100:8083 nuttyoctopus/docker-node`

4. Verify container if working
   * `localhost:8100` or `curl localhost:8100`

5. Examine the running container
   * Get the container id
     `docker ps`
   * Go to a new terminal and go into the running container's shell
     `docker exec -it <container_id> sh

6. Stop the container from running
   `Ctrl-C` if not running in background.
   `docker kill nuttyoctopus/docker-node` if running in background.
