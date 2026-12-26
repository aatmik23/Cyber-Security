# OpenVAS Setup with Docker

## Objective

To install Docker and run OpenVAS in a container.

## Tools Used

- Docker.
- OpenVAS image `immauss/openvas`.

## What I Did

1. I installed Docker.

```shell-session
sudo apt install docker.io
```

2. I ran OpenVAS in a detached container named `openvas`, mapping port 443.

```shell-session
sudo docker run -d -p 443:443 --name openvas immauss/openvas
```

3. I started the OpenVAS container.

![Starting the OpenVAS container](../../assets/Pasted%20image%2020260812004634.png)

*Figure: The terminal command docker start openvas.*

```shell-session
docker start openvas
```

## Findings

- Docker was installed with `sudo apt install docker.io`.
- OpenVAS was run as a container named `openvas`, with port 443 mapped to port 443.
- The container can be started again with `docker start openvas`.

## What I Learned

- OpenVAS can be run in a Docker container.
- The `-d` flag runs the container in detached mode.
- The `-p 443:443` option maps the container port to the host port.

## Conclusion

OpenVAS was set up using Docker. The container is named `openvas` and can be started with `docker start openvas`.
