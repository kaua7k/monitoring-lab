# 📊 monitoring-lab

Stack completa de monitoramento NOC com **Zabbix 6.4 + Grafana + Prometheus** rodando em Docker. Sobe o ambiente completo em um único comando — ideal para labs, estudos e demonstrações de infraestrutura.

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Zabbix](https://img.shields.io/badge/Zabbix-6.4-CC0000?style=flat)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)

---

## 🏗️ Arquitetura

```
┌─────────────────────────────────────────────────┐
│                  172.20.0.0/24                  │
│                                                 │
│  ┌──────────────┐    ┌──────────────────────┐   │
│  │   Zabbix     │    │      Prometheus      │   │
│  │  Server      │    │    + Node Exporter   │   │
│  │  :10051      │    │    :9090 / :9100     │   │
│  └──────┬───────┘    └──────────┬───────────┘   │
│         │                       │               │
│  ┌──────┴───────┐    ┌──────────┴───────────┐   │
│  │  Zabbix Web  │    │        Grafana        │   │
│  │    :8080     │    │         :3000         │   │
│  └──────────────┘    └───────────────────────┘   │
│                                                 │
│  ┌──────────────┐    ┌──────────────────────┐   │
│  │  Zabbix DB   │    │    Zabbix Agent2     │   │
│  │  MySQL 8.0   │    │  (monitora o host)   │   │
│  └──────────────┘    └──────────────────────┘   │
└─────────────────────────────────────────────────┘
```

---

## ⚡ Quick Start

### Pré-requisitos

- Docker ≥ 24.x
- Docker Compose ≥ 2.x
- 4 GB RAM disponível

### 1. Clone e configure

```bash
git clone https://github.com/kaua7k/monitoring-lab.git
cd monitoring-lab

# Configure as senhas
cp .env.example .env
nano .env
```

### 2. Suba o stack

```bash
docker compose up -d
```

Aguarde ~60 segundos para o banco inicializar. Acompanhe:

```bash
docker compose logs -f zabbix-server
```

### 3. Acesse os serviços

| Serviço | URL | Login padrão |
|---------|-----|--------------|
| Zabbix Web | http://localhost:8080 | Admin / zabbix |
| Grafana | http://localhost:3000 | admin / admin123 |
| Prometheus | http://localhost:9090 | — |
| Node Exporter | http://localhost:9100/metrics | — |

---

## 🔧 Configuração pós-instalação

### Zabbix — Adicionar host para monitorar

1. Acesse **Configuration → Hosts → Create Host**
2. Preencha: hostname, IP do agente, porta 10050
3. Associe o template **Linux by Zabbix Agent**
4. Clique em **Add**

### Grafana — Conectar ao Prometheus

1. Vá em **Configuration → Data Sources → Add**
2. Selecione **Prometheus**
3. URL: `http://prometheus:9090`
4. Clique **Save & Test**

### Grafana — Dashboard Node Exporter

1. **+ → Import Dashboard**
2. ID: `1860` (Node Exporter Full — oficial)
3. Selecione a datasource Prometheus
4. **Import**

---

## ☁️ Deploy em Cloud

### GCP — VM com Docker

```bash
# Instalar Docker na VM
gcloud compute ssh VM_NAME --command \
  "curl -fsSL https://get.docker.com | sh && sudo usermod -aG docker $USER"

# Copiar os arquivos
gcloud compute scp --recurse monitoring-lab/ VM_NAME:~/monitoring-lab

# Subir o stack
gcloud compute ssh VM_NAME --command "cd ~/monitoring-lab && docker compose up -d"

# Abrir portas no firewall GCP
gcloud compute firewall-rules create monitoring-lab \
  --allow tcp:8080,tcp:3000,tcp:9090 \
  --source-ranges 0.0.0.0/0 \
  --description "Monitoring Lab"
```

### AWS — EC2

```bash
# Security Group: libere as portas 8080, 3000, 9090 para seu IP
# Conecte via SSM ou SSH e execute os mesmos comandos acima
```

---

## 🛑 Parar / Remover

```bash
docker compose down          # Para os containers
docker compose down -v       # Para e remove volumes (dados)
```

---

## 📁 Estrutura

```
monitoring-lab/
├── docker-compose.yml
├── .env.example
├── prometheus/
│   └── prometheus.yml
├── grafana/
│   └── provisioning/
└── zabbix/
    ├── alertscripts/
    └── externalscripts/
```

---

## 🔗 Conecte-se

[![LinkedIn](https://img.shields.io/badge/LinkedIn-kaua7k-blue?logo=linkedin)](https://linkedin.com/in/kaua7k)
[![GitHub](https://img.shields.io/badge/GitHub-kaua7k-black?logo=github)](https://github.com/kaua7k)
