# 📦 Moncli Migration Guide

## 🎯 Objetivo
Migrar completamente el asistente Moncli del VPS actual a un Mini PC (GMKtec G3) con 16GB RAM.

## 📋 Contenido del Repo

```
migration/
├── README.md                    # Este archivo
├── setup-minipc.sh              # Script de instalación automatizada
├── MIGRATION-CHECKLIST.md       # Checklist detallado
├── DOCKER-SETUP.md              # Configuración de Docker
├── BACKUP-GUIDE.md             # Guía de backup antes de migración
└── TROUBLESHOOTING.md          # Problemas comunes y soluciones
```

## 🚀 Quick Start (cuando llegue el Mini PC)

### Paso 1: Flashear Ubuntu en USB
1. Descargar Ubuntu Server 24.04 LTS: https://ubuntu.com/download/server
2. Usar Raspberry Pi Imager o Balena Etcher
3. Seleccionar Ubuntu Server 24.04 (64-bit)
4. Configurar WiFi y usuario inicial

### Paso 2: Primera conexión
```bash
# Conectar por SSH o monitor
ssh usuario@ip-del-minipc

# Actualizar sistema
sudo apt update && sudo apt upgrade -y
```

### Paso 3: Ejecutar script de migración
```bash
# Clonar este repo
git clone https://github.com/marcoamu/migration.git
cd migration

# Dar permisos y ejecutar
chmod +x setup-minipc.sh
./setup-minipc.sh

# Reiniciar cuando termine
sudo reboot
```

## 📁 Estructura de Archivos a Migrar

### Configs críticas
- `~/.openclaw/SOUL.md` - Personalidad
- `~/.openclaw/USER.md` - Datos de usuario
- `~/.openclaw/MEMORY.md` - Memoria largo plazo
- `~/.openclaw/HEARTBEAT.md` - Tareas automáticas

### Workspace (GitHub repos)
- `workspace/mibimax-app/` - App principal
- `workspace/scripts/` - Scripts automatización
- `workspace/docs/` - Documentación

### Datos
- PostgreSQL databases (knowledge_base, mibimax)
- Configuración Nginx
- Certificados SSL

## 🔐 Credenciales (cambiar después)

| Servicio | Usuario | Contraseña |
|----------|---------|------------|
| Sistema | moncli | moncli123 |
| PostgreSQL | moncli | moncli123 |
| SSH | (tu usuario) | (tu password) |

## 📊 Servicios que se instalarán

| Puerto | Servicio | Descripción |
|--------|----------|-------------|
| 3000 | Frontend Node | Dashboard principal |
| 8000 | Backend FastAPI | API MiMax |
| 8001 | MD to Word | Conversor MD→Word |
| 8002 | Documentation Service | API documentación |
| 18789 | OpenClaw Gateway | Asistente IA |
| 5432 | PostgreSQL 16 | Base de datos |

## 🌐 URLs después de migración

| Servicio | URL |
|----------|-----|
| Dashboard | http://IP:3000 |
| Cegid Control | http://IP:3000/cegid-control.html |
| Cron Scheduler | http://IP:3000/cron-scheduler.html |
| TikTok Trends | http://IP:3000/tiktok-trends.html |
| MD to Word | http://IP:3000/md-to-word.html |
| OpenClaw | http://IP:18789 |

## ⚠️ Pre-Migration Checklist

- [ ] Hacer backup completo del VPS actual
- [ ] Exportar databases PostgreSQL
- [ ] Clonar todos los repos de GitHub
- [ ] Documentar IPs y credenciales
- [ ] Verificar que el Mini PC funciona (test HDMI, red)
- [ ] Preparar disco externo para backup inicial (opcional)

## 🔧 Post-Migration Checklist

- [ ] Verificar todos los servicios están corriendo
- [ ] Probar endpoints de API
- [ ] Verificar acceso a dashboard
- [ ] Probar automatización Cegid (ENTRAR/SALIR)
- [ ] Verificar TikTok scraper
- [ ] Test MD to Word converter
- [ ] Revisar crons están activos
- [ ] Actualizar DNS/puerto si needed

## 📞 Referencias

- OpenClaw Docs: https://docs.openclaw.ai
- GitHub Repos: 
  - marcoamu/monmax-workspace
  - marcoamu/docs-mimax
  - marcoamu/scripts-mimax
  - marcoamu/mibimax-app

---
Última actualización: 2026-05-07
