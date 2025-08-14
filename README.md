# Containerizing VProfile Multi-Tier Web Application with Docker

## 📖 Project Overview
This project demonstrates how to deploy the **VProfile multi-tier Java web application** inside **Docker containers** instead of manually configuring each service on VMs.  
By leveraging **Docker** and **Docker Compose**, the entire application stack — web, application, caching, messaging, database, and search — can be provisioned and connected in minutes.

This approach significantly reduces:
- Deployment time
- Configuration errors
- Resource overhead compared to running multiple VMs

---

## 🔧 Why Docker?
In the previous manual deployment, each service (Nginx, Tomcat, MySQL, Memcached, RabbitMQ, Elasticsearch) was installed and configured on separate VMs.  
With Docker:
- Each service runs in its own **isolated container**
- Containers can be built from predefined **images**
- Networking between services is handled automatically by Docker Compose
- The entire stack can be started or stopped with a single command

---

## 🛠 Functions of Each Container

| Service         | Role in the Architecture |
|-----------------|---------------------------|
| **nginx**       | Reverse proxy forwarding HTTP requests to the Tomcat application server. |
| **tomcat**      | Runs the Java-based VProfile application (`ROOT.war`). |
| **rabbitmq**    | Message broker for asynchronous communication. |
| **memcached**   | In-memory cache to reduce MySQL query load. |
| **elasticsearch** | Indexes and retrieves search queries quickly. |
| **mysql**       | Relational database storing application data. |

---

## 📋 Prerequisites
Ensure you have:
- **Docker Engine** installed and running
- **Docker Compose** installed
- Git

Verify Docker is running:
```bash
systemctl status docker

Example: Building a Custom Docker Image
FROM ubuntu:latest AS BUILD_IMAGE
RUN apt update && apt install wget unzip -y
RUN wget https://www.tooplate.com/zip-templates/2128_tween_agency.zip
RUN unzip 2128_tween_agency.zip && cd 2128_tween_agency && tar -czf tween.tgz * && mv tween.tgz /root/tween.tgz

FROM ubuntu:latest
LABEL "project"="Marketing"
ENV DEBIAN_FRONTEND=noninteractive
RUN apt update && apt install apache2 git wget -y
COPY --from=BUILD_IMAGE /root/tween.tgz /var/www/html/
RUN cd /var/www/html/ && tar xzf tween.tgz
CMD ["/usr/sbin/apache2ctl", "-D", "FOREGROUND"]
VOLUME /var/log/apache2
WORKDIR /var/www/html/
EXPOSE 80

## 📚 References
- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [VProfile Project GitHub](https://github.com/devopshydclub/vprofile-project)
- [Nginx Official Docs](https://nginx.org/en/docs/)
- [Apache Tomcat Docs](https://tomcat.apache.org/)

