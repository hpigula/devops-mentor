1.Docker

 Stwórz prostą aplikację (np. w Pythonie lub Node.js), która:
- zwraca "Hello DevOps" na /
- Napisz Dockerfile
- Zbuduj obraz i uruchom go lokalnie

2. K8S

Stwórz:
- Deployment (1–2 repliki)
- Service (ClusterIP lub NodePort)
Upewnij się, że aplikacja działa w klastrze

3. Helm

Stwórz prosty Helm Chart dla tej aplikacji:
- Deployment i Service jako template
- values.yaml z:
    - image.repository
    - image.tag
    - replicaCount

4. Zainstaluj aplikację:

helm install my-app ./chart
