# Projeto Go - Resolvedor de Hosts

Este projeto em **Go** permite consultar **servidores DNS** e **endereços IP** de um determinado host.  

## 🚀 Pré-requisitos

- Ter o [Go](https://go.dev/dl/) instalado (versão **1.20** ou superior recomendada).  
- Verifique a instalação executando:  

```bash
go version
```


## 📦 Como rodar o projeto

```bash
git clone https://github.com/FellipeCavalcante/buscar-ips-e-servidores-go.git

cd buscar-ips-e-servidores
```

## ▶️ Executando direto com go run

### Para listar servidores de um host:

```bash
go run ./main.go servidores --host example.com
```

### Para listar IPs de um host:

```bash
go run ./main.go ip --host example.com
```

