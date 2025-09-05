<template>
  <div class="main-container">
    <!-- Columna Izquierda: Tabla de Conversión Y Variables del Diagrama -->
    <div class="left-column">
      <div class="table-container">
        <h2>{{ flangeConversionData.title }}</h2>
        <table>
          <thead>
            <tr>
              <!-- Encabezado D.N. -->
              <th rowspan="2">D.N.</th>
              <!-- Encabezado de la columna de Milímetros -->
              <th class="vertical-header">
                <span class="vertical-text">MILIMETROS</span>
              </th>
              <!-- Encabezados para los valores en milímetros -->
              <th v-for="(item, index) in flangeConversionData.data" :key="'th-mm-' + index" class="data-header">
                {{ item.milimetros }}
              </th>
            </tr>
            <tr>
              <!-- Encabezado de la columna de Pulgadas -->
              <th class="vertical-header">
                <span class="vertical-text">PULGADAS</span>
              </th>
              <!-- Encabezados para los valores en pulgadas -->
              <th v-for="(item, index) in flangeConversionData.data" :key="'th-inch-' + index" class="data-header">
                {{ item.pulgadas }}
              </th>
            </tr>
          </thead>
          <tbody>
            <!-- Fila de datos para D.N. -->
            <tr>
              <td></td>
              <!-- Celda vacía para D.N. si queremos que los DN estén arriba -->
              <td></td>
              <!-- Celda vacía para el encabezado vertical -->
              <td v-for="(item, index) in flangeConversionData.data" :key="'td-dn-' + index">
                {{ item.dn }}
              </td>
            </tr>
          </tbody>
        </table>
      </div>

      <div class="variables-section">
        <h3>Variables del Diagrama</h3>
        <ul>
          <li>
            <b>D1:</b> Diámetro exterior del orificio del perno (Bolt Hole
            External Diameter).
          </li>
          <li>
            <b>D2:</b> Diámetro del círculo del perno (PCD - Pitch Circle
            Diameter).
          </li>
          <li>
            <b>D3:</b> Diámetro interior del orificio del perno (Bolt Hole
            Internal Diameter).
          </li>
          <li>
            <b>L1:</b> Longitud total del cuerpo del flange (Overall Flange
            Length).
          </li>
          <li>
            <b>L2:</b> Espesor del extremo de la brida (Flange End Thickness).
          </li>
          <li>
            <b>A:</b> Radio del filete del cubo (Hub Fillet Radius).
          </li>
          <li>
            <b>N:</b> Número de orificios para pernos (Number of Bolt Holes).
          </li>
          <li>
            <b>T:</b> Espesor mínimo de la pared del cubo en la base (Minimum
            Hub Wall Thickness at Base).
          </li>
        </ul>
        <p>
          *Nota: Estas son variables comunes. Por favor, identifica las
          variables exactas en tu diagrama para una descripción precisa.*
        </p>
      </div>
    </div>

    <!-- Columna Derecha: Solo la Imagen -->
    <div class="right-column">
      <div class="image-section">
        <!-- He cambiado el nombre de la imagen a "cartita.png" según tu última pista -->
        <img src="./assets/image/cartita.png" alt="Diagrama de un flange con dimensiones" />
      </div>
    </div>
  </div>
</template>

<script setup>
import flangeConversionData from './flangeData.json'; // Ajusta la ruta a tu JSON de conversión
</script>

<style scoped>
.main-container {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: flex-start;
  padding: 20px;
  background-color: whitesmoke;
  min-height: 100vh;
  gap: 30px;
  box-sizing: border-box;
}

.left-column,
.right-column {
  flex: 1;
  min-width: 350px;
  max-width: 48%;
  display: flex;
  flex-direction: column;
  align-items: center;
}

/* Estilos de la tabla */
.table-container {
  background-color: white;
  padding: 15px;
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  overflow-x: auto;
  width: 100%;
  margin-bottom: 30px;
}

h2 {
  text-align: center;
  margin-bottom: 15px;
  color: black;
  /* CAMBIO: Color de título a negro */
}

table {
  width: auto;
  border-collapse: collapse;
  margin: 0 auto;
  font-size: 0.9em;
  color: black;
  /* CAMBIO: Color general de texto de tabla a negro */
}

th,
td {
  border: 1px solid #ddd;
  padding: 8px 12px;
  text-align: center;
  white-space: nowrap;
}

th {
  background-color: #f2f2f2;
  font-weight: bold;
  color: black;
  /* Asegura que los encabezados también sean negros */
}

/* Estilos específicos para los encabezados de la primera columna de la tabla */
thead tr:first-child th:first-child {
  background-color: #e0e0e0;
}

/* Estilos para los encabezados de datos (Milimetros, Pulgadas) */
.data-header {
  background-color: #e9e9e9;
  font-weight: normal;
  color: black;
  /* Asegura que los encabezados de datos también sean negros */
}

thead th.vertical-header {
  background-color: #e0e0e0;
  color: black;
  /* CAMBIO: Color de encabezado vertical a negro */
  font-weight: bold;
  position: relative;
  padding: 0;
  height: 80px;
  width: 25px;
  vertical-align: middle;
}

.vertical-text {
  display: block;
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) rotate(-90deg);
  transform-origin: center center;
  width: max-content;
  white-space: nowrap;
  color: black;
  /* Asegura que el texto rotado sea negro */
}

/* Estilos para la imagen del diagrama */
.image-section {
  background-color: white;
  padding: 15px;
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
}

.image-section img {
  max-width: 100%;
  height: auto;
  border: none;
  box-shadow: none;
}

/* Estilos para la sección de variables */
.variables-section {
  background-color: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  width: 100%;
  text-align: left;
  margin-top: 30px;
  color: black;
  /* CAMBIO: Color general de texto de la sección de variables a negro */
}

.variables-section h3 {
  text-align: center;
  margin-bottom: 15px;
  color: black;
  /* CAMBIO: Color del título de variables a negro */
}

.variables-section ul {
  list-style-type: none;
  padding: 0;
  margin: 0;
}

.variables-section li {
  margin-bottom: 10px;
  line-height: 1.5;
  color: black;
  /* Asegura que los ítems de la lista sean negros */
}

.variables-section p {
  color: black;
  /* Asegura que el párrafo de nota sea negro */
}

/* Media Queries para pantallas pequeñas */
@media (max-width: 900px) {

  .left-column,
  .right-column {
    max-width: 100%;
    flex: none;
  }

  .table-container,
  .image-section,
  .variables-section {
    max-width: 100%;
  }
}
</style>