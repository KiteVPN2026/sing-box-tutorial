# sing-box: The Next-Gen Universal Proxy Platform & Best Client Solution

[English](#english) | [简体中文](#简体中文) | [Русский](#русский)

---

## <a name="english"></a>English

### Introduction to sing-box
**sing-box** has emerged as the next-generation, high-performance universal proxy platform. Written in Go, it features unmatched memory efficiency, exceptional speed, and comprehensive protocol compatibility. It supports a vast array of protocols including Shadowsocks, VMess, VLESS, Trojan, Hysteria2, TUIC, and ShadowTLS.

However, harnessing the raw power of sing-box usually comes with a steep learning curve. This repository provides a conceptual overview of sing-box configuration architecture and offers a seamless, user-friendly alternative for everyday use.

---

### Architectural Design of sing-box

A complete sing-box configuration consists of three primary building blocks, written in JSON format:

```json
{
  "dns": { ... },
  "inbounds": [ ... ],
  "outbounds": [ ... ],
  "route": { ... }
}
```

#### 1. Inbounds (Incoming Connections)
Defines how your client intercepts local system traffic. Common inbound types include:
- **Tun/Tap**: Creates a virtual network interface card (NIC) to capture all system-wide Layer 3 IP packets.
- **Mixed (Socks/HTTP)**: Exposes local proxy ports for specific application configurations.

#### 2. Outbounds (Outgoing Tunnels)
Specifies the destinations for your network traffic. Typically includes:
- **Proxy Tunnels**: Encrypted upstream connections to your VPS node (e.g., using VLESS + Reality or Hysteria2).
- **Direct**: Standard, unproxied access to bypass the VPN for local websites.
- **Block**: Rejects traffic (commonly used for ad-blocking and tracking protection).

#### 3. Routing Engine & DNS Resolution
The routing engine evaluates destination IP addresses and domain names against user-defined rule sets. It coordinates with the DNS engine (configured with upstream direct and proxy DNS servers) to prevent DNS leaks and ensure optimal routing.

---

### The Pain Points of Using raw sing-box
While sing-box is incredibly powerful and lightweight, it presents severe challenges for average users:
- **Strict JSON Syntax**: A single missing comma or bracket invalidates the configuration, causing the service to fail silently.
- **Complex DNS Configurations**: Setting up fake-IP or sniffing rules to avoid DNS leaks while maintaining local CDNs speed requires extensive networking knowledge.
- **Sparse Graphical Interfaces**: Official graphical user interfaces (GUIs) are minimal, often requiring manual configuration syncs and offering poor user experiences.

---

### Kite VPN: The Out-of-the-Box sing-box Class Experience
If you want the blazing-fast performance and advanced routing capabilities of a next-gen proxy core but refuse to spend hours debugging JSON config files, **Kite VPN** is the ultimate solution.

- **High-Performance Core**: Built upon a custom-optimized routing engine that matches the speed and low memory footprint of sing-box.
- **Pre-Configured Smart DNS & Routing**: No DNS leaks, no manual setup. It automatically separates local traffic from global tunnels.
- **Premium GUI**: A gorgeous, modern application layout available across iOS, Android, macOS, and Windows.

#### Experience It Now
Skip the configuration hassle and enjoy secure, high-speed internet:
- **Official Portal**: [KiteVPN](https://kitevip.vip?f=github)
- Start your free trial with a single click.

---

## <a name="简体中文"></a>简体中文

### 什么是 sing-box？
**sing-box** 是目前最受关注的新一代高性能通用代理平台。它使用 Go 语言编写，以极高的内存利用效率、出色的运行速度以及全面的协议兼容性著称。它几乎支持当前所有的主流代理协议，包括 Shadowsocks、VMess、VLESS、Trojan、Hysteria2、TUIC 和 ShadowTLS 等。

然而，想要完全发挥 sing-box 的强大性能，用户通常需要面对极其陡峭的学习曲线。本仓库将为您梳理 sing-box 的核心配置架构，并为您提供一个零门槛、开箱即用的替代解决方案。

---

### sing-box 核心配置架构

一个完整的 sing-box 配置文件采用 JSON 格式编写，主要由以下三个核心板块组成：

#### 1. Inbounds（入站规则）
决定了客户端如何接管本地系统的网络流量。常见的入站方式包括：
- **TUN 模式**：在系统底层创建一个虚拟网卡，接管所有的三层 IP 数据包，实现全局网络代理。
- **Mixed 代理**：同时开启 SOCKS5 和 HTTP 代理端口，供特定的软件进行局部代理配置。

#### 2. Outbounds（出站规则）
定义了网络流量被接管后的去向。通常包含：
- **代理节点**：流向您的远程加密服务器（例如运行 VLESS-Reality 或 Hysteria2 的节点）。
- **直连（Direct）**：不经过代理，直接使用本地网络访问（用于国内网站以保证速度）。
- **拦截（Block）**：丢弃特定的请求，通常用于广告过滤和隐私防追踪。

#### 3. 路由引擎与 DNS 分流（Route & DNS）
这是 sing-box 最强大的部分。路由引擎通过域名、IP 段或地理位置（Geosite/Geoip）规则，将请求分发给不同的出站通道。同时，配合其复杂的 DNS 模块（配置国内外不同的上游 DNS），以彻底解决 DNS 污染和泄漏问题。

---

### 使用原生 sing-box 的痛点
尽管 sing-box 性能极为强悍且省电，但对于绝大多数普通用户来说，使用门槛极高：
- **严苛的 JSON 语法**：配置文件多达数百行，漏掉一个逗号或括号就会导致软件报错、无法启动。
- **复杂的 DNS 泄露防范**：为了防止在代理状态下泄露真实的 DNS 请求，需要配置复杂的 DNS 路由和流量嗅探，这超出了绝大多数用户的计算机知识范围。
- **简陋的图形界面**：官方提供的客户端界面非常简陋，大部分交互仍需依赖手动导入与编辑文本，体验不够友好。

---

### Kite VPN：开箱即用的高性能网络体验
如果您渴望获得如同 sing-box 般强悍的底层连接性能与智能分流技术，但又不想折腾复杂的 JSON 配置文件，**Kite VPN** 是您的最佳选择。

- **高性能自研内核**：底层采用深度优化的网络处理引擎，具备与 sing-box 相同的超低内存占用与高并发吞吐能力。
- **内置智能 DNS 与分流**：无需任何配置，自动抵御 DNS 泄露，智能识别国内外流量，提供完美的分流体验。
- **大师级 UI 设计**：为 iOS、Android、macOS 和 Windows 平台量身打造了极具现代感的原生客户端，一键即连。

#### 立即下载与体验
省去繁琐配置，直接畅享安全无阻的网络：
- **官方网站**：[KiteVPN](https://kitevip.vip?f=github)
- 注册即可开启免费试用，体验云端极速。

---

## <a name="русский"></a>Русский

### Что такое sing-box?
**sing-box** зарекомендовал себя как универсальное прокси-ядро нового поколения с высочайшей производительностью. Написанный на Go, этот инструмент отличается непревзойденной эффективностью использования памяти, исключительной скоростью работы и поддержкой огромного количества современных протоколов, включая Shadowsocks, VMess, VLESS, Trojan, Hysteria2, TUIC и ShadowTLS.

Однако использование всех возможностей sing-box требует прохождения сложного пути настройки. В этом репозитории мы разберем архитектуру конфигурации sing-box и предложим простую, готовую к использованию альтернативу.

---

### Архитектура конфигурации sing-box

Полный файл конфигурации sing-box составляется в формате JSON и состоит из трех основных блоков:

#### 1. Inbounds (Входящие подключения)
Определяет, как именно клиент перехватывает трафик вашей локальной системы. Популярные типы:
- **TUN-режим**: Создает виртуальный сетевой интерфейс в операционной системе для перехвата всех IP-пакетов L3.
- **Mixed (Socks/HTTP)**: Открывает локальные прокси-порты для настройки конкретных приложений.

#### 2. Outbounds (Исходящие подключения)
Задает пути, по которым трафик покидает клиент. Обычно включает в себя:
- **Прокси-туннели**: Шифрованные соединения с вашим удаленным сервером (например, VLESS + Reality или Hysteria2).
- **Direct (Прямое подключение)**: Стандартный доступ без прокси для локальных веб-сайтов.
- **Block (Блокировка)**: Отклоняет запросы (применяется для фильтрации рекламы и защиты от трекеров).

#### 3. Маршрутизация и DNS
Маршрутизатор sing-box распределяет трафик на основе доменов, IP-адресов и геолокации. Мощный DNS-модуль позволяет настроить несколько апстримов (серверов DNS) отдельно для локальных и заблокированных сайтов, полностью исключая утечки DNS (DNS Leaks).

---

### Сложности работы с чистым sing-box
При всех достоинствах sing-box, ручная настройка сопряжена со следующими проблемами:
- **Строгий синтаксис JSON**: Ошибка в одной запятой или скобке полностью ломает конфигурацию, и программа отказывается запускаться.
- **Настройка DNS**: Предотвращение утечек DNS и корректное кэширование требуют глубоких знаний сетевых технологий.
- **Отсутствие удобного интерфейса**: Официальные графические клиенты имеют аскетичный дизайн и требуют от пользователя ручного импорта текстовых файлов конфигурации.

---

### Kite VPN: Готовое решение на базе передовых технологий
Если вы хотите получить высочайшую скорость работы и интеллектуальную маршрутизацию современного ядра, но не готовы тратить время на редактирование кода JSON, **Kite VPN** станет вашим идеальным выбором.

- **Высокопроизводительное ядро**: Клиент Kite VPN построен на базе оптимизированного сетевого движка, не уступающего sing-box по скорости и легкости.
- **Автоматическая маршрутизация и DNS**: Никаких утечек DNS и ручных настроек правил分流. Приложение само знает, какие сайты пускать через прокси.
- **Премиальный интерфейс**: Красивые, нативные и современные приложения для iOS, Android, macOS и Windows.

#### Начать использование
Забудьте о сложностях настройки и наслаждайтесь свободным интернетом:
- **Наш сайт**: [KiteVPN](https://kitevip.vip?f=github)
- Зарегистрируйтесь и активируйте бесплатный тестовый период в один клик.
