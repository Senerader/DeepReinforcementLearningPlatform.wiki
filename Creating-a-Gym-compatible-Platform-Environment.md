The next step would be the creation of source code that implements the most important Gym interface (**step** and **reset**) using the injected environment server.

The package contains two implemented servers: TCP Environment server and UDP Environment server. Depending on the choice of user, it is possible to connect Platform Environment with external applications through either of those two.

One can easily create another type of environment server by implementing an **AbstractServer** interface. The server interface is given in next section of wiki API.

