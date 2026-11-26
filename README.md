# libros-api

Backend del Catálogo de Libros. Express + TypeScript, datos en `data/libros.json`.

## Para correrlo 

```bash
npm install
npm run dev        # http://localhost:3000/api/libros
```


## Endpoints

| Método | Ruta | Respuesta |
| --- | --- | --- |
| GET | /api/health | 200 `{ "status": "ok" }` |
| GET | /api/libros | 200 arreglo de libros |
| GET | /api/libros/:id | 200 libro, o 404 |
| POST | /api/libros | 201 libro creado (body: titulo, autor, anio), o 400 |
