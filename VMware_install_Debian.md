# VMware Workstation Pro 17.6.2 no Debian

Guia prático para instalação do **VMware Workstation Pro 17.6.2** em sistemas **Debian-based** (testado no Debian 12), utilizando o instalador oficial `.bundle`.

---

## 📌 Requisitos

- Debian 12 (ou compatível)
- Kernel Linux atualizado
- Acesso root ou sudo
- Secure Boot desativado (recomendado)

---

## 📦 Dependências necessárias

```bash
sudo apt update
sudo apt install -y build-essential linux-headers-$(uname -r) dkms
```

Verifique os headers:

```bash
ls /lib/modules/$(uname -r)/build
```

---

## 🚀 Instalação

### 1️⃣ Tornar o instalador executável

```bash
chmod +x VMware-Workstation-Full-17.6.2-24409262.x86_64.bundle
```

### 2️⃣ Executar o instalador

```bash
sudo ./VMware-Workstation-Full-17.6.2-24409262.x86_64.bundle
```

---

## ⚙️ Módulos do kernel

- vmmon
- vmnet

---

## 🛠️ Correção de erros (Debian 12)

```bash
git clone https://github.com/mkubecek/vmware-host-modules.git
cd vmware-host-modules
git checkout workstation-17.6.2
make
sudo make install
```

```bash
sudo systemctl restart vmware
```

---

## 🔍 Verificação

```bash
lsmod | grep vm
```

---

## 🧹 Desinstalação

```bash
sudo vmware-installer -u vmware-workstation
```

---

## 📄 Licença

Gratuito para uso pessoal. Uso comercial requer licença.
