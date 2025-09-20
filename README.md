# Alternative Starter: Node.js Express backend + React (CDN) web on Nginx

## Backend (Node/Express) — port 25000
Run on EC2 Backend:
```
cd backend
docker build -t my-backend:alt .
docker run -d --name backend -p 25000:25000 --restart unless-stopped my-backend:alt
curl http://127.0.0.1:25000/api/hello
```

## Web (React via CDN) — on Nginx (port 8080 host)
Before building, replace BACKEND_PRIVATE_IP in `web/nginx.conf` with the EC2 Backend private IP.
Then on EC2 Web:
```
cd web
sed -i 's/BACKEND_PRIVATE_IP/10.0.x.x/g' nginx.conf
docker build -t my-web:alt .
docker run -d --name web -p 8080:80 --restart unless-stopped my-web:alt
```
Open `http://IP_PUBLICO_WEB:8080`.
