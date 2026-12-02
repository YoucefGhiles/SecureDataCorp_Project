# Projet SecureDataCorp / MedicalDB

Architecture complète de sécurisation SI, base de données médicale, supervision et détection d'anomalies par IA.

## Téléchargement de la VM Ubuntu Server (.ova)
- **Lien de téléchargement (Google Drive) :** <https://drive.google.com/file/d/1nrFNmApIAeh8wncQyQd4NGAbeRuyyQ-p/view?usp=sharing>
- **Identifiants Ubuntu Server :** `ubuntu` / `ubuntu`
- **Adresse IP statique :** `192.168.10.10/24` (Réseau interne VirtualBox `lab-securite`)
- **Ports & Services actifs :**
  - API REST FastAPI & Swagger UI : `8000` (`http://192.168.10.10:8000/docs`)
  - Monitoring Grafana : `3000` (`http://192.168.10.10:3000`)
  - Workflows d'alerte n8n : `5678`
  - Tunnel VPN WireGuard : `51820/udp` (`10.8.0.1`)
  - Administration SSH : `22/tcp` (restreint au sous-réseau VPN `10.8.0.0/24`)
