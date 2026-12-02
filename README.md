# BNails Amsterdam

Bouw de productieversie met `npm run build`. Start daarna lokaal met Caddy:

```powershell
caddy file-server --listen 127.0.0.1:5175 --root ./dist
```

Open http://localhost:5175. De server stopt wanneer je het proces beëindigt.
