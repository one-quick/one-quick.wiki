# Welcome to the OneQuick wiki!

1. [What is OneQuick ?](https://github.com/one-quick/one-quick/wiki/_new#what-is-onequick-)
2. [When and Why is it needed ?](https://github.com/one-quick/one-quick/wiki/_new#when-and-why-is-it-needed-)
3. [How does the app solve the problem ?](https://github.com/one-quick/one-quick/wiki/_new#how-does-the-app-solve-the-problem-)
4. [Is there any future scope ?](https://github.com/one-quick/one-quick/wiki/_new#is-there-any-future-scope-)
5. [How is this solution unique from other solutions in the market ?](https://github.com/one-quick/one-quick/wiki/_new#how-is-this-solution-differentunique-from-other-solutions-in-market-)
6. [What is the selling factor this project holds ?](https://github.com/one-quick/one-quick/wiki/_new#describe-the-wow-factor-this-project-holds)
7. [What are the possible improvements that can be done ?](https://github.com/one-quick/one-quick/wiki/_new#what-are-the-future-plans-of-this-project-)

# **What is OneQuick ?**

* Decentralized chat application that enables real-time communication between multiple users, file transfer and VOIP capabilities
* seamless and secure messaging experience that does not require a server at the backend
* compatible with networks created with mobile hotspots in case a Wifi router is not available
* cross platform and provide native performance

# **When and Why is it needed ?**

Consider yourself in a college with a limited public Wifi network. The students are unable to successfully transfer files or make VoIP conversations. You can construct a standard client-server chat application at the college because it has a LAN connection. However this creates other issues, such as hosting and maintaining the server. Direct communication between two devices in a local area network can take the role of the server thanks to socket programming.

# **How does the app solve the problem ?**

![LAN](https://user-images.githubusercontent.com/90199376/229302779-3e6cb2f5-ad21-4bc4-be41-3fd1b76b4575.jpg)

The application can be configured to send data packets to the router with the destination IP address. The router maintains an IP table and redirects the data packet to the destination device and vice versa.

![Broadcast](https://user-images.githubusercontent.com/90199376/229302767-a84f8d89-e981-41cc-9553-19d5887f695c.png)

Due to the absence of a state or database or any reference, we need to first obtain all the available devices in the network which are installed with our app. This can be achieved by a networking concept called Broadcasting.

# **Is there any future scope ?**

* The decentralized chat app using socket programming has significant future scope.
* It provides an immediate messaging infrastructure in places where there is a LAN but no internet connection.
* As the app does not require a server, there is no cost of maintenance, making it a cost-effective communication solution.
* The app's compatibility with mobile hotspots in the absence of a WiFi router extends its usability in remote areas.
* The decentralized nature of the app also makes it more appealing to users who value data privacy, further expanding its potential for future growth and adoption.

# **How is this solution unique from other solutions in the market ?**

* The decentralized chat app using socket programming offers several advantages over other methods available in the market, such as P2P communication using Bluetooth and Wi-Fi Direct.
* One such example is the popular app SHAREit which uses Wifi direct for communication, our app is intended to be much feature rich and scalable than the mentioned app.
* Bluetooth is notoriously slow, and Wi-Fi Direct has significant limitations and lacks low-level control, making it difficult to scale up.
* Additionally, Wi-Fi Direct is not available on iOS, which limits its usability.
* In contrast, the decentralized chat app using socket programming offers reliable, efficient, and easy-to-use communication that can be used in areas with limited or no internet connectivity.
* The app's compatibility with LANs means it is ideal for use in college campuses, corporate offices, and other similar environments.
* As the app does not require a server, it offers a cost-effective communication solution with no maintenance costs.
* The app's decentralized nature also makes it more appealing to users who value data privacy, further expanding its potential for future growth and adoption.

# **What is the selling factor this project holds ?**

* Modern UI/UX design with the best tech stacks available in the market, including Flutter, which makes the app cross-platform.
* The ability to store chat data, call history, and file transfer history like a typical chat application.
* Data privacy protection, as conversations are not stored on a centralized server.
* Utilization of full bandwidth on LAN, which does not include any network limits as compared to server-client models where the internet speed varies from Wifi plan to plan.
* The app's compatibility with mobile hotspots means it can be used in remote areas where traditional chat apps may not work.
* The use of socket programming ensures that messages are delivered in real-time, providing a seamless chat experience for users.
* Support for file transfer and voice over IP (VoIP) makes it a comprehensive communication solution.

# **What are the possible improvements that can be done ?**

* Creating a self hostable, plug and play server for using this app across the internet.
* Hopes to convert this innovation into a successful startup.

