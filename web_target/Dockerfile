FROM ubuntu:20.04
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y openssh-server sudo && \
    mkdir /var/run/sshd
# create deploy user with no password (ssh-key only)
RUN useradd -m -s /bin/bash deploy && \
    usermod -aG sudo deploy && \
    mkdir -p /home/deploy/.ssh && chown -R deploy:deploy /home/deploy/.ssh
EXPOSE 22
CMD ["/usr/sbin/sshd","-D"]
