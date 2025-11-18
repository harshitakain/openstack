# openstack
# Devstack

# VM is running

<img width="1920" height="880" alt="Screenshot (262)" src="https://github.com/user-attachments/assets/12ab617e-cbe1-4ed2-8b98-53878f19ed89" />


#  DevStack Installation

# Setup Stack User
Create stack user
sudo useradd -s /bin/bash -d /opt/stack -m stack
echo "stack ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/stack
sudo su - stack

# Clone & Configure
# Clone repository
git clone https://opendev.org/openstack/devstack
cd devstack

# Create local.conf
cat > local.conf << EOF
[[local|localrc]]
ADMIN_PASSWORD=secret
DATABASE_PASSWORD=\$ADMIN_PASSWORD
RABBIT_PASSWORD=\$ADMIN_PASSWORD
SERVICE_PASSWORD=\$ADMIN_PASSWORD
HOST_IP=<YOUR_IP>
EOF

# Install
# Run installation
./stack.sh

# Source credentials after install
source openrc admin admin

# Management Commands
./stack.sh      # Install/Start
./unstack.sh    # Stop services
./clean.sh      # Remove everything

<img width="1407" height="1034" alt="image" src="https://github.com/user-attachments/assets/36230c3b-35f0-4525-bb82-839f4536fd14" />



# PuTTY/SSH Connection
# Basic SSH connection
ssh user@<ip-address>

# Root access
ssh root@<ip-address>

# With private key
ssh -i /path/to/key.pem user@<ip-address>
System Requirements Check
nproc          # CPU cores (min 4)
free -h        # RAM (min 8GB)
df -h          # Disk space (min 50GB)
cat /etc/os-release  # OS version
