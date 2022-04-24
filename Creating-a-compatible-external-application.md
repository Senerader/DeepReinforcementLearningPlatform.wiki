If you need to create an interaction with an external application, surely it will not work out of the box.

Minor modifications are required in order to be able to speak between the DRL platform and an external application. For that reason, by design, the DRL platform supports TCP and UDP communication servers, as they appear to have a vast spread among all of the software where you could run an RL agent (Simulink, Unity, Unreal Engine, simulation in the code snippet and etc.)

These are the main steps to create the Data Input/Output hub/hooks which are used to connect to the DRL platform:
1. Open the simulation environment in an external application (Simulink, Unreal Engine, ...).
2. Create the block/class/method that initializes TCP or UDP server. This server needs to be configured such that it would be possible to connect to it from the DRL platform.
3. Create the block/class/method that initialized TCP or UDP client. This client should be able to reach the DRL environment server used for the communication. Handling of connections and reconnections should be done by a client.
4. Try to create the environment server using the DRL package API in a sample Python script. Test the bidirectional communication.
5. Once everything is configured and tested, you can save the connection parameters to a personal config.ini file or somewhere else

The sample Simulink compatible environment is given below:
[[https://github.com/Senerader/DeepReinforcementLearningPlatform/blob/main/Documentation/sample_cartpole_env.png|alt=sample_image]]
As can be seen, the system consists of a Data Input hub, a Data Output hook, and the digital twin of some object in a center. Both hub and hook have a clear address with a port that they use in order to communicate with the DRL platform. The DRL platform, in its turn, should take into account those values and use them during initialisation of environment servers


