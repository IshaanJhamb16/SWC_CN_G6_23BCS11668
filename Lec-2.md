CDN (Content Delivery Network)

A Content Delivery Network (CDN) is a distributed network of servers located in different geographical regions that work together to deliver web content to users more quickly and efficiently. Instead of fetching data from a single origin server every time, users receive content from the CDN server closest to their location. This reduces latency, improves website performance, and decreases the load on the origin server.

CDNs are commonly used for delivering images, videos, JavaScript files, CSS files, and other static content. Popular websites and streaming platforms rely heavily on CDNs to provide fast and reliable access to users worldwide.

Push CDN

In a Push CDN, content is manually uploaded or "pushed" from the origin server to the CDN servers. The website owner is responsible for updating the CDN whenever new content is added or existing content is modified. Once the content is stored on the CDN servers, users can access it directly from those servers.

Push CDNs are suitable for websites that serve large amounts of static content that does not change frequently, such as videos, software downloads, and images.

Pull CDN

In a Pull CDN, content is automatically fetched from the origin server when it is requested for the first time. If a user requests a file that is not already stored in the CDN cache, the CDN retrieves it from the origin server, stores a copy, and serves it to the user. Future requests for the same file are then served directly from the CDN cache.

Pull CDNs are easier to manage because there is no need to manually upload content. Most modern websites use pull-based CDN architectures due to their flexibility and ease of maintenance.

Proxy Server

A Proxy Server is an intermediary server that sits between a client and a destination server. Instead of communicating directly with the target server, the client sends requests to the proxy server, which then forwards those requests on behalf of the client.

Proxy servers are used for security, privacy, content filtering, monitoring, and caching. They can hide a user's IP address, restrict access to certain websites, and improve performance by storing frequently accessed content locally.

Organizations often deploy proxy servers to monitor employee internet usage and enforce network policies. Proxy servers can also be used to bypass geographical restrictions and enhance anonymity while browsing.

There are several types of proxy servers, including Forward Proxies, Reverse Proxies, Transparent Proxies, and Anonymous Proxies, each serving different purposes depending on network requirements.

DORA Process

DORA stands for Discover, Offer, Request, and Acknowledge. It is the four-step process used by DHCP to assign an IP address to a device automatically when it joins a network.

The process begins with Discover, where a client device broadcasts a message to locate available DHCP servers on the network. Since the client does not yet have an IP address, this message is sent as a broadcast.

Next comes Offer, where one or more DHCP servers respond by offering an available IP address along with configuration details such as the subnet mask, default gateway, and DNS server addresses.

The client then sends a Request message indicating which offered IP address it wishes to use. This request is also broadcast so that all DHCP servers know which offer was accepted.

Finally, the DHCP server sends an Acknowledge (ACK) message confirming the lease of the IP address. After receiving this acknowledgment, the client can begin normal network communication.

The DORA process enables automatic network configuration and eliminates the need for manual IP address assignment.

DHCP (Dynamic Host Configuration Protocol)

Dynamic Host Configuration Protocol (DHCP) is a network management protocol used to automatically assign IP addresses and other network configuration parameters to devices connected to a network.

Without DHCP, network administrators would need to manually configure each device with an IP address, subnet mask, gateway, and DNS settings. DHCP simplifies this process by automating the assignment of these values.

When a device joins a network, it communicates with a DHCP server using the DORA process. The DHCP server allocates an available IP address from a predefined pool and leases it to the device for a specific period.

DHCP reduces administrative effort, minimizes configuration errors, and ensures efficient utilization of IP addresses within a network. It is widely used in homes, offices, schools, and enterprise environments.

DHCP uses UDP Port 67 on the server side and UDP Port 68 on the client side.

APIPA (Automatic Private IP Addressing)

Automatic Private IP Addressing (APIPA) is a feature used by devices when they are unable to obtain an IP address from a DHCP server.

If a device requests an IP address and receives no response from a DHCP server, it automatically assigns itself an IP address from the range 169.254.0.1 to 169.254.255.254. This allows communication with other devices on the same local network that also have APIPA addresses.

APIPA is primarily a fallback mechanism and indicates that the device could not successfully contact a DHCP server. While APIPA enables limited local communication, it does not provide access to other networks or the internet.

Network administrators often use the presence of an APIPA address as a troubleshooting indicator when diagnosing DHCP-related issues.
