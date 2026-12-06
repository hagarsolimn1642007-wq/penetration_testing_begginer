#### DNS and IP Address



1\. DNS (Domain Name System)



##### 1.1 What is DNS?



DNS (Domain Name System) is a system responsible for translating Domain Names into their corresponding IP Addresses through a process called DNS Resolution (Domain Name Resolution).



##### 1.2 Why Do We Need DNS?



When we enter a website name, such as "youtube.com", the browser needs the IP Address of the server to connect to it.



However, IP Addresses consist of numbers that are difficult for humans to remember.



That's why we use Domain Names, and DNS helps us find the IP Address associated with each Domain Name.



##### 1.3 How Does DNS Work?



When you type "youtube.com" into the browser, a process called DNS Recursive Resolution Flow takes place.



The process follows these steps:



###### Step 1: Enter the Domain Name



The user enters "youtube.com" into the browser.



###### Step 2: DNS Query



The browser or operating system starts searching for the IP Address associated with the Domain Name.



This request is called a DNS Query.



###### Step 3: DNS Resolver



The DNS Resolver receives the request and tries to find the required IP Address.



If the result is not available in the Cache, it may start searching through the following servers:



\- Root Name Server: Directs the query to the appropriate TLD Server.

\- TLD Name Server: Directs the query to the Authoritative Name Server responsible for the domain.

\- Authoritative Name Server: Returns the requested DNS Record, which may contain the IP Address.



###### Step 4: Return IP Address



The DNS Resolver returns the IP Address to the device.



###### Step 5: Connect to the Server



After obtaining the IP Address, the browser can start connecting to the requested server.



##### 1.4 Who Provides DNS Services?



DNS services are not necessarily provided by the Internet Service Provider (ISP).



The ISP may provide a DNS Resolver, but users can also use a different DNS Provider.



For example:



\- Google Public DNS.



This means users can use Google's DNS service instead of the default DNS service provided by their ISP.



\---



#### 2\. IP Address



##### 2.1 What is an IP Address?



An IP Address (Internet Protocol Address) is a numerical address used to identify a device or destination on the Internet or any other network.



Example:



An IP Address is similar to a home address. Just as we need a home address to send a letter to the correct person, we need an IP Address to deliver data to the correct device or destination.



Every device connected to the Internet has an IP Address suitable for connecting to its network.



##### 2.2 Who Assigns the IP Address?



&#x20;the ISP (Internet Service Provider) assigns the IP Address to the device.



ISP stands for Internet Service Provider.



It is the company that provides Internet connectivity.



##### 2.3 Domain Name vs. IP Address



IP Addresses consist of numbers that are difficult for humans to remember.



That's why we use Domain Names instead of remembering the IP Address of the server.



##### 2.4 IP Address in the OSI Model



The IP Address operates at the Network Layer (Layer 3) of the OSI Model.



Data Encapsulation



###### The process takes place as follows:



1\. TCP receives the data and adds a TCP Header. The result is called a TCP Segment.

2\. IP receives the TCP Segment and adds an IP Header.

3\. The result is called an IP Packet.



#### What Does the IP Header Contain?



The IP Header contains:



\- Source Address: The IP Address of the source.

\- Destination Address: The IP Address of the destination.

