# 5G Home Infrastructure Setup Guide

## Overview
This guide will help you set up a basic 5G infrastructure at home using open-source software and affordable hardware. This is perfect for learning, testing, and creating a private 5G network.

## ⚠️ Important Legal Notice
- This setup is for educational and personal use only
- Ensure compliance with local regulations regarding radio frequency usage
- Some components may require licensing in your jurisdiction
- Always follow safety guidelines for RF equipment

## Hardware Requirements (Budget-Friendly)

### Core Components
1. **Raspberry Pi 4 (8GB RAM)** - $70-100
   - Main controller for the 5G core network
   - Handles signaling and session management

2. **Software Defined Radio (SDR)**
   - **Option A**: RTL-SDR v3 - $30-50 (for basic testing)
   - **Option B**: BladeRF x40 - $400-600 (for better performance)
   - **Option C**: USRP B200mini - $700-900 (professional grade)

3. **Antennas**
   - **Omnidirectional**: 2.4GHz/5GHz WiFi antennas - $20-50
   - **Directional**: Yagi antennas for specific bands - $50-150

4. **Network Equipment**
   - **Router**: TP-Link Archer C7 or similar - $60-80
   - **Switch**: 8-port Gigabit switch - $30-50
   - **Cables**: Cat6/Cat7 Ethernet cables - $20-30

### Optional Components
- **Power over Ethernet (PoE) injectors** - $20-40
- **RF amplifiers** - $100-300 (depending on power requirements)
- **Spectrum analyzer** - $200-500 (for monitoring)

## Software Stack

### Open Source 5G Core
1. **Open5GS** - Open source 5G core network
2. **UERANSIM** - 5G UE and gNodeB simulator
3. **srsRAN** - Open source LTE/5G RAN implementation

### Operating System
- **Ubuntu Server 22.04 LTS** (recommended)
- **Raspberry Pi OS** (for Pi-based setup)

## Step-by-Step Setup

### Phase 1: Basic Network Infrastructure

#### 1.1 Install Ubuntu Server
```bash
# Download Ubuntu Server 22.04 LTS
# Install on your main server/PC
sudo apt update && sudo apt upgrade -y
```

#### 1.2 Install Dependencies
```bash
# Install required packages
sudo apt install -y git build-essential cmake pkg-config \
    libssl-dev libsctp-dev libyaml-dev libpcap-dev \
    libreadline-dev libncurses5-dev libmicrohttpd-dev \
    libcurl4-openssl-dev libnghttp2-dev libidn2-dev \
    libssh2-1-dev libpsl-dev libxml2-dev libjansson-dev \
    libsqlite3-dev libgmp-dev libgcrypt20-dev \
    libgnutls28-dev libtalloc-dev libpcsclite-dev \
    libusb-1.0-0-dev libpulse-dev libavcodec-dev \
    libavformat-dev libavutil-dev libswscale-dev \
    libavfilter-dev libavdevice-dev libswresample-dev \
    libpostproc-dev libavresample-dev libavcodec-extra \
    libavformat-extra libavutil-extra libswscale-extra \
    libavfilter-extra libavdevice-extra libswresample-extra \
    libpostproc-extra libavresample-extra
```

### Phase 2: Install Open5GS (5G Core)

#### 2.1 Clone and Build Open5GS
```bash
# Clone Open5GS repository
git clone https://github.com/open5gs/open5gs.git
cd open5gs

# Build and install
meson build
ninja -C build
sudo ninja -C build install
```

#### 2.2 Configure Open5GS
```bash
# Copy configuration files
sudo cp -r configs /etc/open5gs/
sudo cp -r build/configs/open5gs.conf /etc/open5gs/

# Edit main configuration
sudo nano /etc/open5gs/open5gs.conf
```

#### 2.3 Basic Open5GS Configuration
```yaml
# /etc/open5gs/open5gs.conf
logger:
  file: /var/log/open5gs/open5gs.log

amf:
  sbi:
    addr: 127.0.0.1
    port: 7777
  ngap:
    addr: 127.0.0.1
  guami:
    - plmn_id:
        mcc: 999
        mnc: 70
      amf_id:
        region: 2
        set: 1
        value: 1
  tai:
    - plmn_id:
        mcc: 999
        mnc: 70
      tac: 1
  security:
    integrity_order:
      - NIA0
    ciphering_order:
      - NEA0

smf:
  sbi:
    addr: 127.0.0.1
    port: 7777
  dns:
    - 8.8.8.8
    - 8.8.4.4
  subnet:
    - addr: 10.45.0.0/16
    - addr: 10.46.0.0/16
  dnn_list:
    - dnn: internet
      dns:
        - 8.8.8.8
        - 8.8.4.4
```

### Phase 3: Install UERANSIM (UE and gNodeB Simulator)

#### 3.1 Build UERANSIM
```bash
# Clone UERANSIM
git clone https://github.com/aligungr/UERANSIM.git
cd UERANSIM

# Build
make
```

