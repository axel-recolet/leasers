# 🦀 Leasers - Roadmap

## Phase 1 : Fondations (I/O & Binary)

- [ ] Configurer `Cargo.toml` avec Tokio et Deku
- [ ] Définir la structure `DhcpPacket` (RFC 2131)
- [ ] Tests unitaires de parsing (Binary -> Struct)
- [ ] Tests unitaires de sérialisation (Struct -> Binary)

## Phase 2 : Logique Métier (Lease Management)

- [ ] Créer le `LeaseManager`
- [ ] Algorithme d'allocation d'IP
- [ ] Persistance JSON (Serde)
- [ ] Gestion de l'expiration des baux (Garbage Collection)

## Phase 3 : Networking (UDP Server)

- [ ] Boucle UDP asynchrone sur le port 67
- [ ] Gestion du Broadcast
- [ ] Machine à états DORA (Discover -> Offer -> Request -> Ack)

## Phase 4 : Interface & Pilotage (User Friendly)

- [ ] Serveur HTTP Axum intégré
- [ ] Endpoint `GET /leases` pour monitoring
- [ ] Endpoint `POST /static` pour réservations
- [ ] CLI ou Dashboard minimal
