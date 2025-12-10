# 📋 **RÉCAPITULATIF FINAL : VirtualBox → MicroStack → OpenStack**

---

## **Vue d'ensemble du projet**

Ce projet guide complet explique comment mettre en place une infrastructure cloud locale en utilisant :
- **VirtualBox** : hyperviseur de virtualisation
- **MicroStack** : distribution OpenStack allégée
- **OpenStack** : plateforme cloud open-source

---

## **ÉTAPE 1️⃣ : Installer et configurer VirtualBox**

![Image 1](1.jpeg)

### Objectif
Créer une machine virtuelle Ubuntu 22.04 LTS qui servira de fondation pour exécuter MicroStack.

### Étapes détaillées

1. **Installation de VirtualBox sur Arch Linux**
   ```bash
   sudo pacman -S virtualbox virtualbox-host-modules-arch linux-headers
   ```

2. **Création d'une VM Ubuntu avec les configurations nécessaires**
   - RAM : 8 Go (minimum recommandé pour OpenStack)
   - CPU : 4 cœurs
   - Disque dur : ≥ 50 Go
   - Clipboard bidirectionnel activé
   - Drag'n'Drop bidirectionnel activé

   ```bash
   VBoxManage modifyvm "ubuntu22" --memory 8192 --cpus 4
   VBoxManage modifyvm "ubuntu22" --clipboard-mode bidirectional
   VBoxManage modifyvm "ubuntu22" --draganddrop bidirectional
   ```

3. **Installation des Guest Additions** (essentiel pour la stabilité)
   ```bash
   sudo apt update
   sudo apt install build-essential dkms linux-headers-$(uname -r) -y
   cd /tmp
   wget https://download.virtualbox.org/virtualbox/7.0.14/VBoxGuestAdditions_7.0.14.iso
   sudo mkdir -p /mnt/vbox
   sudo mount -o loop VBoxGuestAdditions_7.0.14.iso /mnt/vbox
   cd /mnt/vbox
   sudo ./VBoxLinuxAdditions.run
   sudo reboot
   ```

### Résultat
Une VM Ubuntu 22.04 correctement configurée, prête à recevoir MicroStack.

---

## **ÉTAPE 2️⃣ : Installer MicroStack**

![Image 2](2.jpeg)

### Objectif
Mettre en place MicroStack, une distribution OpenStack optimisée qui installe et configure automatiquement tous les services cloud.

### Étapes détaillées

1. **Installation via Snap**
   ```bash
   sudo snap install microstack --beta
   ```

2. **Vérification de l'installation**
   ```bash
   snap list microstack
   ```

3. **Initialisation du nœud contrôleur**
   ```bash
   sudo microstack init --auto --control
   ```

   Cette commande :
   - Configure automatiquement tous les services OpenStack
   - Installe Keystone (authentification)
   - Installe Nova (gestion des instances)
   - Installe Glance (stockage des images)
   - Installe Neutron (gestion des réseaux)
   - Installe Cinder (stockage en blocs)
   - Génère un mot de passe administrateur automatique

### Services installés
MicroStack package une version complète d'OpenStack incluant tous les composants essentiels.

---

## **ÉTAPE 3️⃣ : Vérifier que MicroStack fonctionne**

![Image 3](3.jpeg)

### Objectif
Valider que tous les services sont correctement opérationnels.

### Étapes détaillées

1. **Lister les services MicroStack**
   ```bash
   sudo snap services microstack
   ```
   Affiche l'état de tous les services (running, stopped, etc.)

2. **Tester avec une VM de test**
   ```bash
   microstack launch cirros --name test
   microstack list
   ```

   Cette commande :
   - Lance une petite VM CirrOS (image légère pour les tests)
   - Vérifie que Nova fonctionne correctement
   - Confirme que le réseau est opérationnel

### Indicateurs de succès
- Tous les services sont en état "running"
- La VM CirrOS se lance et s'affiche dans la liste

---

