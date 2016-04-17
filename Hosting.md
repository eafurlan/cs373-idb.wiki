**Server Software**

The HTML pages are currently served using the render_template function in Flask. All pages currently display static content, but will later be updated to accept data from the back-end.

**Host**

This app is hosted in a containerized environment using Carina by Rackspace. The container image is uploaded to Docker Hub, so that it can be pulled onto the Carina server for hosting.

**Hosting Instructions**

A Dockerfile is required so that docker will know how to build the image. The Dockerfile should define a base environment, as well as any required packages. Explicit syntax can be found [here](https://www.digitalocean.com/community/tutorials/docker-explained-using-dockerfiles-to-automate-building-of-images). 

Connecting to Carina is as simple as downloading an access file for your cluster and sourcing the environment variables. See [this Carina tutorial](https://getcarina.com/docs/getting-started/getting-started-on-carina/) for more info.

Once connected to the cluster, your generated image can be deployed.

A container can be started or stopped using the commands:
`docker start <id>`
`docker stop <id>`

View logs for a particular container using:
`docker logs <id>`

**_A note on the Carina container environment:_**

To date, the majority of cloud systems have focused on scalability and portability, which is reasonable - if the goal is to sell cloud computing power to businesses and users, you want your cloud to be able to support as many users simultaneously as possible, and to be fairly agnostic to the kind of things your users are trying to run. To these ends, virtualization was used, which is to say, virtual machines were deployed on the servers, and the user applications were run on those virtual machines.

Carina eschews this virtualization paradigm in favor of a leaner, "bare metal" method. Rather than running on top of a guest OS, user applications are run at the systems level directly on top of the "bare metal" of the server. As Rackspace, the developer of Carina, points out, this avoids having to pay the "hypervisor tax," which is the performance drop that comes as a result of running applications in a virtualized environment. Our specific application is not performance-intensive or IO-bound enough to _require_ this kind of deployment, but the principle itself is sound, and given that we'll be pulling data from several different APIs into our database and querying the database frequently, it's possible that this performance boost might become important to us later on.