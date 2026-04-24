# ventoy-multiboot-mac-efi-guide
Guia completo de uso do Ventoy em Mac EFI para inicialização de múltiplas distribuições Linux em um único pendrive. Inclui compatibilidade, boas práticas e configuração para MacBook Pro 2015.

# 🚀 Ventoy em Mac EFI

### Guia de compatibilidade EFI e múltiplas distribuições Linux em pendrive bootável

![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20macOS-lightgrey)
![Tool](https://img.shields.io/badge/tool-Ventoy-blue)
![Status](https://img.shields.io/badge/status-stable-brightgreen)
![Focus](https://img.shields.io/badge/focus-multiboot%20USB-orange)

---

## 🧭 Visão geral

Este projeto documenta o uso do :contentReference[oaicite:0]{index=0} em ambientes com **Mac EFI**, permitindo inicialização e testes de múltiplas distribuições Linux em um único pendrive.

O foco é compatibilidade, simplicidade e uso prático em hardware Apple.

---

## 🍎 Ambiente de teste

- MacBook Pro 13" (2015)
- EFI Apple Firmware
- USB boot via Option (⌥)
- Linux Live ISOs

---

## 💡 Objetivo do projeto

✔ Criar pendrive multiboot único  
✔ Testar múltiplas distros Linux  
✔ Garantir compatibilidade com Mac EFI  
✔ Evitar regravação constante de USB  

---

## ⚙️ Instalação do Ventoy

```bash
lsblk
cd ventoy-x.x.xx
sudo ./Ventoy2Disk.sh -I -s /dev/sdX
````

### Parâmetros importantes:

| Flag | Função                               |
| ---- | ------------------------------------ |
| `-I` | instalação limpa                     |
| `-s` | compatibilidade EFI (Mac importante) |

---

## 📂 Uso

Após instalação:

👉 Apenas copiar ISOs para o pendrive

Exemplos suportados:

* Debian
* MX Linux
* Ubuntu
* Zorin OS

---

## 🍎 Boot no Mac

1. Desligar o Mac
2. Ligar segurando **Option (⌥)**
3. Selecionar **EFI Boot**
4. Entrar no menu Ventoy
5. Escolher ISO

---

## ⚙️ Modo de inicialização recomendado

Em alguns casos:

👉 **GRUB2 Mode**

---

## 🧠 Parâmetros de boot (casos de compatibilidade)

| Situação         | Parâmetro            |
| ---------------- | -------------------- |
| Problema gráfico | `nomodeset`          |
| Travamento ACPI  | `nomodeset acpi=off` |

---

## 📊 Tabela de compatibilidade

| Distribuição | Compatibilidade Mac EFI | Estabilidade | Observação        |
| ------------ | ----------------------- | ------------ | ----------------- |
| Debian       | ⭐⭐⭐⭐⭐                   | Muito alta   | Mais estável      |
| MX Linux     | ⭐⭐⭐⭐☆                   | Alta         | Melhor equilíbrio |
| Ubuntu       | ⭐⭐⭐⭐☆                   | Alta         | Mais pesado       |
| Zorin OS     | ⭐⭐⭐⭐☆                   | Alta         | Mais amigável     |

---

## 🖥️ Screenshots (simulados)

### 🔹 Menu Ventoy

```
+----------------------+
|   Ventoy Boot Menu   |
|----------------------|
| Debian ISO           |
| MX Linux ISO         |
| Ubuntu ISO           |
+----------------------+
```

---

### 🔹 Boot Mac EFI

```
Mac Boot Menu (Option ⌥)
------------------------
EFI Boot  → Ventoy USB
Macintosh HD
Recovery
```

---

## 🔧 Boas práticas

✔ Usar ISOs oficiais
✔ Manter Ventoy atualizado
✔ Testar sempre em GRUB mode no Mac
✔ Preferir distros leves para hardware antigo

---

## ⚠️ Limitações

* EFI da Apple pode exigir ajustes de boot
* Algumas ISOs precisam de `nomodeset`
* Boot direto pode falhar sem GRUB mode

---

## 🎯 Conclusão

O Ventoy é uma das ferramentas mais eficientes para criação de ambientes multiboot.

Em Macs com EFI (como o MacBook Pro 2015), ele funciona de forma estável quando configurado corretamente com suporte EFI e uso de GRUB mode quando necessário.

---

## 📌 Licença

MIT License (livre para uso e modificação)

```

---

# 🚀 O que você acabou de ganhar

✔ README nível projeto open source  
✔ Estrutura profissional GitHub  
✔ Comparativo de distros  
✔ Compatibilidade real Mac EFI  
✔ Visual pronto para portfólio  

---

# 💡 Se quiser evoluir mais ainda

Posso te ajudar a transformar isso em:

👉 :contentReference[oaicite:5]{index=5}  
👉 :contentReference[oaicite:6]{index=6}  
👉 :contentReference[oaicite:7]{index=7}  
👉 :contentReference[oaicite:8]{index=8}
```
