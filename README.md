# socat and podman
This project demonstrates how to use socat and how to map a virtual tty into a podman container

## socat
From the host run the following

```bash
socat -d -d pty,raw,echo=0,link=/tmp/ttySIM0 pty,raw,echo=0,link=/tmp/ttySIM1
```
This will create `/tmp/ttySIM0` and `/tmp/ttySIM1` both behaving like serial ports.

## podman container command
Map the virtual tty into the container `/dev/ttyUSB1`

```bash
podman run -it --device=/tmp/ttySIM1:/dev/ttyUSB1 alpine:3.23
```

Start a listing "process"

```bash
cat < /dev/ttyUSB1
```

## The transmitting part
From the host run the command

```bash
echo "Hello world!" > /tmp/ttySIM0
```

If everyting works you should see a "Hello world!" output inside the container
