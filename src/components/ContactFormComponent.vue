<template>
  <div class="app-container" >
    <!-- Sección: Nivel de estudios -->
    <div class="section mb-4 p-3 border rounded bg-light">
      <legend class="mb-3 fw-bold">Nivel de estudios</legend>
<!-- Radios -->
      <div v-for="(estudio, index) in estudios" :key="index" class="form-check text-start">
        <input class="form-check-input" type="radio" name="nivelEstudio" :id="`radioEstudio${index}`" :value="estudio"
          v-model="selectedEstudio">
        <label class="form-check-label" :for="`radioEstudio${index}`">
          {{ estudio }}
        </label>
      </div>

      <!-- Mensaje estable -->
      <div class="mt-3 result-container">
        <p class=" text-success mb-0 text-truncate" >
          El nivel de estudio es: <strong>{{ selectedEstudio }}</strong>
        </p>
      </div>
    </div>

    <!-- Sección: Día de la semana -->
    <div class="section p-3 border rounded bg-light">
      <label for="diaSelect" class="form-label fw-bold">Selecciona un día de la semana</label>
      <select id="diaSelect" class="form-select" v-model="selectedDay">
        <option value="" disabled selected>Elige una opción</option>
        <option v-for="(weekDay, index) in diaSemana" :key="index" :value="weekDay">
          {{ weekDay }}
        </option>
      </select>

      <!-- Mensaje estable -->
      <div class="mt-3 result-container">
        <p class="mb-0 text-truncate" :style="textStyle">
          El día de la semana seleccionado es: <strong>{{ selectedDay || '...' }}</strong>
        </p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ContactForm',
  data() {
    return {
      estudios: ['Media Completa', 'Universitaria Incompleta', 'Universitaria Completa', 'Técnica'],
      selectedEstudio: 'Media Completa',
      diaSemana: ['Lunes', 'Martes', 'Miércoles', 'Jueves', 'Viernes', 'Sábado', 'Domingo'],
      selectedDay: ''
    }
  },
}
</script>

<style scoped>
.app-container{
  font-family: 'Segoe UI',sans-serif;
  min-width: 500px;
  max-width: 500px;
  margin: 2rem auto;
  padding: 1rem;
}

.result-container{
  max-width: 400px;
}
/* .text-truncate{
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
} */
.section {
  width: 100%;
  box-sizing: border-box;
}
</style>
