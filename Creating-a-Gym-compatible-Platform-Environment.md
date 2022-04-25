The next step would be the creation of source code that implements the most important Gym interface (**step** and **reset**) using the injected environment server.

The package contains two implemented servers: TCP Environment server and UDP Environment server
One can easily create another type of environment server by implementing an **AbstractServer** interface.