## **ÉTAPE 4️⃣ : Installer le client OpenStack**

![Image 4](4.jpeg)

### Objectif
Installer l'outil CLI pour interagir avec OpenStack directement depuis le terminal.

### Étapes détaillées

1. **Installation du client**
   ```bash
   sudo apt install python3-openstackclient
   ```

2. **Test de la connexion**
   ```bash
   sudo microstack.openstack token issue
   ```

3. **Configuration pour une utilisation sans sudo** (optionnel mais recommandé)
   ```bash
   export OS_USERNAME=admin
   export OS_PASSWORD=<mot-de-passe-keystone>
   export OS_AUTH_URL=http://127.0.0.1:5000/v3
   export OS_PROJECT_NAME=admin
   export OS_USER_DOMAIN_NAME=Default
   export OS_PROJECT_DOMAIN_NAME=Default
   export OS_IDENTITY_API_VERSION=3
   export OS_IMAGE_API_VERSION=2
   ```

   Ajouter ces lignes dans votre `~/.bashrc` pour les rendre permanentes.

### Résultat
Accès complet à OpenStack via la ligne de commande.

---

## **ÉTAPE 5️⃣ : Commandes utiles OpenStack**

![Image 5](5.jpeg)

### Objectif
Maîtriser les commandes essentielles pour gérer votre infrastructure cloud.

### Commandes principales

1. **Lister les images disponibles**
   ```bash
   openstack image list
   ```

2. **Lister les flavors** (tailles/configurations de VM)
   ```bash
   openstack flavor list
   ```

3. **Lister les réseaux**
   ```bash
   openstack network list
   ```

4. **Lister les instances (VMs)**
   ```bash
   openstack server list
   ```

5. **Créer une nouvelle VM**
   ```bash
   openstack server create \
     --flavor <FLAVOR-NAME> \
     --image <IMAGE-NAME> \
     --nic net-id=<NETWORK-ID> \
     <VM-NAME>
   ```

### Cas d'usage
Ces commandes permettent de :
- Gérer le cycle de vie des VMs
- Configurer les ressources
- Automatiser les déploiements via scripts

---

## **ÉTAPE 6️⃣ : Accès web - Horizon Dashboard**

![Image 6](6.jpeg)

### Objectif
Accéder à l'interface graphique web d'OpenStack pour une gestion plus conviviale.

### Étapes d'accès

1. **URL d'accès**
   ```
   https://<IP-de-la-VM>/auth/login/
   ```

2. **Identifiants**
   - Utilisateur : `admin`
   - Mot de passe : celui généré par MicroStack

3. **Fonctionnalités disponibles**
   - Gestion des instances
   - Gestion des images
   - Gestion des réseaux
   - Gestion des volumes
   - Monitoring et logs
   - Gestion des utilisateurs et projets

### Avantages
- Interface intuitive sans besoin de connaître la CLI
- Visualisation graphique des ressources
- Configuration simplifiée des objets cloud

---

## **ÉTAPE 7️⃣ : Architecture complète du système**

![Image 7](7.jpeg)

### Architecture générale

```
┌─────────────────────────────────────────────┐
│  Hôte physique (Arch Linux)                  │
│                                              │
│  ┌──────────────────────────────────────┐   │
│  │  VirtualBox (Hyperviseur)            │   │
│  │                                      │   │
│  │  ┌────────────────────────────────┐ │   │
│  │  │  VM Ubuntu 22.04               │ │   │
│  │  │                                │ │   │
│  │  │  ┌──────────────────────────┐ │ │   │
│  │  │  │  MicroStack (OpenStack)  │ │ │   │
│  │  │  │                          │ │ │   │
│  │  │  │  ├─ Keystone (Auth)      │ │ │   │
│  │  │  │  ├─ Nova (Compute)       │ │ │   │
│  │  │  │  ├─ Glance (Images)      │ │ │   │
│  │  │  │  ├─ Neutron (Réseau)     │ │ │   │
│  │  │  │  └─ Cinder (Stockage)    │ │ │   │
│  │  │  │                          │ │ │   │
│  │  │  │  ┌────────────────────┐ │ │ │   │
│  │  │  │  │ VMs locales        │ │ │ │   │
│  │  │  │  │ (CirrOS, etc.)     │ │ │ │   │
│  │  │  │  └────────────────────┘ │ │ │   │
│  │  │  └──────────────────────────┘ │ │   │
│  │  │                                │ │   │
│  │  │  Outils CLI :                  │ │   │
│  │  │  - python3-openstackclient     │ │   │
│  │  │  - openstack command           │ │   │
│  │  └────────────────────────────────┘ │   │
│  └──────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
```

