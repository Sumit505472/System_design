**Difference between HTTP and HTTPS**

HTTPS is HTTP with encryption and verification. The only difference between the two protocols is that HTTPS uses TLS (SSL) to encrypt normal HTTP requests and responses, and to digitally sign those requests and responses. As a result, HTTPS is far more secure than HTTP.

**What is HTTP?**

**Ans:** HTTP stands for Hypertext Transfer Protocol, and it is a protocol — or a prescribed order and syntax for presenting information — used for transferring data over a network. Most information that is sent over the Internet, including website content and API calls, uses the HTTP protocol. There are two main kinds of HTTP messages: requests and responses.

**What is HTTPS?**

**Ans:** HTTPS is the secure version of HTTP, the protocol used for transferring data between your browser and a website.

a. It uses SSL/TLS encryption to secure the connection.

b. It ensures confidentiality, integrity, and authenticity of the data.

---

**What is Scaling and explain its types?**

Scaling is the process of increasing the capacity of a system so that it can handle a growing amount of load (requests from users' browsers, traffic).

**Types of Scaling**

1. **Vertical Scaling (Scaling Up)**
2. **Horizontal Scaling (Scaling Out)**


**1. Vertical Scaling (Scaling Up)**

Vertical scaling means increasing the power of a single machine to handle more load. This is done by adding more resources (CPU, RAM, storage) to an existing server.

**Advantages:**

1. Easier to maintain
2. Simpler to implement (just upgrade the server)
3. No need to modify the application code

**Disadvantages:**

1. There is a limit to how many resources can be added
2. If the single machine fails, the whole system will be down

**2. Horizontal Scaling (Scaling Out)**

Horizontal scaling means increasing the number of servers to handle load instead of upgrading a single server.

**Advantages:**

1. No limit to scalability
2. If one machine fails, the system will still run because multiple other servers are available
3. Cost effective in the long run as smaller machines are cheaper than large machines

**Disadvantages:**

1. Maintaining multiple servers is more difficult
2. Requires a load balancer to distribute traffic
3. The application must be designed to support distributed systems

![Horizontal and Vertical Scaling Difference](images/horizontalandverticaldiffernce.webp)


**When to Use Which?**

**Use Vertical Scaling when:**

- Your application does not support distributed architecture.
- Your workload is not very high.
- You want a simple solution with minimal management.

**Use Horizontal Scaling when:**

- You need high availability and fault tolerance.
- Your workload is increasing rapidly.
- Your application is designed to handle distributed computing.

