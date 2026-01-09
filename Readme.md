# nginx

## Start nginx and check its processes
```powershell
start nginx
tasklist /fi "imagename eq nginx.exe"
```

## Stop nginx and check its processes
```powershell
nginx -s stop
tasklist /fi "imagename eq nginx.exe"
```

## Validate and test nginx after `nginx.conf` configuration changes
```powershell
nginx -t
```

## Reload nginx to apply configuration changes without downtime
```powershell
nginx -s reload
curl localhost:80
```

## Start FastAPI applications with Uvicorn on ports 1111 and 2222
```powershell
python -m venv venv
cd venv\Scripts
pip install fastapi uvicorn

uvicorn main:app --port 1111
uvicorn main:app --port 2222
```

##  Useful links
- [nginx for Windows](https://nginx.org/en/docs/windows.html)
- [nginx documentation](https://nginx.org/en/docs/)