# ExpressServer — Servidor mínimo con Express

Pequeño proyecto Node.js que levanta un servidor **Express** y devuelve una página HTML (`index.html`) en la ruta raíz (`/`). Es ideal como plantilla para prácticas, demos y pruebas rápidas.

## 🚀 Demo local

- **GET /** → responde el archivo `index.html` con “hello word”.

```bash
curl -i http://localhost:3000/
```

## 📦 Requisitos

- **Node.js** 18+ (recomendado)  
- **npm** (incluido con Node)

> El proyecto incluye `node_modules` en el zip que recibiste, pero **no es recomendable** subir esa carpeta a GitHub. Lo ideal es registrar las dependencias en `package.json` y usar `npm install` cuando alguien clone el repo.

## 🛠️ Instalación y ejecución

Clona tu repositorio y entra al directorio del proyecto:

```bash
git clone https://github.com/<tu-usuario>/<tu-repo>.git
cd <tu-repo>
```

Instala dependencias (si tu `package.json` aún no las declara, ejecuta estos comandos para agregarlas):

```bash
npm i express
npm i -D nodemon
```

Ejecuta en modo desarrollo con recarga en caliente:

```bash
npm start
```

> Si `npm start` no funciona, prueba con:
>
> ```bash
> npx nodemon app.js
> # o sin nodemon:
> node app.js
> ```

El servidor quedará escuchando en **http://localhost:3000**.

## 🗂️ Estructura del proyecto

```
.
├── app.js
├── index.html
├── package.json
└── package-lock.json
```

## 📜 Scripts útiles (`package.json`)

Por defecto el proyecto define:

```json
{
  "scripts": {
    "start": "nodemon app.js"
  }
}
```

- `npm start`: inicia el servidor con **nodemon** (recarga al guardar cambios).
- Alternativa sin nodemon: `node app.js`.

## 🔌 Endpoints

- `GET /` → envía el archivo `index.html`

```js
// app.js (extracto)
app.get("/", (req, res) => {
  res.sendFile(path.join(__dirname + "/index.html"));
});
```

## 🔧 Configuración (opcional)

Si deseas poder cambiar el puerto por variable de entorno, puedes adaptar `app.js` así:

```js
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log("Server listening on port", PORT);
});
```

Luego podrías ejecutar:
```bash
PORT=8080 npm start
```

> *Nota:* Esta modificación es opcional. El proyecto actual escucha en el puerto **3000**.

## 🧪 Pruebas rápidas

```bash
# 1) Levanta el servidor
npm start

# 2) Llama al endpoint raíz
curl http://localhost:3000

# 3) Abre en el navegador
# http://localhost:3000
```

## 🌐 Despliegue (sugerencias)

- **Render** / **Railway**: soportan apps Express con proceso `node app.js`.
- **Heroku** (si tienes acceso): define `Procfile` con `web: node app.js`.
- Evita subir `node_modules/` y usa `npm install` en el build del proveedor.

## 🙈 .gitignore recomendado

Crea un archivo `.gitignore` para evitar subir artefactos innecesarios:

```
node_modules/
npm-debug.log*
.env
.DS_Store
```

## 🗺️ Próximos pasos (ideas)

- Servir archivos estáticos desde `/public`:
  ```js
  app.use(express.static("public"));
  ```
- Dividir rutas en módulos (`routes/`).
- Añadir tests (Jest/Supertest).
- Añadir CI (GitHub Actions) para lint y tests.

## 📝 Licencia

Este proyecto usa la licencia **ISC** (según `package.json`). Modifícala si lo necesitas.

---

¿Quieres que lo suba como `README.md` listo para pegar en tu repo y que te deje también el `.gitignore`? Puedo generarlos con los contenidos anteriores.
