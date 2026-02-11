# Rust pnet 库详细文档

## 📋 目录
1. [概述](#概述)
2. [安装与配置](#安装与配置)
3. [核心模块](#核心模块)
4. [数据包捕获](#数据包捕获)
5. [数据包构造与发送](#数据包构造与发送)
6. [网络协议解析](#网络协议解析)
7. [高级功能](#高级功能)
8. [示例代码](#示例代码)
9. [常见问题](#常见问题)

## 概述

`pnet`（Packet Networking）是一个用 Rust 编写的跨平台数据包操作库，提供底层网络数据包的捕获、构造、发送和解析功能。

### 特性
- 🔧 **跨平台支持**：Linux, macOS, Windows, BSD
- 📦 **零运行时开销**：编译时优化
- 🛡️ **内存安全**：Rust 所有权系统保证
- 📡 **协议支持全面**：以太网、IP、TCP、UDP、ICMP 等
- ⚡ **高性能**：直接访问原始套接字

## 安装与配置

### 1. 添加依赖
```toml
# Cargo.toml
[dependencies]
pnet = "0.35"
pnet_datalink = "0.35"
pnet_transport = "0.35"
pnet_packet = "0.35"
```

### 2. 平台特定依赖

#### Linux
```bash
# 安装 libpcap 开发文件
sudo apt-get install libpcap-dev  # Debian/Ubuntu
sudo yum install libpcap-devel    # RHEL/CentOS
```

#### macOS
```bash
brew install libpcap
```

#### Windows
- 安装 WinPcap 或 Npcap
- 确保开发环境包含 Windows SDK

### 3. 功能特性
```toml
# 可选特性
pnet = { version = "0.35", features = ["netmap", "pcap", "serde"] }
```
- `netmap`：高性能网络 I/O（Linux）
- `pcap`：libpcap 支持
- `serde`：序列化支持

## 核心模块

### 模块结构
```
pnet/
├── datalink    # 数据链路层操作
├── packet      # 数据包构造与解析
├── transport   # 传输层操作
└── util       # 工具函数
```

### 1. datalink 模块
负责网络接口管理和数据链路层操作。

#### 主要类型
```rust
use pnet_datalink::{NetworkInterface, Channel, channels, interfaces};

// 获取所有网络接口
let all_interfaces = interfaces();

// 查找特定接口
let interface = all_interfaces
    .into_iter()
    .filter(|iface| iface.name == "eth0")
    .next()
    .expect("找不到 eth0 接口");

// 接口属性
println!("接口名称: {}", interface.name);
println!("MAC地址: {:?}", interface.mac);
println!("IP地址: {:?}", interface.ips);
println!("索引: {}", interface.index);
```

#### 通道类型
```rust
use pnet_datalink::{ChannelType, Config};

let config = Config {
    write_buffer_size: 4096,
    read_buffer_size: 4096,
    read_timeout: Some(Duration::from_secs(1)),
    channel_type: ChannelType::Layer2,  // 或 Layer3, Layer3Only
    bpf_fd_attempts: 1000,
    linux_fanout: None,
    promiscuous: true,
};

// 创建通道
let (mut tx, mut rx) = match channels::channel(&interface, config) {
    Ok(Channel::Ethernet(tx, rx)) => (tx, rx),
    Ok(_) => panic!("未知通道类型"),
    Err(e) => panic!("创建通道失败: {}", e),
};
```

### 2. packet 模块
提供数据包的构造、解析和序列化功能。

#### 协议层次结构
```
EthernetPacket
    └── Ipv4Packet / Ipv6Packet
        └── TcpPacket / UdpPacket / IcmpPacket
            └── 应用层数据
```

#### 通用特性
```rust
pub trait Packet {
    fn packet(&self) -> &[u8];      // 获取原始字节
    fn payload(&self) -> &[u8];     // 获取负载
}

pub trait MutablePacket: Packet {
    fn packet_mut(&mut self) -> &mut [u8];
    fn payload_mut(&mut self) -> &mut [u8];
}
```

## 数据包捕获

### 1. 基础捕获器
```rust
use pnet_datalink::{self, NetworkInterface};
use pnet_packet::ethernet::{EthernetPacket, EtherTypes};
use pnet_packet::ipv4::Ipv4Packet;
use pnet_packet::tcp::TcpPacket;
use std::time::Duration;

fn capture_packets(interface_name: &str) {
    // 获取接口
    let interface = pnet_datalink::interfaces()
        .into_iter()
        .filter(|iface| iface.name == interface_name)
        .next()
        .expect("找不到指定接口");
    
    // 创建以太网通道
    let (_, mut rx) = match pnet_datalink::channel(&interface, Default::default()) {
        Ok(pnet_datalink::Channel::Ethernet(tx, rx)) => (tx, rx),
        Ok(_) => panic!("不支持的通道类型"),
        Err(e) => panic!("创建通道失败: {}", e),
    };
    
    println!("开始捕获 {} 上的数据包...", interface_name);
    
    loop {
        match rx.next() {
            Ok(packet) => {
                // 解析以太网帧
                if let Some(ethernet) = EthernetPacket::new(packet) {
                    process_ethernet_packet(&ethernet);
                }
            },
            Err(e) => {
                eprintln!("接收数据包错误: {}", e);
                break;
            }
        }
    }
}

fn process_ethernet_packet(ethernet: &EthernetPacket) {
    match ethernet.get_ethertype() {
        EtherTypes::Ipv4 => {
            if let Some(ipv4) = Ipv4Packet::new(ethernet.payload()) {
                println!("IPv4 数据包: {} -> {}", 
                    ipv4.get_source(), 
                    ipv4.get_destination()
                );
                process_ipv4_packet(&ipv4);
            }
        },
        EtherTypes::Ipv6 => {
            println!("IPv6 数据包");
        },
        EtherTypes::Arp => {
            println!("ARP 数据包");
        },
        _ => {
            // 其他协议类型
        }
    }
}

fn process_ipv4_packet(ipv4: &Ipv4Packet) {
    match ipv4.get_next_level_protocol() {
        pnet_packet::ip::IpNextHeaderProtocols::Tcp => {
            if let Some(tcp) = TcpPacket::new(ipv4.payload()) {
                println!("TCP 段: {}:{} -> {}:{}",
                    ipv4.get_source(),
                    tcp.get_source(),
                    ipv4.get_destination(),
                    tcp.get_destination()
                );
            }
        },
        pnet_packet::ip::IpNextHeaderProtocols::Udp => {
            println!("UDP 数据包");
        },
        pnet_packet::ip::IpNextHeaderProtocols::Icmp => {
            println!("ICMP 数据包");
        },
        _ => {
            // 其他协议
        }
    }
}
```

### 2. 带过滤的捕获
```rust
use pnet_datalink::MacAddr;
use pnet_packet::ethernet::EthernetPacket;
use pnet_packet::ipv4::Ipv4Packet;
use std::net::Ipv4Addr;

struct PacketFilter {
    source_ip: Option<Ipv4Addr>,
    dest_ip: Option<Ipv4Addr>,
    source_mac: Option<MacAddr>,
    dest_mac: Option<MacAddr>,
    protocol: Option<u8>,
}

impl PacketFilter {
    fn matches(&self, ethernet: &EthernetPacket) -> bool {
        // MAC地址过滤
        if let Some(src_mac) = self.source_mac {
            if ethernet.get_source() != src_mac {
                return false;
            }
        }
        
        if let Some(dst_mac) = self.dest_mac {
            if ethernet.get_destination() != dst_mac {
                return false;
            }
        }
        
        // IP地址过滤
        if ethernet.get_ethertype() == EtherTypes::Ipv4 {
            if let Some(ipv4) = Ipv4Packet::new(ethernet.payload()) {
                if let Some(src_ip) = self.source_ip {
                    if ipv4.get_source() != src_ip {
                        return false;
                    }
                }
                
                if let Some(dst_ip) = self.dest_ip {
                    if ipv4.get_destination() != dst_ip {
                        return false;
                    }
                }
                
                // 协议过滤
                if let Some(proto) = self.protocol {
                    if ipv4.get_next_level_protocol().0 != proto {
                        return false;
                    }
                }
            }
        }
        
        true
    }
}
```

### 3. 性能优化捕获
```rust
use pnet_datalink::{Channel, ChannelType, Config};
use std::sync::mpsc;
use std::thread;

fn high_performance_capture(interface_name: &str, num_threads: usize) {
    let interface = get_interface_by_name(interface_name);
    
    // 创建多个线程并行处理
    let (tx, rx) = mpsc::channel();
    
    for thread_id in 0..num_threads {
        let tx_clone = tx.clone();
        let iface = interface.clone();
        
        thread::spawn(move || {
            capture_thread(thread_id, iface, tx_clone);
        });
    }
    
    // 处理结果
    for result in rx {
        // 处理捕获的数据包
        println!("收到数据包: {:?}", result);
    }
}

fn capture_thread(thread_id: usize, interface: NetworkInterface, tx: mpsc::Sender<Vec<u8>>) {
    let config = Config {
        channel_type: ChannelType::Layer2,
        promiscuous: true,
        read_timeout: Some(Duration::from_millis(100)),
        ..Default::default()
    };
    
    let (_, mut rx) = match pnet_datalink::channel(&interface, config) {
        Ok(Channel::Ethernet(_, rx)) => rx,
        _ => return,
    };
    
    let mut batch = Vec::with_capacity(1000);
    
    loop {
        match rx.next() {
            Ok(packet) => {
                batch.push(packet.to_vec());
                
                // 批量发送
                if batch.len() >= 1000 {
                    if tx.send(batch).is_err() {
                        break;
                    }
                    batch = Vec::with_capacity(1000);
                }
            }
            Err(_) => {
                // 发送剩余数据包
                if !batch.is_empty() {
                    let _ = tx.send(batch);
                }
                break;
            }
        }
    }
}
```

## 数据包构造与发送

### 1. 以太网帧构造
```rust
use pnet_packet::ethernet::{EthernetPacket, MutableEthernetPacket, EtherTypes};
use pnet_packet::ethernet::MacAddr;
use pnet_packet::Packet;

fn build_ethernet_frame(
    src_mac: MacAddr,
    dst_mac: MacAddr,
    ethertype: EtherTypes,
    payload: &[u8]
) -> Vec<u8> {
    // 计算总长度
    let total_len = EthernetPacket::minimum_packet_size() + payload.len();
    let mut buffer = vec![0u8; total_len];
    
    // 创建可变的以太网包
    let mut ethernet = MutableEthernetPacket::new(&mut buffer)
        .expect("创建以太网包失败");
    
    // 设置字段
    ethernet.set_source(src_mac);
    ethernet.set_destination(dst_mac);
    ethernet.set_ethertype(ethertype);
    ethernet.set_payload(payload);
    
    buffer
}
```

### 2. IP 数据包构造
```rust
use pnet_packet::ipv4::{Ipv4Packet, MutableIpv4Packet, IpNextHeaderProtocols};
use pnet_packet::Packet;
use std::net::Ipv4Addr;

fn build_ipv4_packet(
    src_ip: Ipv4Addr,
    dst_ip: Ipv4Addr,
    ttl: u8,
    protocol: IpNextHeaderProtocols,
    payload: &[u8]
) -> Vec<u8> {
    let total_len = Ipv4Packet::minimum_packet_size() + payload.len();
    let mut buffer = vec![0u8; total_len];
    
    let mut ipv4 = MutableIpv4Packet::new(&mut buffer)
        .expect("创建IPv4包失败");
    
    ipv4.set_version(4);
    ipv4.set_header_length(5);  // 5 * 4 = 20字节
    ipv4.set_total_length(total_len as u16);
    ipv4.set_ttl(ttl);
    ipv4.set_next_level_protocol(protocol);
    ipv4.set_source(src_ip);
    ipv4.set_destination(dst_ip);
    
    // 计算校验和
    let checksum = pnet_packet::ipv4::checksum(&ipv4.to_immutable());
    ipv4.set_checksum(checksum);
    
    ipv4.set_payload(payload);
    
    buffer
}
```

### 3. TCP 段构造
```rust
use pnet_packet::tcp::{TcpPacket, MutableTcpPacket, TcpFlags};
use pnet_packet::Packet;

fn build_tcp_segment(
    src_port: u16,
    dst_port: u16,
    seq: u32,
    ack: u32,
    flags: u8,
    window: u16,
    payload: &[u8]
) -> Vec<u8> {
    let total_len = TcpPacket::minimum_packet_size() + payload.len();
    let mut buffer = vec![0u8; total_len];
    
    let mut tcp = MutableTcpPacket::new(&mut buffer)
        .expect("创建TCP包失败");
    
    tcp.set_source(src_port);
    tcp.set_destination(dst_port);
    tcp.set_sequence(seq);
    tcp.set_acknowledgement(ack);
    tcp.set_data_offset(5);  // 5 * 4 = 20字节
    tcp.set_flags(flags);
    tcp.set_window(window);
    
    // 注意：TCP校验和需要伪头部，通常在发送时计算
    // tcp.set_checksum(0);
    
    tcp.set_payload(payload);
    
    buffer
}
```

### 4. 完整数据包发送
```rust
use pnet_datalink::{self, NetworkInterface, MacAddr};
use pnet_packet::ethernet::{EthernetPacket, MutableEthernetPacket, EtherTypes};
use pnet_packet::ipv4::{Ipv4Packet, MutableIpv4Packet, IpNextHeaderProtocols};
use pnet_packet::tcp::{TcpPacket, MutableTcpPacket, TcpFlags};
use pnet_packet::Packet;
use std::net::Ipv4Addr;

fn send_custom_tcp_packet(
    interface: &NetworkInterface,
    src_mac: MacAddr,
    dst_mac: MacAddr,
    src_ip: Ipv4Addr,
    dst_ip: Ipv4Addr,
    src_port: u16,
    dst_port: u16,
    payload: &[u8]
) -> Result<(), Box<dyn std::error::Error>> {
    // 1. 创建TCP段
    let tcp_buffer = build_tcp_segment(
        src_port, dst_port,
        1000,  // 序列号
        0,     // 确认号
        TcpFlags::SYN,
        5840,  // 窗口大小
        payload
    );
    
    // 2. 创建IPv4包
    let ip_buffer = build_ipv4_packet(
        src_ip, dst_ip,
        64,  // TTL
        IpNextHeaderProtocols::Tcp,
        &tcp_buffer
    );
    
    // 3. 创建以太网帧
    let ether_buffer = build_ethernet_frame(
        src_mac, dst_mac,
        EtherTypes::Ipv4,
        &ip_buffer
    );
    
    // 4. 发送数据包
    let (mut tx, _) = match pnet_datalink::channel(interface, Default::default()) {
        Ok(pnet_datalink::Channel::Ethernet(tx, rx)) => (tx, rx),
        _ => return Err("创建通道失败".into()),
    };
    
    tx.send_to(&ether_buffer, None)
        .expect("发送数据包失败")
        .expect("发送超时");
    
    Ok(())
}
```

### 5. 数据包发送器封装
```rust
use pnet_datalink::{NetworkInterface, Channel, MacAddr};
use std::collections::VecDeque;
use std::sync::{Arc, Mutex};
use std::thread;
use std::time::{Duration, Instant};

struct PacketSender {
    interface: NetworkInterface,
    tx: Box<dyn pnet_datalink::DataLinkSender>,
    queue: Arc<Mutex<VecDeque<Vec<u8>>>>,
    batch_size: usize,
}

impl PacketSender {
    fn new(interface: NetworkInterface, batch_size: usize) -> Self {
        let (tx, _) = match pnet_datalink::channel(&interface, Default::default()) {
            Ok(Channel::Ethernet(tx, rx)) => (tx, rx),
            _ => panic!("不支持的通道类型"),
        };
        
        Self {
            interface,
            tx,
            queue: Arc::new(Mutex::new(VecDeque::new())),
            batch_size,
        }
    }
    
    fn enqueue(&self, packet: Vec<u8>) {
        let mut queue = self.queue.lock().unwrap();
        queue.push_back(packet);
    }
    
    fn start_sender_thread(&self) {
        let tx = self.tx.clone();
        let queue = Arc::clone(&self.queue);
        let batch_size = self.batch_size;
        
        thread::spawn(move || {
            let mut batch = Vec::with_capacity(batch_size);
            
            loop {
                {
                    let mut q = queue.lock().unwrap();
                    while let Some(packet) = q.pop_front() {
                        batch.push(packet);
                        
                        if batch.len() >= batch_size {
                            break;
                        }
                    }
                }
                
                if !batch.is_empty() {
                    // 批量发送
                    for packet in &batch {
                        let _ = tx.send_to(packet, None);
                    }
                    
                    batch.clear();
                } else {
                    thread::sleep(Duration::from_micros(10));
                }
            }
        });
    }
}
```

## 网络协议解析

### 1. 深度包解析
```rust
use pnet_packet::{
    ethernet::EthernetPacket,
    ipv4::Ipv4Packet,
    ipv6::Ipv6Packet,
    tcp::TcpPacket,
    udp::UdpPacket,
    icmp::{IcmpPacket, IcmpTypes},
    arp::ArpPacket,
};

struct PacketParser {
    // 解析状态
}

impl PacketParser {
    fn parse_packet(&self, raw_data: &[u8]) -> Option<ParsedPacket> {
        if let Some(ethernet) = EthernetPacket::new(raw_data) {
            match ethernet.get_ethertype() {
                EtherTypes::Ipv4 => self.parse_ipv4(ethernet.payload()),
                EtherTypes::Ipv6 => self.parse_ipv6(ethernet.payload()),
                EtherTypes::Arp => self.parse_arp(ethernet.payload()),
                _ => None,
            }
        } else {
            None
        }
    }
    
    fn parse_ipv4(&self, payload: &[u8]) -> Option<ParsedPacket> {
        if let Some(ipv4) = Ipv4Packet::new(payload) {
            match ipv4.get_next_level_protocol() {
                IpNextHeaderProtocols::Tcp => self.parse_tcp(&ipv4, ipv4.payload()),
                IpNextHeaderProtocols::Udp => self.parse_udp(&ipv4, ipv4.payload()),
                IpNextHeaderProtocols::Icmp => self.parse_icmp(&ipv4, ipv4.payload()),
                _ => Some(ParsedPacket::Unknown),
            }
        } else {
            None
        }
    }
    
    fn parse_tcp(&self, ipv4: &Ipv4Packet, payload: &[u8]) -> Option<ParsedPacket> {
        if let Some(tcp) = TcpPacket::new(payload) {
            // 解析TCP选项
            let options = self.parse_tcp_options(tcp.get_options());
            
            // 解析应用层协议
            let application_data = self.parse_application_protocol(
                ipv4.get_destination(),
                tcp.get_destination(),
                tcp.payload()
            );
            
            Some(ParsedPacket::Tcp(TcpInfo {
                src_port: tcp.get_source(),
                dst_port: tcp.get_destination(),
                seq: tcp.get_sequence(),
                ack: tcp.get_acknowledgement(),
                flags: tcp.get_flags(),
                window: tcp.get_window(),
                options,
                payload_length: tcp.payload().len(),
                application_data,
            }))
        } else {
            None
        }
    }
    
    fn parse_tcp_options(&self, options: &[u8]) -> Vec<TcpOption> {
        let mut result = Vec::new();
        let mut i = 0;
        
        while i < options.len() {
            if options[i] == 0 {
                // End of options
                break;
            } else if options[i] == 1 {
                // NOP
                i += 1;
                continue;
            }
            
            if i + 1 < options.len() {
                let length = options[i + 1] as usize;
                if i + length <= options.len() {
                    result.push(TcpOption {
                        kind: options[i],
                        data: options[i + 2..i + length].to_vec(),
                    });
                }
                i += length;
            } else {
                break;
            }
        }
        
        result
    }
    
    fn parse_application_protocol(
        &self,
        dst_ip: Ipv4Addr,
        dst_port: u16,
        payload: &[u8]
    ) -> Option<ApplicationData> {
        match dst_port {
            80 | 8080 => self.parse_http(payload),
            443 => self.parse_tls(payload),
            53 => self.parse_dns(payload),
            25 | 587 => self.parse_smtp(payload),
            110 => self.parse_pop3(payload),
            143 => self.parse_imap(payload),
            _ => None,
        }
    }
    
    fn parse_http(&self, payload: &[u8]) -> Option<ApplicationData> {
        if payload.len() >= 4 {
            // 简单的HTTP检测
            if &payload[0..4] == b"GET " || &payload[0..4] == b"POST" ||
               &payload[0..4] == b"HTTP" {
                return Some(ApplicationData::Http);
            }
        }
        None
    }
}
```

### 2. 协议统计
```rust
use std::collections::HashMap;
use std::sync::{Arc, Mutex};
use std::time::{Duration, Instant};

struct ProtocolStatistics {
    start_time: Instant,
    packet_counts: HashMap<String, u64>,
    byte_counts: HashMap<String, u64>,
    protocol_ports: HashMap<String, HashMap<u16, u64>>,
    top_talkers: HashMap<String, u64>,
}

impl ProtocolStatistics {
    fn new() -> Self {
        Self {
            start_time: Instant::now(),
            packet_counts: HashMap::new(),
            byte_counts: HashMap::new(),
            protocol_ports: HashMap::new(),
            top_talkers: HashMap::new(),
        }
    }
    
    fn update(&mut self, packet: &ParsedPacket, size: usize) {
        let protocol_name = packet.protocol_name();
        
        // 更新包计数
        *self.packet_counts.entry(protocol_name.clone()).or_insert(0) += 1;
        
        // 更新字节计数
        *self.byte_counts.entry(protocol_name.clone()).or_insert(0) += size as u64;
        
        // 更新端口统计
        if let Some(port) = packet.dst_port() {
            let ports = self.protocol_ports
                .entry(protocol_name.clone())
                .or_insert_with(HashMap::new);
            *ports.entry(port).or_insert(0) += 1;
        }
        
        // 更新活跃主机
        if let Some(ip) = packet.src_ip() {
            *self.top_talkers.entry(ip.to_string()).or_insert(0) += 1;
        }
    }
    
    fn print_summary(&self) {
        let duration = self.start_time.elapsed();
        let total_packets: u64 = self.packet_counts.values().sum();
        let total_bytes: u64 = self.byte_counts.values().sum();
        
        println!("=== 网络流量统计 ===");
        println!("运行时间: {:.2?}", duration);
        println!("总数据包: {}", total_packets);
        println!("总字节数: {} ({:.2} MB)", 
            total_bytes, 
            total_bytes as f64 / 1024.0 / 1024.0
        );
        println!("平均速率: {:.2} pps, {:.2} Mbps",
            total_packets as f64 / duration.as_secs_f64(),
            (total_bytes * 8) as f64 / duration.as_secs_f64() / 1_000_000.0
        );
        
        println!("\n=== 协议分布 ===");
        for (protocol, count) in &self.packet_counts {
            let bytes = self.byte_counts.get(protocol).unwrap_or(&0);
            let percentage = (*count as f64 / total_packets as f64) * 100.0;
            println!("{:<10} {:>10} packets ({:5.1}%) {:>10} bytes",
                protocol, count, percentage, bytes);
        }
        
        println!("\n=== 最活跃主机 ===");
        let mut top_talkers: Vec<(&String, &u64)> = self.top_talkers.iter().collect();
        top_talkers.sort_by(|a, b| b.1.cmp(a.1));
        
        for (i, (host, count)) in top_talkers.iter().take(10).enumerate() {
            println!("{:2}. {:<15} {:>10} packets", i + 1, host, count);
        }
    }
}
```

## 高级功能

### 1. ARP 欺骗检测
```rust
use pnet_packet::arp::{ArpPacket, ArpOperations};
use std::collections::HashMap;
use std::net::Ipv4Addr;
use std::time::{Duration, Instant};

struct ArpSpoofDetector {
    arp_table: HashMap<Ipv4Addr, (MacAddr, Instant)>,
    suspicious_events: Vec<ArpEvent>,
    detection_window: Duration,
}

impl ArpSpoofDetector {
    fn new(detection_window: Duration) -> Self {
        Self {
            arp_table: HashMap::new(),
            suspicious_events: Vec::new(),
            detection_window,
        }
    }
    
    fn process_arp_packet(&mut self, arp: &ArpPacket) {
        if arp.get_operation() == ArpOperations::Reply {
            let sender_ip = arp.get_sender_proto_addr();
            let sender_mac = arp.get_sender_hw_addr();
            let now = Instant::now();
            
            if let Some((existing_mac, last_seen)) = self.arp_table.get_mut(&sender_ip) {
                if *existing_mac != sender_mac {
                    // MAC地址变化，可能是ARP欺骗
                    let time_since_last = now.duration_since(*last_seen);
                    
                    if time_since_last < self.detection_window {
                        self.suspicious_events.push(ArpEvent {
                            timestamp: now,
                            ip: sender_ip,
                            old_mac: *existing_mac,
                            new_mac: sender_mac,
                            confidence: self.calculate_confidence(time_since_last),
                        });
                        
                        println!("⚠️ ARP欺骗检测: IP={}, 旧MAC={:?}, 新MAC={:?}",
                            sender_ip, existing_mac, sender_mac);
                    }
                    
                    *existing_mac = sender_mac;
                }
                *last_seen = now;
            } else {
                // 新条目
                self.arp_table.insert(sender_ip, (sender_mac, now));
            }
        }
    }
    
    fn calculate_confidence(&self, time_since_last: Duration) -> f32 {
        // 时间越短，置信度越高
        let max_window = self.detection_window.as_secs_f32();
        let elapsed = time_since_last.as_secs_f32();
        
        if elapsed >= max_window {
            0.0
        } else {
            1.0 - (elapsed / max_window)
        }
    }
    
    fn cleanup_old_entries(&mut self) {
        let now = Instant::now();
        self.arp_table.retain(|_, (_, last_seen)| {
            now.duration_since(*last_seen) < Duration::from_secs(300)
        });
    }
}
```

### 2. TCP 连接跟踪
```rust
use std::collections::HashMap;
use std::net::{Ipv4Addr, SocketAddrV4};
use std::time::{Duration, Instant};

#[derive(Debug, Clone)]
enum TcpState {
    Closed,
    Listen,
    SynSent,
    SynReceived,
    Established,
    FinWait1,
    FinWait2,
    CloseWait,
    Closing,
    LastAck,
    TimeWait,
}

struct TcpConnection {
    src: SocketAddrV4,
    dst: SocketAddrV4,
    state: TcpState,
    seq: u32,
    ack: u32,
    start_time: Instant,
    last_seen: Instant,
    packets_sent: u32,
    packets_received: u32,
    bytes_sent: u64,
    bytes_received: u64,
}

struct TcpTracker {
    connections: HashMap<(SocketAddrV4, SocketAddrV4), TcpConnection>,
    timeout: Duration,
}

impl TcpTracker {
    fn new(timeout: Duration) -> Self {
        Self {
            connections: HashMap::new(),
            timeout,
        }
    }
    
    fn process_tcp_packet(
        &mut self,
        src_ip: Ipv4Addr,
        dst_ip: Ipv4Addr,
        tcp: &TcpPacket
    ) {
        let src = SocketAddrV4::new(src_ip, tcp.get_source());
        let dst = SocketAddrV4::new(dst_ip, tcp.get_destination());
        let now = Instant::now();
        
        let key = if src.port() < dst.port() {
            (src, dst)
        } else {
            (dst, src)
        };
        
        let flags = tcp.get_flags();
        
        match self.connections.get_mut(&key) {
            Some(conn) => {
                // 更新现有连接
                conn.last_seen = now;
                
                // 更新状态机
                self.update_tcp_state(conn, flags, tcp.get_sequence());
                
                // 更新统计
                if conn.src == src {
                    conn.packets_sent += 1;
                    conn.bytes_sent += tcp.payload().len() as u64;
                } else {
                    conn.packets_received += 1;
                    conn.bytes_received += tcp.payload().len() as u64;
                }
            }
            None => {
                // 新连接
                if flags & TcpFlags::SYN != 0 && flags & TcpFlags::ACK == 0 {
                    let conn = TcpConnection {
                        src,
                        dst,
                        state: TcpState::SynSent,
                        seq: tcp.get_sequence(),
                        ack: tcp.get_acknowledgement(),
                        start_time: now,
                        last_seen: now,
                        packets_sent: 1,
                        packets_received: 0,
                        bytes_sent: tcp.payload().len() as u64,
                        bytes_received: 0,
                    };
                    
                    self.connections.insert(key, conn);
                }
            }
        }
        
        // 清理超时连接
        self.cleanup_timeout_connections(now);
    }
    
    fn update_tcp_state(&self, conn: &mut TcpConnection, flags: u8, seq: u32) {
        // 简化的TCP状态机
        match conn.state {
            TcpState::SynSent => {
                if flags & TcpFlags::SYN != 0 && flags & TcpFlags::ACK != 0 {
                    conn.state = TcpState::SynReceived;
                }
            }
            TcpState::SynReceived => {
                if flags & TcpFlags::ACK != 0 {
                    conn.state = TcpState::Established;
                }
            }
            TcpState::Established => {
                if flags & TcpFlags::FIN != 0 {
                    conn.state = TcpState::FinWait1;
                }
            }
            _ => {}
        }
        
        // 更新序列号
        conn.seq = seq;
    }
    
    fn cleanup_timeout_connections(&mut self, now: Instant) {
        self.connections.retain(|_, conn| {
            now.duration_since(conn.last_seen) < self.timeout
        });
    }
    
    fn print_connections(&self) {
        println!("=== 活跃TCP连接 ===");
        for (_, conn) in &self.connections {
            let duration = conn.last_seen.duration_since(conn.start_time);
            println!("{}:{} -> {}:{} | {:?} | {:.1}s | ↑{}↓{}",
                conn.src.ip(), conn.src.port(),
                conn.dst.ip(), conn.dst.port(),
                conn.state,
                duration.as_secs_f32(),
                conn.bytes_sent,
                conn.bytes_received
            );
        }
    }
}
```

## 示例代码

### 1. 简单的网络嗅探器
```rust
use pnet_datalink::{self, NetworkInterface};
use pnet_packet::ethernet::{EthernetPacket, EtherTypes};
use pnet_packet::ipv4::Ipv4Packet;
use pnet_packet::tcp::TcpPacket;
use pnet_packet::udp::UdpPacket;
use pnet_packet::Packet;
use std::env;

fn main() {
    // 获取命令行参数
    let args: Vec<String> = env::args().collect();
    let interface_name = if args.len() > 1 {
        &args[1]
    } else {
        "eth0"
    };
    
    // 获取网络接口
    let interface = pnet_datalink::interfaces()
        .into_iter()
        .filter(|iface| iface.name == interface_name)
        .next()
        .expect(&format!("找不到接口: {}", interface_name));
    
    println!("正在监听接口: {}", interface.name);
    println!("MAC地址: {:?}", interface.mac);
    
    // 创建通道
    let (_, mut rx) = match pnet_datalink::channel(&interface, Default::default()) {
        Ok(pnet_datalink::Channel::Ethernet(tx, rx)) => (tx, rx),
        Ok(_) => panic!("不支持的通道类型"),
        Err(e) => panic!("创建通道失败: {}", e),
    };
    
    let mut packet_count = 0;
    
    loop {
        match rx.next() {
            Ok(packet) => {
                packet_count += 1;
                if let Some(ethernet) = EthernetPacket::new(packet) {
                    print_packet_info(&ethernet, packet_count);
                }
                
                // 只显示前100个数据包
                if packet_count >= 100 {
                    break;
                }
            }
            Err(e) => {
                eprintln!("接收错误: {}", e);
                break;
            }
        }
    }
}

fn print_packet_info(ethernet: &EthernetPacket, count: usize) {
    println!("\n=== 数据包 #{} ===", count);
    println!("源MAC: {:?}", ethernet.get_source());
    println!("目的MAC: {:?}", ethernet.get_destination());
    
    match ethernet.get_ethertype() {
        EtherTypes::Ipv4 => {
            if let Some(ipv4) = Ipv4Packet::new(ethernet.payload()) {
                println!("IPv4: {} -> {}", 
                    ipv4.get_source(), 
                    ipv4.get_destination()
                );
                
                match ipv4.get_next_level_protocol() {
                    pnet_packet::ip::IpNextHeaderProtocols::Tcp => {
                        if let Some(tcp) = TcpPacket::new(ipv4.payload()) {
                            println!("TCP: {}:{} -> {}:{}",
                                ipv4.get_source(),
                                tcp.get_source(),
                                ipv4.get_destination(),
                                tcp.get_destination()
                            );
                            println!("标志: {:08b}", tcp.get_flags());
                        }
                    }
                    pnet_packet::ip::IpNextHeaderProtocols::Udp => {
                        if let Some(udp) = UdpPacket::new(ipv4.payload()) {
                            println!("UDP: {}:{} -> {}:{}",
                                ipv4.get_source(),
                                udp.get_source(),
                                ipv4.get_destination(),
                                udp.get_destination()
                            );
                        }
                    }
                    _ => {}
                }
            }
        }
        EtherTypes::Arp => {
            println!("协议: ARP");
        }
        _ => {
            println!("协议: 其他 (0x{:04x})", ethernet.get_ethertype().0);
        }
    }
    
    println!("长度: {} 字节", ethernet.packet().len());
}
```

### 2. 数据包生成器（Ping工具）
```rust
use pnet_datalink::{self, NetworkInterface};
use pnet_packet::ethernet::{EthernetPacket, MutableEthernetPacket, EtherTypes};
use pnet_packet::ipv4::{Ipv4Packet, MutableIpv4Packet, IpNextHeaderProtocols};
use pnet_packet::icmp::{IcmpPacket, IcmpTypes, IcmpCodes, MutableIcmpPacket};
use pnet_packet::icmp::echo_request::MutableEchoRequestPacket;
use pnet_packet::Packet;
use std::net::Ipv4Addr;
use std::time::{Duration, Instant};

fn send_ping(
    interface: &NetworkInterface,
    target_ip: Ipv4Addr,
    count: usize,
    timeout: Duration
) -> Result<PingStats, Box<dyn std::error::Error>> {
    let source_ip = interface.ips
        .iter()
        .filter(|ip| ip.is_ipv4())
        .map(|ip| ip.ip())
        .next()
        .ok_or("找不到IPv4地址")?;
    
    let source_mac = interface.mac.ok_or("找不到MAC地址")?;
    
    // 需要获取目标MAC地址（通过ARP）
    let target_mac = resolve_mac_address(interface, target_ip)?;
    
    let (mut tx, _) = match pnet_datalink::channel(interface, Default::default()) {
        Ok(pnet_datalink::Channel::Ethernet(tx, rx)) => (tx, rx),
        _ => return Err("创建通道失败".into()),
    };
    
    let mut stats = PingStats::new();
    
    for seq in 0..count {
        let start = Instant::now();
        
        // 构造ICMP Echo Request
        let packet = build_icmp_echo_request(
            source_mac, target_mac,
            source_ip, target_ip,
            seq as u16,
        );
        
        // 发送
        tx.send_to(&packet, None)
            .expect("发送失败")?;
        
        // 等待回复（简化实现）
        // 实际应用中需要监听回复
        std::thread::sleep(Duration::from_millis(1000));
        
        let elapsed = start.elapsed();
        
        if elapsed < timeout {
            stats.success += 1;
            stats.total_time += elapsed;
            println!("来自 {} 的回复: 时间={:?}", target_ip, elapsed);
        } else {
            stats.failed += 1;
            println!("请求超时");
        }
    }
    
    Ok(stats)
}

fn build_icmp_echo_request(
    src_mac: pnet_datalink::MacAddr,
    dst_mac: pnet_datalink::MacAddr,
    src_ip: Ipv4Addr,
    dst_ip: Ipv4Addr,
    sequence: u16,
) -> Vec<u8> {
    // ICMP负载（通常包含时间戳）
    let icmp_payload = vec![0u8; 32];
    
    // 构建ICMP包
    let icmp_total_len = 8 + icmp_payload.len();
    let mut icmp_buffer = vec![0u8; icmp_total_len];
    
    {
        let mut icmp = MutableIcmpPacket::new(&mut icmp_buffer)
            .expect("创建ICMP包失败");
        
        icmp.set_icmp_type(IcmpTypes::EchoRequest);
        icmp.set_icmp_code(IcmpCodes::NoCode);
        
        // 设置标识符和序列号
        let mut echo = MutableEchoRequestPacket::new(icmp.payload_mut())
            .expect("创建EchoRequest失败");
        
        echo.set_identifier(1234);  // 进程ID
        echo.set_sequence_number(sequence);
        echo.set_payload(&icmp_payload);
        
        // 计算校验和
        let checksum = pnet_packet::icmp::checksum(&icmp.to_immutable());
        icmp.set_checksum(checksum);
    }
    
    // 构建IPv4包
    let ip_total_len = 20 + icmp_total_len;
    let mut ip_buffer = vec![0u8; ip_total_len];
    
    {
        let mut ipv4 = MutableIpv4Packet::new(&mut ip_buffer)
            .expect("创建IPv4包失败");
        
        ipv4.set_version(4);
        ipv4.set_header_length(5);
        ipv4.set_total_length(ip_total_len as u16);
        ipv4.set_ttl(64);
        ipv4.set_next_level_protocol(IpNextHeaderProtocols::Icmp);
        ipv4.set_source(src_ip);
        ipv4.set_destination(dst_ip);
        
        let checksum = pnet_packet::ipv4::checksum(&ipv4.to_immutable());
        ipv4.set_checksum(checksum);
        
        ipv4.set_payload(&icmp_buffer);
    }
    
    // 构建以太网帧
    let ether_total_len = 14 + ip_total_len;
    let mut ether_buffer = vec![0u8; ether_total_len];
    
    {
        let mut ethernet = MutableEthernetPacket::new(&mut ether_buffer)
            .expect("创建以太网包失败");
        
        ethernet.set_source(src_mac);
        ethernet.set_destination(dst_mac);
        ethernet.set_ethertype(EtherTypes::Ipv4);
        ethernet.set_payload(&ip_buffer);
    }
    
    ether_buffer
}

struct PingStats {
    success: usize,
    failed: usize,
    total_time: Duration,
}

impl PingStats {
    fn new() -> Self {
        Self {
            success: 0,
            failed: 0,
            total_time: Duration::default(),
        }
    }
    
    fn print(&self) {
        let total = self.success + self.failed;
        let loss_rate = if total > 0 {
            (self.failed as f32 / total as f32) * 100.0
        } else {
            0.0
        };
        
        let avg_time = if self.success > 0 {
            self.total_time.as_millis() as f32 / self.success as f32
        } else {
            0.0
        };
        
        println!("\n=== Ping统计 ===");
        println!("发送: {}", total);
        println!("接收: {}", self.success);
        println!("丢失: {} ({:.1}% 丢失)", self.failed, loss_rate);
        println!("平均往返时间: {:.1}ms", avg_time);
    }
}
```

## 常见问题

### 1. 权限问题
```bash
# Linux 需要 root 权限或 CAP_NET_RAW 能力
sudo setcap cap_net_raw=eip target/debug/your_program

# 或直接以 root 运行
sudo ./your_program
```

### 2. 接口未找到
```rust
// 列出所有可用接口
for interface in pnet_datalink::interfaces() {
    println!("{}: {:?}", interface.name, interface.mac);
    for ip in &interface.ips {
        println!("  IP: {}", ip);
    }
}
```

### 3. 性能优化建议
```rust
// 1. 使用批量发送
let mut batch = Vec::with_capacity(100);
for _ in 0..100 {
    batch.push(build_packet());
}
tx.send_to_batch(&batch)?;

// 2. 调整缓冲区大小
let config = Config {
    write_buffer_size: 65536,
    read_buffer_size: 65536,
    ..Default::default()
};

// 3. 使用多线程处理
let pool = ThreadPool::new(num_cpus::get());

// 4. 避免内存分配
let mut buffer = [0u8; 1500];  // MTU大小
```

### 4. 跨平台注意事项
```rust
#[cfg(target_os = "linux")]
fn linux_specific_feature() {
    // Linux特定功能
}

#[cfg(target_os = "windows")]
fn windows_specific_feature() {
    // Windows特定功能
}

#[cfg(target_os = "macos")]
fn macos_specific_feature() {
    // macOS特定功能
}
```

### 5. 错误处理最佳实践
```rust
use thiserror::Error;

#[derive(Error, Debug)]
pub enum NetworkError {
    #[error("接口错误: {0}")]
    InterfaceError(String),
    
    #[error("权限不足")]
    PermissionDenied,
    
    #[error("数据包构造错误: {0}")]
    PacketBuildError(String),
    
    #[error("发送失败: {0}")]
    SendError(String),
    
    #[error("超时")]
    Timeout,
}

impl From<std::io::Error> for NetworkError {
    fn from(err: std::io::Error) -> Self {
        NetworkError::InterfaceError(err.to_string())
    }
}


```

## 总结

pnet 是一个功能强大的 Rust 网络编程库，特别适合需要底层网络访问的应用场景。通过合理使用其提供的模块和功能，可以构建高性能的网络工具和应用。在使用时，请注意平台差异和权限要求，并遵循 Rust 的安全编程实践。

![](assets/bfd02db0-76eb-4812-864f-24b4e00b4d43.png)
