<template>
  <div class="home-container">
    <img src="../assets/logo.jpeg" alt="CineTicket Logo" class="home-logo" />
    <h1>🎬 Administración de Películas</h1>

    <!-- FORMULARIO -->
    <div class="form-container">
      <h2>{{ editMode ? "Editar Película" : "Agregar Película" }}</h2>

      <input v-model="pelicula.titulo" placeholder="Título" />
      <input v-model="pelicula.descripcion" placeholder="Descripción" />
      <input v-model="pelicula.duracion" placeholder="Duración" />
      <input v-model="pelicula.clasificacion" placeholder="Clasificación" />
      <input v-model="pelicula.genero" placeholder="Género" />
      <input v-model="pelicula.fechaEstreno" type="date" placeholder="Fecha de Estreno" />
      <input v-model="pelicula.imagenUrl" placeholder="URL Imagen" />

      <label>
        Estado:
        <input type="checkbox" v-model="pelicula.estado" />
      </label>

      <button @click="guardarPelicula">
        {{ editMode ? "Actualizar" : "Agregar" }}
      </button>
      <button v-if="editMode" class="cancelar" @click="cancelarEdicion">Cancelar</button>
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
            <td>{{ p.estado ? "Activo" : "Inactivo" }}</td>
            <td>{{ new Date(p.fechaEstreno).toLocaleDateString() }}</td>
            <td>
              <img :src="p.imagenUrl" alt="imagen" width="60" height="80" />
            </td>
            <td>
              <button class="editar" @click="editarPelicula(p)">Editar</button>
              <button class="eliminar" @click="eliminarPelicula(p.idPelicula)">Eliminar</button>
            </td>
          </tr>
        </tbody>
      </table>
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
        imagenUrl: ""
      },
      editMode: false,
      apiUrl: "https://localhost:42168/api/Peliculas"
    };
  },
  methods: {
    // ✅ Obtener todas las películas
    async obtenerPeliculas() {
      try {
        const res = await axios.get(this.apiUrl);
        this.peliculas = res.data;
      } catch (err) {
        console.error("❌ Error al obtener películas:", err);
      }
    },

    // ✅ Guardar o actualizar película
    async guardarPelicula() {
      try {
        // Formatear datos correctamente
        const peliculaData = {
          titulo: this.pelicula.titulo,
          descripcion: this.pelicula.descripcion,
          duracion: this.pelicula.duracion,
          clasificacion: this.pelicula.clasificacion,
          genero: this.pelicula.genero,
          estado: this.pelicula.estado,
          fechaEstreno: this.pelicula.fechaEstreno
            ? new Date(this.pelicula.fechaEstreno).toISOString()
            : new Date().toISOString(),
          imagenUrl: this.pelicula.imagenUrl
        };

        if (this.editMode) {
          // 🟡 Actualizar
          await axios.put(`${this.apiUrl}/${this.pelicula.idPelicula}`, {
            ...peliculaData,
            idPelicula: this.pelicula.idPelicula
          });
          alert("Película actualizada correctamente ✅");
        } else {
          // 🟢 Agregar (sin idPelicula)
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

    // ✅ Editar película
    editarPelicula(p) {
      this.pelicula = { ...p };
      this.pelicula.fechaEstreno = new Date(p.fechaEstreno).toISOString().split("T")[0];
      this.editMode = true;
    },

    // ✅ Eliminar película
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

    // ✅ Cancelar edición y limpiar formulario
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
        imagenUrl: ""
      };
    }
  },

  mounted() {
    this.obtenerPeliculas();
  }
};
</script>



<style>
html, body {
  margin: 0;
  padding: 0;
  height: 100%;
  overflow-x: hidden;
}

.home-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-start; /* 🔹 asegura que empiece desde arriba */
  background: linear-gradient(135deg, #1a0949, #2e0b70);
  color: white;
  min-height: 100vh;
  padding: 80px 20px 40px; /* 🔹 deja espacio arriba para logo y título */
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
  box-sizing: border-box;
}

.home-logo {
  width: 160px;
  border-radius: 16px;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.4);
  margin-bottom: 15px;
}

h1 {
  margin-bottom: 25px;
  text-align: center;
  font-size: 28px;
}

.form-container {
  background: rgba(255, 255, 255, 0.12);
  padding: 30px 40px;
  border-radius: 20px;
  width: 100%;
  max-width: 850px;
  margin-bottom: 50px;
  box-shadow: 0 5px 25px rgba(0, 0, 0, 0.4);
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.form-container h2 {
  margin-bottom: 15px;
  text-align: center;
  color: #ffffff;
  font-weight: 600;
}

.form-container input {
  width: 100%;
  padding: 12px;
  border-radius: 10px;
  border: none;
  font-size: 15px;
  outline: none;
  background-color: rgba(255, 255, 255, 0.9);
  color: #333;
}

label {
  margin-top: 10px;
  display: flex;
  align-items: center;
  gap: 8px;
  color: #f1f1f1;
}

.form-container button {
  margin-top: 15px;
  padding: 12px;
  border-radius: 10px;
  border: none;
  cursor: pointer;
  font-weight: bold;
  color: white;
  background: linear-gradient(90deg, #4cb89f, #1ab394);
  transition: 0.3s ease;
}

.form-container button:hover {
  transform: scale(1.03);
  background: linear-gradient(90deg, #37a88e, #099d81);
}

.cancelar {
  background: #e74c3c !important;
}

.tabla-container {
  background: rgba(255, 255, 255, 0.12);
  padding: 25px;
  border-radius: 20px;
  width: 100%;
  max-width: 1000px;
  box-shadow: 0 5px 25px rgba(0, 0, 0, 0.4);
  overflow-x: auto;
  margin-bottom: 60px;
}

.tabla-container h2 {
  margin-bottom: 15px;
  text-align: center;
}

table {
  width: 100%;
  border-collapse: collapse;
  color: white;
}

th,
td {
  padding: 10px;
  text-align: center;
  border-bottom: 1px solid rgba(255, 255, 255, 0.3);
}

th {
  background-color: rgba(255, 255, 255, 0.1);
}

.editar,
.eliminar {
  color: white;
  border: none;
  border-radius: 8px;
  padding: 6px 12px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 600;
}

.editar {
  background: #3498db;
}

.eliminar {
  background: #e74c3c;
}

img {
  border-radius: 6px;
  object-fit: cover;
}

/* 🔹 Responsivo */
@media (max-width: 768px) {
  .form-container,
  .tabla-container {
    padding: 20px;
    max-width: 95%;
  }

  table {
    font-size: 13px;
  }

  th,
  td {
    padding: 8px;
  }
}
</style>
