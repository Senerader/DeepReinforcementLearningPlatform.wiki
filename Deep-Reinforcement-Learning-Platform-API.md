## `class DrlPlatform.PlatformEnvironment`
### `def reset(self)`
The function that resets the environment running in the external application. The logic behind the environment reset should be implemented within the application, the Deep Reinforcement Learning Platform provides only a way to trigger it. For instance, through the bit flag which is sent with an action payload. The `reset` function should implement the Gym environment API. The function raises `NotImplementedError` if it is not overwritten by the user.
### `def step(self)`
The function that generates a sequence of actions for the external application. Use `EnvironmentServer` to send the actions to an external client through TCP/UDP network protocol. The `step` function should implement the Gym environment API. The function raises `NotImplementedError` if it is not overwritten by the user.
### `def env_server(self)`
Acts as a setter and getter for the `EnvironmentServer`. This function is Python *property*, it is not a method. Setter injects the `EnvironmentServer` in Platform Environment, getter allows to retrieve the `EnvironmentSever`, which in the connected state can be used with `step` and `reset`

## `class DrlPlatform.Models.AbstractServer`
This is an abstract class that allows user to implement their own type of servers supported by Deep Reinforcement Learning Platform API. In current project, only `TcpServer` and `UdpServer` are implemented.
```python
@abstractmethod
    def start_server(self):
        """
        Method for starting connection to environment hook
        """
        pass

    @abstractmethod
    def close_server(self):
        """
        Method for closing connection to environment hook
        """
        pass

    @abstractmethod
    def send_payload(self, payload: Iterable, sending_mask: str):
        """
        Method for sending the payload to environment hub
        """
        pass
    
    @abstractmethod
    def receive_payload(self, receiving_mask) -> List[Any]:
        """
        Method for receiving the payload from environment hook
        """
        pass
```
## `class DrlPlatform.Models.TcpServer`
```python
"""TCP server for receiving the data from digital twins/ sending the data"""
    def __init__(self, 
                 server_host: str, 
                 server_port: int,
                 client_host: str,
                 client_port: int,
                 max_package_size: int = 4096,
                 package_timeout: float = 5.0) -> None:
        """
        :param: server_host:str address to which external environment is going to send the payloads
        :param: server_port:int port to which external environment is going to send the payloads
        :param: client_host:str address on which the Deep Reinforcement Learning platform is supposed to send payloads
        :param: client_port:str port on which the Deep Reinforcement Learning platform is supposed to send payloads
        :param: max_package_size:int size of package which is supposed to be received per single call to external environment
        :param: package_timeout:float timeout before the package is being received from external environment
        """

    def start_server(self) -> None:
        """
        Method to start the server.
        """
    
    def close_server(self):
        """
        Method for closing the connection to environment hook
        """

    def receive_payload(self, receiving_mask) -> List[Any]:
        """
        Method for receiving the payload from environment hook
        """

    def send_payload(self, payload: Iterable, sending_mask: str):
        """
        Method for sending the payload to environment hub
        """
```
## `class DrlPlatform.Models.UdpServer`
```python
    """UDP server for receiving the data from digital twins/ sending the data"""
    def __init__(self, 
                 server_host: str, 
                 server_port: int,
                 client_host: str,
                 client_port: int,
                 max_package_size: int = 4096,
                 package_timeout: float = 5.0) -> None:
        """
        :param: server_host:str address to which external environment is going to send the payloads
        :param: server_port:int port to which external environment is going to send the payloads
        :param: client_host:str address on which the Deep Reinforcement Learning platform is supposed to send payloads
        :param: client_port:str port on which the Deep Reinforcement Learning platform is supposed to send payloads
        :param: max_package_size:int size of package which is supposed to be received per single call to external environment
        :param: package_timeout:float timeout before the package is being received from external environment
        """
    def start_server(self) -> None:
        """
        Method to start the server.
        """
    
    def close_server(self):
        """
        Method for closing the connection to environment hook
        """

    def receive_payload(self, receiving_mask) -> List[Any]:
        """
        Method for receiving the payload from environment hook
        """
    def send_payload(self, payload: Iterable, sending_mask: str):
        """
        Method for sending the payload to environment hub
        """
```




