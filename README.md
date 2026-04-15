# Microservices E-Commerce — Projet Programmation Distribuée

## Architecture

```
                    ┌─────────────────────────────┐
                    │   Ingress (nginx gateway)    │
                    │     ecommerce.local          │
                    └────────┬────────────┬────────┘
                             │            │
                    /products│            │/orders
                             ▼            ▼
               ┌─────────────────┐  ┌─────────────────┐
               │ product-service │  │  order-service  │
               │   (Node.js)     │◄─┤   (Node.js)     │
               │   port: 3001    │  │   port: 3002    │
               └────────┬────────┘  └────────┬────────┘
                        │                    │
               ┌────────▼────────┐  ┌────────▼────────┐
               │ PostgreSQL      │  │ PostgreSQL      │
               │ (productsdb)    │  │ (ordersdb)      │
               └─────────────────┘  └─────────────────┘
```

## Technologies

- **Node.js + Express** — REST microservices
- **PostgreSQL** — Base de données (une par service)
- **Docker** — Conteneurisation
- **Kubernetes** — Orchestration (minikube)
- **Nginx Ingress** — API Gateway
- **RBAC** — Sécurité Kubernetes

## Endpoints

### Product Service (`/products`)
| Méthode | Route | Description |
|---------|-------|-------------|
| GET | /products | Liste tous les produits |
| GET | /products/:id | Récupère un produit |
| POST | /products | Crée un produit |
| PUT | /products/:id | Met à jour un produit |
| DELETE | /products/:id | Supprime un produit |

### Order Service (`/orders`)
| Méthode | Route | Description |
|---------|-------|-------------|
| GET | /orders | Liste toutes les commandes |
| GET | /orders/:id | Récupère une commande |
| POST | /orders | Crée une commande (valide le produit) |
| DELETE | /orders/:id | Supprime une commande |

## Lancer en local (Docker Compose)

```bash
docker-compose up --build
```

Tester :
```bash
# Créer un produit
curl -X POST http://localhost:3001/products \
  -H "Content-Type: application/json" \
  -d '{"name": "Laptop", "price": 999.99, "stock": 10}'

# Créer une commande
curl -X POST http://localhost:3002/orders \
  -H "Content-Type: application/json" \
  -d '{"product_id": 1, "quantity": 2}'
```

## Déployer sur Kubernetes (Minikube)

```bash
# 1. Démarrer minikube
minikube start

# 2. Activer l'ingress
minikube addons enable ingress

# 3. Builder et publier les images Docker
docker build -t YOUR_DOCKERHUB_USERNAME/product-service:latest ./product-service
docker push YOUR_DOCKERHUB_USERNAME/product-service:latest

docker build -t YOUR_DOCKERHUB_USERNAME/order-service:latest ./order-service
docker push YOUR_DOCKERHUB_USERNAME/order-service:latest

# 4. Remplacer YOUR_DOCKERHUB_USERNAME dans les fichiers k8s/
# (product-service.yaml et order-service.yaml)

# 5. Appliquer les configs Kubernetes
kubectl apply -f k8s/rbac.yaml
kubectl apply -f k8s/postgres-products.yaml
kubectl apply -f k8s/postgres-orders.yaml
kubectl apply -f k8s/product-service.yaml
kubectl apply -f k8s/order-service.yaml
kubectl apply -f k8s/ingress.yaml

# 6. Ajouter l'entrée DNS locale
echo "$(minikube ip) ecommerce.local" | sudo tee -a /etc/hosts

# 7. Tester via l'ingress
curl http://ecommerce.local/products
curl http://ecommerce.local/orders
```

## Vérifier le cluster

```bash
kubectl get pods
kubectl get services
kubectl get ingress
kubectl get rolebindings
```
