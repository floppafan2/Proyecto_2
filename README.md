# 🍔 Burger Queen  
  
Aplicación híbrida (web y móvil) para realizar pedidos de comida rápida de forma  
sencilla y dinámica. Los usuarios pueden explorar el catálogo de productos,  
seleccionar hamburguesas, personalizarlas con complementos, y completar su  
pedido con pago integrado en pocos pasos. La interfaz es amigable e intuitiva,  
ideal para cualquier persona que desee hacer un pedido rápido y sin  
complicaciones.  

## 👤 Créditos

Autores: Bernardo Palacios Caballero y Rodrigo Robledo Ordoñez.

Imagen del backend en Docker: discoduroderoer/burguer-queen:v1

Proyecto construido con Ionic Framework y Angular.
  
## ✨ Características  
  
- Catálogo de productos organizado por categorías.  
- Personalización de hamburguesas con extras y complementos.  
- Carrito de compras y flujo de checkout.  
- Pagos integrados con Stripe.  
- Autenticación y gestión de usuarios.  
- Soporte multi-idioma (i18n) con ngx-translate.  
- Empaquetado nativo para iOS/Android con Capacitor.  
  
## 🛠️ Tecnologías empleadas  
  
| Tecnología | Uso |  
|---|---|  
| **Angular 19** | Framework frontend para la construcción de la interfaz. |  
| **Ionic 8** | Framework UI para aplicaciones híbridas basado en Angular. |  
| **Capacitor 7** | Empaquetado nativo y acceso a APIs del dispositivo. |  
| **NGXS** | Gestión de estado (auth, categorías, productos, pedidos, usuarios, Stripe). |  
| **Stripe** | Procesamiento de pagos (`@capacitor-community/stripe`, `stripe-elements`). |  
| **ngx-translate** | Internacionalización mediante archivos JSON de traducción. |  
| **MongoDB** | Base de datos NoSQL para productos, usuarios y pedidos. |  
| **Docker / Docker Compose** | Contenerización del backend (API REST) y la base de datos. |  
| **Karma + Jasmine** | Pruebas unitarias. |  
| **ESLint** | Linting y calidad de código. |  
| **Postman** | Pruebas manuales de la API REST del backend. |  
  
## 📋 Requisitos previos  
  
Asegúrate de tener instalado en tu equipo:  
  
- [Node.js](https://nodejs.org/) (LTS) y npm  
- [Ionic CLI](https://ionicframework.com/docs/cli): `npm install -g @ionic/cli`  
- [Docker](https://www.docker.com/) y Docker Compose  
- [Postman](https://www.postman.com/) (opcional, para probar la API)  
  
> MongoDB no es necesario instalarlo localmente: se levanta como contenedor  
> con Docker Compose.  
  
## 🚀 Instalación y ejecución  
  
1. **Clona el repositorio**  
  
   ```bash  
   git clone https://github.com/Mer2201/Proyecto-Burguer-Queen.git  
   cd Proyecto-Burguer-Queen
### Instala las dependencias del frontend

npm install
Levanta el backend y la base de datos con Docker

docker-compose up
Esto inicia dos servicios:

mongodb: base de datos MongoDB en el puerto 27017.
burguer-queen: API REST en el puerto 3000.
Ejecuta la aplicación

ionic serve
o alternativamente:

npm start
La aplicación estará disponible en http://localhost:8100 (Ionic) o
http://localhost:4200 (Angular CLI).

### 📱 Ejecutar en dispositivo nativo (opcional)
ionic build  
npx cap sync  
npx cap open android   # o: npx cap open ios
### 🧪 Scripts disponibles
Comando	Descripción
npm start	Servidor de desarrollo (ng serve).
npm run build	Compilación de producción.
npm run watch	Compilación en modo watch (desarrollo).
npm test	Ejecuta las pruebas unitarias con Karma/Jasmine.
npm run lint	Análisis estático con ESLint.