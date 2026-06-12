FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive

# Install SSH + basic tools
RUN apt update && apt install -y \
    openssh-server \
    sudo \
    vim \
    curl \
 && mkdir /var/run/sshd

# Create user
RUN useradd -m -s /bin/bash dev && \
    echo "dev:dev" | chpasswd && \
    adduser dev sudo

# Allow password auth (simple for testing)
RUN sed -i 's/#PasswordAuthentication yes/PasswordAuthentication yes/' /etc/ssh/sshd_config

# Disable root login (optional but cleaner)
RUN sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin no/' /etc/ssh/sshd_config

RUN echo "dev ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers

EXPOSE 22

CMD ["/usr/sbin/sshd", "-D"]