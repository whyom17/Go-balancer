# Go-balancer

**A lightweight, high-performance TCP load balancer written in Go** — built from scratch as a learning project.

This project is my personal implementation and extension of core load balancing concepts. It distributes incoming TCP connections across multiple backend servers using various algorithms, performs active health checks, and includes basic failover support.

## Inspiration & Credits

This project is heavily inspired by **[GoBalancer](https://github.com/Dralt03/GoBalancer)** — a high-performance TCP load balancer created by **Dralt03 (Sauren Sharma)**.

I started this repository because I had never written anything in Go before. Studying the original GoBalancer helped me understand advanced topics like:
- Go concurrency patterns (`goroutines`, `sync.RWMutex`, atomic operations)
- TCP connection proxying
- Health checking and failover
- Clean layered architecture for networking applications

**Big thanks to Dralt03** for open-sourcing their excellent work under the MIT License. This project is an independent, beginner-friendly take built for learning purposes.

You can check out the original here:  
→ https://github.com/Dralt03/GoBalancer

---

## Features

- Multiple load balancing algorithms:
  - Round Robin
  - Least Connections
  - Weighted Round Robin
  - (Optional) IP Hash

- Active health checking (TCP + HTTP probes)
- Automatic detection and removal of unhealthy backends
- Graceful failover and recovery
- Thread-safe concurrent design using Go best practices
- Easy YAML-based configuration
- Structured logging
- Simple command-line flags for quick start

## Future Plans

- REST API for dynamic backend management
- Docker & Kubernetes service discovery
- Prometheus metrics
- Web dashboard for monitoring
- Rate limiting and connection limits
