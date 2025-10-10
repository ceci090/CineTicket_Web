<template>
  <div class="login-page">
    <div class="login-container">
      <h2>Login</h2>
      <input v-model="username" placeholder="Usuario" />
      <input v-model="password" type="password" placeholder="Contraseña" />
      <button @click="login" :disabled="loading">
        {{ loading ? "Ingresando..." : "Iniciar Sesión" }}
      </button>
      <p class="mensaje" v-if="mensaje">{{ mensaje }}</p>
    </div>

    <!-- Logo fuera de la caja, abajo centrado -->
    <img src="../assets/logo.jpeg" alt="CineTicket Logo" class="bottom-logo" />
  </div>
</template>

<script>
import axios from "axios";

export default {
  data() {
    return {
      username: "",
      password: "",
      mensaje: "",
      loading: false
    };
  },
  methods: {
    async login() {
      if (!this.username || !this.password) {
        this.mensaje = "Por favor completa todos los campos";
        return;
      }

      this.loading = true;
      this.mensaje = "";

      try {
        const response = await axios.post("/api/Users/login", {
          username: this.username,
          password: this.password
        });

        console.log(response.data); // datos del usuario

        this.$router.push("/home");
      } catch (error) {
        console.error(error);
        this.mensaje =
          error.response && error.response.status === 401
            ? "Usuario o contraseña incorrectos"
            : "Error de conexión. Intenta de nuevo";
      } finally {
        this.loading = false;
      }
    }
  }
};
</script>

<style>
/* Contenedor principal de la página */
.login-page {
  position: relative;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #f7f7f7;
  padding: 20px;
}

/* Caja de login más grande para web */
.login-container {
  width: 100%;
  max-width: 500px; /* más ancho para escritorio */
  padding: 50px 40px;
  background: linear-gradient(145deg, #1A0949, #2E0B70);
  border-radius: 25px;
  box-shadow: 0 15px 40px rgba(0,0,0,0.7);
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

/* Título del login */
.login-container h2 {
  color: white;
  font-size: 2rem;
  margin-bottom: 25px;
}

/* Inputs de usuario y contraseña */
.login-container input {
  width: 100%;
  margin-bottom: 18px;
  padding: 16px;
  font-size: 1rem;
  border: 1px solid #4CB89F;
  border-radius: 12px;
  background-color: #1F1F1F;
  color: #FFFFFF;
}

.login-container input::placeholder {
  color: #FFFFFF88;
}

/* Botón de login */
.login-container button {
  width: 100%;
  padding: 16px;
  font-size: 1rem;
  font-weight: bold;
  background: linear-gradient(90deg, #4CB89F, #1AB394);
  color: #FFFFFF;
  border: none;
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.3s;
}

.login-container button:hover {
  background: linear-gradient(90deg, #1AB394, #4CB89F);
  transform: translateY(-2px);
  box-shadow: 0 6px 15px rgba(0,0,0,0.5);
}

/* Mensaje de error */
.login-container .mensaje {
  margin-top: 15px;
  color: #FF6B6B;
  text-align: center;
  font-weight: bold;
  font-size: 1rem;
}

/* Logo inferior */
.bottom-logo {
  width: 80px; /* más grande que móvil */
  height: auto;
  position: absolute;
  bottom: 30px;
  left: 50%;
  transform: translateX(-50%);
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.3);
}

/* Responsive para pantallas grandes */
@media (min-width: 1200px) {
  .login-container {
    max-width: 600px;
    padding: 60px 50px;
  }
  .login-container h2 {
    font-size: 2.5rem;
  }
  .login-container input,
  .login-container button {
    font-size: 1.1rem;
    padding: 18px;
  }
  .login-container .mensaje {
    font-size: 1.1rem;
  }
  .bottom-logo {
    width: 120px;
  }
}
</style>