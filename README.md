# **🍼 GUARDIAN DEL BIBERON\!\!\!**

Un juego de estilo arcade desarrollado en un solo archivo HTML, JavaScript y CSS (usando Tailwind) con persistencia de datos y ranking global a través de Firebase Firestore.

## **🚀 Tecnologías Utilizadas**

* **HTML5/CSS3/JavaScript:** El núcleo del juego.  
* **Tailwind CSS:** Para un diseño moderno y totalmente responsivo.  
* **Firebase Firestore:** Para almacenar el ranking de puntuaciones de manera global.  
* **Firebase Auth (Anónimo/Token):** Para autenticar a los jugadores.

## **⚙️ Configuración de Firebase (CRÍTICO)**

Para que el ranking funcione correctamente, debes configurar tu proyecto mr-biberon en la consola de Firebase:

### **1\. Activar Servicios**

Asegúrate de que los siguientes servicios están habilitados en tu proyecto:

* **Authentication:** Habilita el método de inicio de sesión **Anónimo**.  
* **Firestore Database:** Crea una base de datos en modo de producción.

### **2\. Reglas de Seguridad de Firestore**

El juego requiere que los usuarios puedan leer y escribir en la colección pública de ranking. Necesitas aplicar las siguientes reglas en la sección "Rules" de Firestore (reemplazando mr-biberon con el ID de tu proyecto si fuera diferente, aunque en este caso es el mismo):

rules\_version \= '2';  
service cloud.firestore {  
  match /databases/{database}/documents {  
    // Permite la lectura y escritura a cualquier usuario autenticado   
    // en la colección pública de ranking.  
    match /artifacts/{appId}/public/data/ranking/{documentId} {  
      allow read, write: if request.auth \!= null;  
    }

    // Regla de seguridad para datos privados (no usada en este juego, pero buena práctica)  
    match /artifacts/{appId}/users/{userId}/{documentId} {  
      allow read, write: if request.auth.uid \== userId;  
    }  
  }  
}

### **3\. Configuración en index.html**

Los detalles de configuración del proyecto ya están incluidos en el archivo index.html en la sección \<script type="module"\>, por lo que no necesitas editarlos manualmente si usas este archivo tal cual:

// ...  
const firebaseConfig \= {  
    apiKey: "AIzaSyD6Bvf5ehRKgVVFqxOSua6enpzp9brldBg",   
    authDomain: "mr-biberon.firebaseapp.com",   
    projectId: "mr-biberon",   
    // ... otros datos  
};  
// ...

## **▶️ Cómo ejecutar el proyecto**

Dado que el proyecto está contenido en un solo archivo, la ejecución es muy simple:

1. Clona o descarga este repositorio.  
2. Abre el archivo index.html directamente en cualquier navegador web moderno (Chrome, Firefox, Edge, etc.).

¡No requiere servidor local\!

## **💾 Subir a GitHub**

Una vez que tengas estos tres archivos en tu carpeta local, puedes subirlo a un nuevo repositorio de GitHub:

\# Inicializa el repositorio localmente  
git init

\# Agrega todos los archivos  
git add .

\# Haz el primer commit  
git commit \-m "Initial commit: Guardian del Biberon game with Firebase setup"

\# Vincula tu repositorio remoto (reemplaza \<URL\_DEL\_REPOSITORIO\> con la tuya)  
git remote add origin \<URL\_DEL\_REPOSITORIO\>

\# Sube el código  
git push \-u origin main  
