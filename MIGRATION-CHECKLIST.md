# 📋 Migration Checklist

## ⏰ Before Mini PC arrives

### Week 1 (Now - 1 week waiting)
- [x] Scripts de instalación preparados ✅
- [x] Backup script creado ✅
- [x] Documentación completa ✅

### Day before arrival
- [ ] Descargar Ubuntu Server 24.04 LTS
- [ ] Preparar USB con imagen (8GB+ USB)
- [ ] Descargar Balena Etcher o Raspberry Pi Imager
- [ ] Verificar monitor/TV para conectar Mini PC

## 📦 Day 1: Receiving and Setup

### Morning
- [ ] Desempaquetar Mini PC
- [ ] Conectar HDMI, teclado, red
- [ ] Encender y verificar POST (sin errores)

### Install Ubuntu
- [ ] Flashear USB con Ubuntu Server
- [ ] Boot desde USB
- [ ] Seguir asistente de instalación
- [ ] Usuario: moncli / Contraseña: moncli123
- [ ] SSH enabled during install

### First boot
```bash
# Conectar por SSH
ssh moncli@192.168.x.x

# Actualizar
sudo apt update && sudo apt upgrade -y

# Clonar repo de migración
git clone https://github.com/marcoamu/migration.git
cd migration

# Ejecutar script
chmod +x setup-minipc.sh
./setup-minipc.sh
```

## 📅 Day 2: Configuration

### Restore from backup
- [ ] Copiar backup al Mini PC
- [ ] Ejecutar restore script
- [ ] Verificar archivos

### Services verification
- [ ] Backend 8000 responde
- [ ] Frontend 3000 carga
- [ ] MD to Word funciona
- [ ] PostgreSQL conecta

### OpenClaw
- [ ] Gateway accesible
- [ ] Login funciona
- [ ] Agentes cargados
- [ ] Memorias restauradas

### Crons
- [ ] CEGID ENTRAR (07:15)
- [ ] CEGID SALIR (15:40)
- [ ] TikTok Trends (08:00)
- [ ] Backup Docs (06:00)

## 🔄 Day 3: Testing

### Functionality tests
- [ ] Dashboard carga rápido
- [ ] Cegid automation trabaja
- [ ] TikTok scraper ejecuta
- [ ] MD to Word convierte
- [ ] Crons ejecutan

### Monitorization
- [ ] RAM usage estable
- [ ] CPU usage normal
- [ ] Temperaturas OK
- [ ] Sin errores en logs

## 🎉 Day 7: Go Live

### Final steps
- [ ] Apagar VPS antiguo (opcional, dejar encendido 1 semana más por seguridad)
- [ ] Configurar router/ firewall
- [ ] Actualizar DNS si needed
- [ ] Primera automatización Cegid desde nuevo servidor

### Cleanup
- [ ] Borrar archivos temporales
- [ ] Actualizar backups
- [ ] Documentar nueva IP

---

## 📞 Contact Info

- Monclair (Telegram): @Reynaldoag
- GitHub repos: marcoamu (user)
- VPS Actual: 212.227.107.120

Last updated: 2026-05-07
