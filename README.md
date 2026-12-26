# CDN / Load Balancer: Front-End for Web Services

A load balancing project built for the Advanced Computer Networks course (CET261) at Elsewedy University of Technology (SUTech). It demonstrates how a front-end traffic layer distributes web requests, monitors backend health, and recovers from a failed backend.

## Problem

A single service endpoint can become a bottleneck. Without traffic distribution and health awareness, an unavailable backend can still receive requests and disrupt the service.

## Architecture

The project has two complementary parts. They are separate demonstrations and are not directly integrated.

1. **Application level (Ubuntu + HAProxy):** HAProxy acts as the load balancer in front of three Nginx web services.
2. **Network level (Cisco Packet Tracer):** a network model with a router, switches, and end devices to verify addressing, routing, and end-to-end connectivity.

## HAProxy load balancer

- One Ubuntu VM running HAProxy and three logical Nginx web services on ports 8081, 8082, and 8083
- HAProxy backend `web_servers` with servers `web1`, `web2`, and `web3`
- Requests are distributed across the three servers using Round Robin
- Health checks detect an unavailable backend and stop sending traffic to it
- HAProxy statistics dashboard shows backend UP/DOWN state and traffic distribution

## Backend Manager GUI

A custom Python (Tkinter) application that:

- Displays the availability of each backend
- Supports controlled service actions
- Shows offline alerts
- Complements the HAProxy stats view

## Failure detection and recovery

1. Stop web2
2. The health check fails
3. Traffic avoids port 8082
4. Restart web2 and it returns to the backend pool

## Packet Tracer topology

The network model covers client addressing, access switching, default gateway, routing, and server reachability. It validates network-level connectivity and is separate from HAProxy's application-level distribution.

## Repository contents

- `topology/`: Cisco Packet Tracer topology file
- `backend-manager/`: Python (Tkinter) Backend Manager GUI

The HAProxy and Nginx configuration files are not included in this repository.

## Limitations

- All three backends are logical services on the same Ubuntu VM, not separate hosts
- This is a demonstration of failure detection and recovery, not a real high-availability cluster

## Possible improvements

- Deploy backends on separate hosts
- Add TLS termination and access controls
- Use centralized logging and alerting
- Evaluate a true high-availability architecture

## Team

Team project (4 members), Advanced Computer Networks course.