### Flux de communication
1. Utilisateur → CLI/Horizon
2. CLI/Horizon → API OpenStack (Keystone)
3. Keystone → Services (Nova, Glance, Neutron, Cinder)
4. Services → VMs

---

## **ÉTAPE 8️⃣ : Résumé et prochaines étapes**

![Image 8](8.jpeg)

### ✅ Ce qui a été réalisé

| Composant | Status | Fonction |
|-----------|--------|----------|
| VirtualBox | ✅ Installé | Virtualisation des machines |
| VM Ubuntu | ✅ Configurée | Base pour OpenStack |
| MicroStack | ✅ Initialisé | Distribution OpenStack |
| Services OpenStack | ✅ Actifs | Gestion cloud complète |
| Client CLI | ✅ Installé | Ligne de commande |
| Horizon | ✅ Disponible | Interface web |

### 🚀 Prochaines étapes recommandées

1. **Créer des images personnalisées**
   - Télécharger des images Linux (Ubuntu, CentOS, etc.)
   - Les importer dans Glance

2. **Configurer les réseaux**
   - Créer des réseaux virtuels
   - Configurer les sous-réseaux
   - Mettre en place la sécurité (security groups)

3. **Déployer des applications**
   - Créer des VMs à partir des images
   - Configurer les volumes persistants
   - Mettre en place la haute disponibilité

4. **Monitoring et optimisation**
   - Surveiller l'utilisation des ressources
   - Optimiser les allocations
   - Mettre en place les alertes

5. **Intégration avancée**
   - Configurer les services supplémentaires (Heat, Orchestration)
   - Mettre en place l'autoscaling
   - Intégrer avec des outils externes (Ansible, Terraform)

---

## **📊 Tableau récapitulatif des composants**

| Composant | Type | Rôle | Accès |
|-----------|------|------|-------|
| **VirtualBox** | Hyperviseur | Virtualiser machines | Ligne de commande |
| **Ubuntu 22.04** | OS Hôte | Exécuter MicroStack | Terminal SSH |
| **MicroStack** | Plateforme | Orchestrer cloud | Snap services |
| **Keystone** | Service Auth | Authentifier utilisateurs | API REST |
| **Nova** | Service Compute | Gérer instances | CLI/API |
| **Glance** | Service Images | Stocker images | CLI/API |
| **Neutron** | Service Réseau | Gérer réseaux | CLI/API |
| **Cinder** | Service Stockage | Gérer volumes | CLI/API |
| **Horizon** | Tableau de bord | Interface graphique | Navigateur web |

---

## **🔑 Points clés à retenir**

1. **MicroStack simplifie OpenStack** : Une installation en une commande au lieu de configurer manuellement chaque service

2. **Ressources minimales requises** :
   - RAM : 8 Go minimum
   - CPU : 4 cœurs
   - Disque : 50 Go minimum

3. **VirtualBox + MicroStack = Cloud local gratuit** : Idéal pour apprendre, tester et développer

4. **CLI et Web coexistent** : Choisissez selon vos préférences

5. **Extensibilité** : Vous pouvez ajouter plus de services OpenStack selon vos besoins

---

**✨ Vous disposez maintenant d'une infrastructure cloud locale complète et fonctionnelle !**

