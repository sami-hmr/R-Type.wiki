Welcome to the R-Type wiki!

# Architecture Réseau UDP pour le Moteur de Jeu

## Vue d'ensemble

Ce document explique l'architecture réseau UDP pour un moteur de jeu C++ capable de gérer des jeux type R-Type (shoot'em up multijoueur).

---

## UDP vs TCP, lequel choisir ?

### Le dilemme du réseau en jeu vidéo

Les jeux en temps réel ont deux besoins contradictoires :

1. **Fiabilité** : Certaines informations sont critiques et ne peuvent pas être perdues
2. **Vitesse** : D'autres informations doivent arriver le plus vite possible, même au prix de pertes occasionnelles

Aucun protocole seul ne peut satisfaire ces deux besoins simultanément.
Cependant, R-type étant un jeu dont les données périment rapidement (position, bonus, ...), nous avons opté pour la vitesse.

Afin d'expliquer pleinement notre choix, voici plus d'informations:

### Inconvénients du TCP

- **Latence variable** : Si un paquet est perdu, TCP attend la retransmission (head-of-line blocking)
- **Overhead** : Headers plus lourds, mécanismes d'ACK
- Pas adapté pour les données qui deviennent obsolètes rapidement

---

### Qu'est-ce que l'UDP ?

**User Datagram Protocol** Un protocole sans connexion qui offre :
- Envoi rapide sans confirmation
- Pas de garantie de livraison
- Pas de garantie d'ordre
- Headers minimalistes

### Pourquoi l'UDP ?

**Exemple concret (R-Type) :**

Le vaisseau du joueur envoie sa position 30 fois par seconde.

Si 1 paquet sur 30 se perd :
- ✅ Ce n'est pas grave, le suivant arrive 33ms après
- ✅ Le client peut interpoler la position manquante
- ✅ La position d'il y a 33ms est de toute façon obsolète

Attendre une retransmission TCP serait **pire** car la position reconstruite serait déjà périmée.

### Techniques de compensation UDP

Pour gérer les pertes de paquets UDP :

1. **Client-side prediction** : Le client prédit son propre mouvement
2. **Interpolation** : Lissage entre les positions reçues
3. **Redundancy** : Envoyer les infos critiques plusieurs fois (ex: 3 frames consécutives)
4. **Sequence numbers** : Détecter les paquets perdus ou en désordre

---

## Protocole Binaire vs Textuel

### Pourquoi un protocole binaire ?

Pour un moteur de jeu comme R-Type, un protocole binaire est **fortement recommandé**.

#### Comparaison Textuel (JSON/XML) vs Binaire

**Exemple : Position du joueur**

```json
// Textuel (JSON) - 59 bytes
{"type":"pos","id":42,"x":125.5,"y":340.2,"r":1.57}
```

```cpp
// Binaire - 17 bytes - exemple en CPP
struct PlayerPos {
    uint8_t  type;    // 1 byte : type de message
    uint32_t id;      // 4 bytes : ID joueur
    float    x;       // 4 bytes
    float    y;       // 4 bytes
    float    r;       // 4 bytes (rotation)
};
```

#### Avantages du protocole binaire

1. **Bande passante réduite**
   - Critique quand on envoie 30-60 updates/sec par joueur
   - Pour 10 joueurs : économie de ~4 KB/sec par joueur

2. **Parsing ultra-rapide**
   - Pas de parsing de texte
   - Simple `memcpy` ou cast de structure
   - Pas d'allocation mémoire dynamique

3. **Latence minimale**
   - Moins de données = transmission plus rapide
   - Parsing instantané = traitement plus rapide

4. **Prédictibilité**
   - Taille fixe des messages = buffer management simple
   - Performance constante, pas de surprises

#### Inconvénients du protocole binaire

- ❌ Moins lisible pour le debugging (mais on utilise des outils comme Wireshark)
- ❌ Nécessite une documentation stricte du protocole
- ❌ Problèmes d'endianness (big-endian vs little-endian) sur différentes architectures
- ❌ Versioning plus complexe

#### Solutions aux inconvénients

```cpp
// 1. Logger en hexadécimal pour debug
void LogPacket(const uint8_t* data, size_t len) {
    for(size_t i = 0; i < len; ++i)
        printf("%02X ", data[i]);
}

// 2. Gérer l'endianness
uint32_t htonl_custom(uint32_t hostlong);
uint32_t ntohl_custom(uint32_t netlong);

// 3. Versioning dans le header
struct PacketHeader {
    uint8_t protocol_version;  // Permet d'évoluer
    uint8_t message_type;
    uint16_t payload_size;
};
```

---

## Architecture

### Structure des paquets

```cpp
// Header commun
struct PacketHeader {
    uint8_t  protocol_version;  // 1 byte
    uint8_t  message_type;      // 1 byte
    uint16_t payload_size;      // 2 bytes
    uint32_t sequence_number;   // 4 bytes (important pour UDP)
};

// Exemple de message : Position
struct PlayerPositionMessage {
    PacketHeader header;
    uint32_t player_id;
    float    x, y;
    float    velocity_x, velocity_y;
    float    rotation;
    uint16_t animation_state;
};
```

### Gestion des deux sockets

```cpp
class NetworkManager {
private:
    int udp_socket;
    
public:
    // Envoyer des données temps réel
    void SendUnreliable(const void* data, size_t len) {
        sendto(udp_socket, data, len, 0, &server_addr, sizeof(server_addr));
    }
    
    // Boucle de réception
    void ReceiveUDP();  // Thread
};
```

---

## Exemple pratique : R-Type

### Scénario de jeu

1. **Connexion du joueur**
   - Authentification
   - Réception de l'état initial du monde

2. **Gameplay** (Mixte)
   - **UDP** : Position du vaisseau envoyée 30 fois/sec
   - **UDP** : Tir de balles simples
   - **TCP** : Collecte de power-up laser
   - **TCP** : Destruction d'un boss (gain de points)
   - **UDP** : Animation de l'explosion

3. **Mort du joueur**
   - Notification de mort
   - Mise à jour du score final
   - Préparation du respawn

### Timeline réseau typique

```
T=0ms    : [UDP] Position joueur 1 (x:100, y:200)
T=16ms   : [UDP] Position joueur 1 (x:105, y:200)
T=33ms   : [UDP] Position joueur 1 (x:110, y:200)
T=42ms   : [UDP] Joueur 1 collecte power-up ID:5
T=50ms   : [UDP] Position joueur 1 (x:115, y:200)
T=67ms   : [UDP] Position joueur 1 (x:120, y:200)
T=100ms  : [UDP] Boss détruit, +1000 points
```

---

## Conclusion

### Protocole UDP : meilleur pour des jeux dont les informations deviennent rapidement obsolètes.

### Protocole binaire : meilleur pour les jeux en temps réel

- ✅ Performance maximale
- ✅ Bande passante minimale
- ✅ Latence réduite
- ✅ Prédictibilité

L'overhead du parsing JSON/XML est inacceptable pour un jeu à 60 FPS envoyant des dizaines de messages par seconde.
