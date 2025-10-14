<template>
  <div class="home-container">
    <!-- 🔹 Barra de navegación -->
    <nav class="navbar">
      <div class="logo">
        <img src="../assets/logo.jpeg" alt="CineTicket Logo" />
        <span>CineTicket</span>
      </div>
      <ul class="menu">
        <!-- <li><router-link to="/cartelera">Cartelera</router-link></li>
        <li><router-link to="/estrenos">Estrenos</router-link></li> -->
        <li><a href="#" @click.prevent="logout">Cerrar sesión</a></li>
      </ul>
    </nav>

    <!-- 🔹 Contenido principal -->
    <div class="content">
      <div class="crud-container">
        <h1>🎬 Cartelera de Películas</h1>

        <!-- FORMULARIO -->
        <div class="form-container">
          <h2>{{ editMode ? "Editar Película" : "Agregar Película" }}</h2>

          <input v-model="pelicula.titulo" placeholder="Título" />
          <input v-model="pelicula.descripcion" placeholder="Descripción" />
          <input v-model="pelicula.duracion" placeholder="Duración" />
          <input v-model="pelicula.clasificacion" placeholder="Clasificación" />
          <input v-model="pelicula.genero" placeholder="Género" />
          <input
            v-model="pelicula.fechaEstreno"
            type="date"
            placeholder="Fecha de Estreno"
          />

          <!-- 🔹 Nuevo input para precio -->
          <input v-model.number="pelicula.precio" type="number" step="0.01" placeholder="Precio" />

          <!-- 🔹 Nuevo input para seleccionar imagen -->
          <label for="imagen">Seleccionar Imagen:</label>
          <input type="file" id="imagen" @change="onFileSelected" accept="image/*" />

          <!-- 🔹 Vista previa de la imagen -->
          <div v-if="pelicula.imagenUrl">
            <p>Vista previa:</p>
            <img :src="pelicula.imagenUrl" alt="Vista previa" width="100" />
          </div>

          <label>
            Estado:
            <input type="checkbox" v-model="pelicula.estado" />
          </label>

          <div class="buttons">
            <button @click="guardarPelicula">
              {{ editMode ? "Actualizar" : "Agregar" }}
            </button>
            <button v-if="editMode" class="cancelar" @click="cancelarEdicion">
              Cancelar
            </button>
          </div>
        </div>

        <!-- TABLA DE PELÍCULAS -->
        <div class="tabla-container">
          <h2>📋 Lista de Películas</h2>
          <table>
            <thead>
              <tr>
                <th>ID</th>
                <th>Título</th>
                <th>Descripción</th>
                <th>Duración</th>
                <th>Clasificación</th>
                <th>Género</th>
                <th>Precio</th>
                <th>Estado</th>
                <th>Fecha Estreno</th>
                <th>Imagen</th>
                <th>Acciones</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="p in peliculas" :key="p.idPelicula">
                <td>{{ p.idPelicula }}</td>
                <td>{{ p.titulo }}</td>
                <td>{{ p.descripcion }}</td>
                <td>{{ p.duracion }}</td>
                <td>{{ p.clasificacion }}</td>
                <td>{{ p.genero }}</td>
                <td>${{ p.precio.toFixed(2) }}</td>
                <td>{{ p.estado ? "Activo" : "Inactivo" }}</td>
                <td>{{ new Date(p.fechaEstreno).toLocaleDateString() }}</td>
                <td>
                  <img :src="p.imagenUrl" alt="imagen" width="60" height="80" />
                </td>
                <td>
                  <button class="editar" @click="editarPelicula(p)">Editar</button>
                  <button class="eliminar" @click="eliminarPelicula(p.idPelicula)">
                    Eliminar
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import axios from "axios";

