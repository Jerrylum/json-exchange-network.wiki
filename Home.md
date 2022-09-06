Welcome to the json-exchange-network wiki!


# Background

Our team is facing a serious problem. It is a problem that, without clear and deliberate action, we will eventually come to a standstill. As the game's requirements become more complex, the complexity of the robot rises along with team competition. A simple robot with a joystick is no longer enough for the competition.

Therefore, the challenges we face every day will continue to escalate along with them. However, as the lab is only open until 5 pm on weekdays, while labs at other universities usually open 7 x 24, our time is limited. The situation is simple to understand but difficult to resolve. And in fact, there is no way we can solve this situation in the short term. But, we can try to use the limited resources as much as possible by improving the process of robot production. In the past, we had no way to build various robot components separately and perform unit testing. Every time we changed parameters in the code, we needed to re-upload the program again. Apart from that, the compilation speed was very slow, and the code was messy... For various reasons, we wasted a lot of time.

The Json Exchange Network exists to improve the way we make robots. JEN is a middleware protocol and API standard that offers data distribution services. In ROS2, messages are exchanged using topics. All publishers and subscribers must use the same payload data format for each topic. In contrast, JEN uses nested paths and data in JSON format to provide a scalable architecture for data transfer. It allows us to build prototypes quickly, increase development speed, and reduce component-based development costs.

JEN was not built to replace ROS2; in fact, we can use JEN simultaneously with ROS2. We use JEN as the glue that holds the components together because a core that is simple and easy to maintain can bring convenience and save time. On the other hand, ROS2 can be used inside a component in a more complex situation.
