# Spotify to Youtube Music


Stack: FastAPI + Spotipy (Spotify OAuth) + ytmusicapi o google-api-python-client.

Endpoints clave:

GET /auth/spotify/login → redirige a login de Spotify

GET /auth/spotify/callback → intercambia el code por tokens

POST /export/spotify/{playlist_id} → guarda canciones a /data/playlist.json

POST /import/youtube-music → lee JSON y crea playlist en YT Music

(opcional) POST /import/youtube → versión oficial con YouTube Data API v3


¡Perfecto! Para obtener tus credenciales de Spotify (Client ID y Client Secret) haz esto:

Entra al panel de desarrolladores
Ve a https://developer.spotify.com/dashboard y entra con tu cuenta de Spotify. Acepta los términos si te los pide.

Crea una app
Clic en “Create app”. Ponle un nombre y descripción (lo que quieras). No necesitas seleccionar scopes aquí; los scopes se piden en tiempo de autenticación.

Abre tu app y copia las claves
En el “Dashboard” de la app verás:

Client ID

Client Secret (haz clic en “View client secret” para mostrarlo)