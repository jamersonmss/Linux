# 🐧 Linux do Zero — Infraestrutura como Código

Scripts Bash do curso **Linux do Zero** (DIO), que automatizam a configuração de servidores.

## 📂 Conteúdo

| Script | O que faz |
|---|---|
| [iac1.sh](iac1.sh) | Cria diretórios (`/publico`, `/adm`, `/ven`, `/sec`), grupos e usuários, e define donos e permissões de cada pasta |
| [script-iac2.sh](script-iac2.sh) | Atualiza o servidor, instala o Apache e publica um site estático em `/var/www/html` |

## ▶️ Como executar

> ⚠️ Os scripts alteram usuários, grupos e pacotes do sistema. Rode apenas em uma máquina virtual ou em um servidor de testes.

```bash
chmod +x iac1.sh
sudo ./iac1.sh
```

## 🛠️ Tecnologias

- Bash
- Ubuntu / Debian (`apt-get`)
- Apache