#### 3.2 Configure UERANSIM
```bash
# Create configuration directory
mkdir -p ~/ueransim/config

# Create gNodeB configuration
cat > ~/ueransim/config/gnb.yaml << EOF
mcc: 999
mnc: 70

nci: 0x0000000100000000000000000000000000
idLength: 32

linkIp: 127.0.0.1
ngapIp: 127.0.0.1
gtpIp: 127.0.0.1

amfConfigs:
  - address: 127.0.0.1
    port: 38412

slices:
  - sst: 0x01
    sd: 0x010203

plmnList:
  - mcc: 999
    mnc: 70

tac: 1

# Optional: Configure bandwidth
bandwidth: 20
spacing: 0
dlArfcn: 368500
dlFreq: 1842.5
ulArfcn: 368500
ulFreq: 1747.5
EOF

# Create UE configuration
cat > ~/ueransim/config/ue.yaml << EOF
supi: 'imsi-999700000000001'
mcc: 999
mnc: 70

# Configure default slice
defaultSnssai:
  sst: 0x01
  sd: 0x010203

# Configure session
sessions:
  - type: IPv4
    apn: internet
    slice:
      sst: 0x01
      sd: 0x010203

# Configure keys (for testing)
key: 00112233445566778899aabbccddeeff
op: 00112233445566778899aabbccddeeff
amf: 8000

# Configure DNN
dnn: internet
EOF
```

### Phase 4: Install srsRAN (Alternative RAN Implementation)

#### 4.1 Build srsRAN
```bash
# Clone srsRAN
git clone https://github.com/srsran/srsRAN.git
cd srsRAN

# Build
mkdir build
cd build
cmake ../
make -j$(nproc)
sudo make install
sudo ldconfig
```

### Phase 5: Network Configuration

#### 5.1 Configure IP Forwarding
```bash
# Enable IP forwarding
echo 'net.ipv4.ip_forward=1' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv6.conf.all.forwarding=1' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

#### 5.2 Configure iptables for NAT
```bash
# Create NAT rules
sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
sudo iptables -A FORWARD -i ogstun -o eth0 -j ACCEPT
sudo iptables -A FORWARD -i eth0 -o ogstun -m state --state RELATED,ESTABLISHED -j ACCEPT

# Save rules
sudo iptables-save | sudo tee /etc/iptables/rules.v4
```

### Phase 6: Testing and Validation

#### 6.1 Start Open5GS Core
```bash
# Start AMF
sudo open5gs-amfd

# Start SMF
sudo open5gs-smfd

# Start UPF
sudo open5gs-upfd
```

#### 6.2 Start UERANSIM
```bash
# Start gNodeB
cd ~/ueransim
./build/nr-gnb -c config/gnb.yaml

# In another terminal, start UE
cd ~/ueransim
./build/nr-ue -c config/ue.yaml
```

#### 6.3 Monitor Network
```bash
# Check Open5GS logs
sudo tail -f /var/log/open5gs/open5gs.log

# Check UE connection status
# Look for successful registration messages
```

## Advanced Configuration

### Custom Frequency Bands
For legal operation, consider using:
- **2.4 GHz ISM band** (license-free in most countries)
- **5 GHz WiFi bands** (with power limitations)
- **CBRS band** (3.5 GHz, requires registration in US)

### Performance Optimization
1. **CPU Affinity**: Pin processes to specific CPU cores
2. **Real-time Kernel**: Use PREEMPT_RT kernel for better latency
3. **Network Tuning**: Optimize TCP/IP stack parameters

### Security Considerations
1. **Authentication**: Implement proper SIM authentication
2. **Encryption**: Enable air interface encryption
3. **Network Isolation**: Separate 5G network from main network

## Troubleshooting

### Common Issues
1. **UE Registration Fails**
   - Check AMF configuration
   - Verify PLMN settings
   - Check network connectivity

2. **No Data Connection**
   - Verify SMF/UPF configuration
   - Check iptables rules
   - Verify DNS settings

3. **High Latency**
   - Check CPU usage
   - Optimize network configuration
   - Consider hardware upgrades

### Debug Commands
```bash
# Check Open5GS status
sudo systemctl status open5gs-amfd
sudo systemctl status open5gs-smfd

# Monitor network interfaces
ip addr show
ip route show

# Check UE registration
sudo journalctl -u open5gs-amfd -f
```

## Cost Breakdown

### Minimum Setup (Basic Testing)
- Raspberry Pi 4 (8GB): $100
- RTL-SDR: $50
- Antennas: $30
- Network equipment: $100
- **Total: ~$280**

### Enhanced Setup (Better Performance)
- Mini PC (Intel NUC): $300
- BladeRF x40: $500
- Professional antennas: $150
- Network equipment: $150
- **Total: ~$1,100**

### Professional Setup
- Server-grade hardware: $1,000+
- USRP B200mini: $800
- Professional RF equipment: $500+
- **Total: $2,300+**

## Next Steps

1. **Start with basic setup** using RTL-SDR
2. **Test with UERANSIM** for initial validation
3. **Gradually upgrade** hardware as needed
4. **Explore advanced features** like network slicing
5. **Consider joining** open source communities

## Resources

### Documentation
- [Open5GS Documentation](https://open5gs.org/)
- [UERANSIM Wiki](https://github.com/aligungr/UERANSIM/wiki)
- [srsRAN Documentation](https://docs.srsran.com/)

### Community
- [Open5GS Discord](https://discord.gg/4KZb6k9)
- [srsRAN Community](https://github.com/srsran/srsRAN/discussions)

### Legal Resources
- [FCC Part 15](https://www.fcc.gov/engineering-technology/laboratory-division/general/equipment-authorization/part-15) (US)
- [Ofcom Regulations](https://www.ofcom.org.uk/) (UK)
- Check your local telecommunications authority

## Disclaimer

This guide is for educational purposes only. Users are responsible for:
- Complying with local regulations
- Obtaining necessary licenses
- Following safety guidelines
- Using equipment responsibly

Always consult with local authorities before deploying radio equipment.