export default {
  name: "Home",
  data() {
    return {
      peliculas: [],
      pelicula: {
        idPelicula: null,
        titulo: "",
        descripcion: "",
        duracion: "",
        clasificacion: "",
        genero: "",
        estado: true,
        fechaEstreno: "",
        imagenUrl: "",
        precio: 0, // 🔹 Nuevo campo precio
      },
      selectedImage: null,
      editMode: false,
      apiUrl: "https://localhost:5001/api/Peliculas",
      uploadUrl: "https://localhost:5001/api/Peliculas/upload",
    };
  },
  methods: {
    logout() {
      localStorage.removeItem("token");
      localStorage.removeItem("userRole");
      this.$router.push("/");
    },

    async obtenerPeliculas() {
      try {
        const res = await axios.get(this.apiUrl);
        this.peliculas = res.data;
      } catch (err) {
        console.error("❌ Error al obtener películas:", err);
      }
    },

    // 🔹 Cargar archivo desde el input
    async onFileSelected(event) {
      const file = event.target.files[0];
      if (!file) return;

      const formData = new FormData();
      formData.append("file", file);

      try {
        const res = await axios.post(this.uploadUrl, formData, {
          headers: { "Content-Type": "multipart/form-data" },
        });

        // ✅ Corregido: el backend devuelve { url: "..." }, no { imageUrl: "..." }
        this.pelicula.imagenUrl = res.data.url;
      } catch (err) {
        console.error("❌ Error al subir la imagen:", err);
        alert("Error al subir la imagen. Ver consola.");
      }
    },

    async guardarPelicula() {
      try {
        const peliculaData = {
          titulo: this.pelicula.titulo.trim(),
          descripcion: this.pelicula.descripcion.trim(),
          duracion: this.pelicula.duracion.trim(),
          clasificacion: this.pelicula.clasificacion.trim(),
          genero: this.pelicula.genero.trim(),
          estado: this.pelicula.estado,
          fechaEstreno: this.pelicula.fechaEstreno
            ? new Date(this.pelicula.fechaEstreno).toISOString()
            : new Date().toISOString(),
          imagenUrl: this.pelicula.imagenUrl || "",
          precio: parseFloat(this.pelicula.precio) || 0, // 🔹 nuevo campo
        };

        if (this.editMode) {
          await axios.put(`${this.apiUrl}/${this.pelicula.idPelicula}`, {
            ...peliculaData,
            idPelicula: this.pelicula.idPelicula,
          });
          alert("Película actualizada correctamente ✅");
        } else {
          await axios.post(this.apiUrl, peliculaData);
          alert("Película agregada correctamente ✅");
        }

        await this.obtenerPeliculas();
        this.cancelarEdicion();
      } catch (err) {
        console.error("❌ Error al guardar película:", err.response?.data || err.message);
        alert("Error al guardar la película. Ver consola.");
      }
    },

    editarPelicula(p) {
      this.pelicula = { ...p };
      this.pelicula.fechaEstreno = new Date(p.fechaEstreno)
        .toISOString()
        .split("T")[0];
      this.editMode = true;
    },

    async eliminarPelicula(id) {
      if (confirm("¿Seguro que deseas eliminar esta película?")) {
        try {
          await axios.delete(`${this.apiUrl}/${id}`);
          this.obtenerPeliculas();
          alert("Película eliminada ✅");
        } catch (err) {
          console.error("❌ Error al eliminar película:", err);
        }
      }
    },

    cancelarEdicion() {
      this.editMode = false;
      this.pelicula = {
        idPelicula: null,
        titulo: "",
        descripcion: "",
        duracion: "",
        clasificacion: "",
        genero: "",
        estado: true,
        fechaEstreno: "",
        imagenUrl: "",
        precio: 0, // 🔹 nuevo campo
      };
    },
  },

  mounted() {
    this.obtenerPeliculas();
  },
};
</script>

<style scoped>
/* 🔹 Estructura general */
.home-container {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  background-color: #f0f4f8;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

/* 🔹 Navbar */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: #1c1c1c;
  color: #fff;
  padding: 15px 40px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.navbar .logo {
  display: flex;
  align-items: center;
  gap: 15px;
}

.navbar .logo img {
  width: 50px;
  height: 50px;
  border-radius: 8px;
  object-fit: cover;
}

.navbar .logo span {
  font-size: 22px;
  font-weight: 600;
}

.menu {
  list-style: none;
  display: flex;
  gap: 30px;
  margin: 0;
  padding: 0;
}

.menu li a {
  color: #fff;
  text-decoration: none;
  font-weight: 500;
  font-size: 18px;
  transition: color 0.3s, transform 0.2s;
}

.menu li a:hover {
  color: #f4b400;
  transform: scale(1.05);
}

/* 🔹 CRUD */
.crud-container {
  width: 90%;
  max-width: 1100px;
  background: #fff;
  border-radius: 10px;
  margin: 40px auto;
  padding: 30px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

.crud-container h1 {
  text-align: center;
  margin-bottom: 20px;
  color: #222;
}

/* 🔹 Formulario */
.form-container {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
  justify-content: space-between;
}

.form-container input {
  flex: 1 1 48%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 6px;
  font-size: 15px;
}

.form-container label {
  width: 100%;
  font-weight: 600;
  margin-top: 10px;
}

.buttons {
  width: 100%;
  display: flex;
  justify-content: flex-start;
  gap: 10px;
  margin-top: 15px;
}

button {
  padding: 10px 15px;
  border: none;
  border-radius: 6px;
  background-color: #1c1c1c;
  color: white;
  cursor: pointer;
  font-weight: 600;
  transition: 0.3s;
}

button:hover {
  background-color: #f4b400;
  color: black;
}

.cancelar {
  background-color: #c0392b;
}

.cancelar:hover {
  background-color: #e74c3c;
}

/* 🔹 Tabla */
.tabla-container {
  margin-top: 40px;
  overflow-x: auto;
}

.tabla-container table {
  width: 100%;
  border-collapse: collapse;
  text-align: center;
}

.tabla-container th, .tabla-container td {
  border: 1px solid #ddd;
  padding: 10px;
}

.tabla-container th {
  background-color: #1c1c1c;
  color: white;
}

.tabla-container tr:nth-child(even) {
  background-color: #f9f9f9;
}

.tabla-container img {
  border-radius: 4px;
}

.editar {
  background-color: #3498db;
}

.eliminar {
  background-color: #e74c3c;
}

/* 🔹 Responsivo */
@media (max-width: 1024px) {
  .form-container input {
    flex: 1 1 100%;
  }
}
</style>
