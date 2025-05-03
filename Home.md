Welcome to the Registro-diabetes- wiki!

<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Registro de Glucosa Inteligente</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        body {
            font-family: 'Arial', sans-serif;
            max-width: 800px;
            margin: 20px auto;
            padding: 20px;
            background-color: #f5f5f5;
        }
        .formulario {
            background: white;
            padding: 25px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        .input-group {
            margin-bottom: 15px;
        }
        input, textarea {
            width: 100%;
            padding: 8px;
            margin-top: 5px;
            border: 1px solid #ddd;
            border-radius: 4px;
        }
        button {
            background: #4CAF50;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
        button:hover {
            background: #45a049;
        }
        .registros {
            margin-top: 20px;
            background: white;
            padding: 20px;
            border-radius: 10px;
        }
        .grafica-container {
            background: white;
            padding: 20px;
            margin-top: 20px;
            border-radius: 10px;
        }
        .estadisticas {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin-top: 15px;
            padding: 15px;
            background: #e8f5e9;
            border-radius: 8px;
        }
        .estadistica-item {
            text-align: center;
            padding: 10px;
        }
        .rango-alto { color: #e53935; }
        .rango-bajo { color: #1e88e5; }
        .rango-ideal { color: #43a047; }
        .entrada {
            border-bottom: 1px solid #eee;
            padding: 10px 0;
        }
    </style>
</head>
<body>
    <!-- Formulario de Registro -->
    <div class="formulario">
        <h1>📋 Registro de Glucosa</h1>
        
        <div class="input-group">
            <label>Nivel de glucosa (mg/dL):</label>
            <input type="number" id="glucosa" required placeholder="Ej: 120">
        </div>

        <div class="input-group">
            <label>Unidades de insulina:</label>
            <input type="number" id="insulina" placeholder="Ej: 5">
        </div>

        <div class="input-group">
            <label>Notas:</label>
            <textarea id="notas" placeholder="Ej: Antes del desayuno"></textarea>
        </div>

        <button onclick="guardarRegistro()">Guardar Registro</button>
    </div>

    <!-- Historial de Registros -->
    <div class="registros">
        <h2>📅 Historial</h2>
        <div id="lista-registros"></div>
    </div>

    <!-- Gráfica y Estadísticas -->
    <div class="grafica-container">
        <h2>📈 Tendencia de Glucosa</h2>
        <canvas id="graficaGlucosa"></canvas>
        <div class="estadisticas" id="estadisticas"></div>
    </div>

    <script>
        // Almacenamiento y Datos
        let registros = JSON.parse(localStorage.getItem('registrosGlucosa')) || [];
        let grafica;

        // Función para guardar registros
        function guardarRegistro() {
            const glucosa = document.getElementById('glucosa').value;
            const insulina = document.getElementById('insulina').value || '0';
            const notas = document.getElementById('notas').value;

            if (!glucosa) {
                alert('Por favor ingresa tu nivel de glucosa.');
                return;
            }

            const registro = {
                fecha: new Date().toLocaleString(),
                glucosa: parseInt(glucosa),
                insulina: parseInt(insulina),
                notas: notas
            };

            registros.push(registro);
            localStorage.setItem('registrosGlucosa', JSON.stringify(registros));
            
            mostrarRegistros();
            actualizarGraficaYEstadisticas();
            limpiarFormulario();
        }

        // Mostrar historial
        function mostrarRegistros() {
            const contenedor = document.getElementById('lista-registros');
            contenedor.innerHTML = registros.map((reg, index) => `
                <div class="entrada">
                    <strong>${reg.fecha}</strong><br>
                    🩸 Glucosa: ${reg.glucosa} mg/dL<br>
                    💉 Insulina: ${reg.insulina} unidades<br>
                    📝 Notas: ${reg.notas || 'N/A'}
                </div>
            `).reverse().join('');
        }

        // Actualizar gráfica
        function actualizarGraficaYEstadisticas() {
            const ctx = document.getElementById('graficaGlucosa').getContext('2d');
            
            if (grafica) grafica.destroy();

            const fechas = registros.map(reg => reg.fecha);
            const valoresGlucosa = registros.map(reg => reg.glucosa);

            // Cálculos estadísticos
            const total = valoresGlucosa.length;
            const promedio = total > 0 ? (valoresGlucosa.reduce((a, b) => a + b, 0) / total) : 0; // Corrección aplicada
            const enRango = registros.filter(reg => reg.glucosa >= 70 && reg.glucosa <= 180).length;
            const porcentajeRango = total > 0 ? (enRango / total * 100) : 0;

            // Actualizar estadísticas
            document.getElementById('estadisticas').innerHTML = `
                <div class="estadistica-item">
                    <h3 class="rango-ideal">Promedio</h3>
                    <h2>${promedio.toFixed(1)} mg/dL</h2>
                </div>
                <div class="estadistica-item">
                    <h3 class="rango-ideal">Tiempo en rango</h3>
                    <h2>${porcentajeRango.toFixed(1)}%</h2>
                </div>
            `;

            // Crear gráfica
            grafica = new Chart(ctx, {
                type: 'line',
                data: {
                    labels: fechas,
                    datasets: [{
                        label: 'Nivel de Glucosa',
                        data: valoresGlucosa,
                        borderColor: '#2e7d32',
                        backgroundColor: 'rgba(46, 125, 50, 0.1)',
                        tension: 0.3,
                        pointBackgroundColor: valoresGlucosa.map(valor => 
                            valor < 70 ? '#1e88e5' : valor > 180 ? '#e53935' : '#43a047')
                    }]
                },
                options: {
                    responsive: true,
                    scales: {
                        y: {
                            beginAtZero: false,
                            title: { text: 'mg/dL', display: true }
                        }
                    },
                    plugins: {
                        annotation: {
                            annotations: {
                                lineaBaja: {
                                    type: 'line',
                                    yMin: 70,
                                    yMax: 70,
                                    borderColor: '#1e88e5',
                                    borderDash: [5, 5]
                                },
                                lineaAlta: {
                                    type: 'line',
                                    yMin: 180,
                                    yMax: 180,
                                    borderColor: '#e53935',
                                    borderDash: [5, 5]
                                }
                            }
                        }
                    }
                }
            });
        }

        // Limpiar campos
        function limpiarFormulario() {
            document.getElementById('glucosa').value = '';
            document.getElementById('insulina').value = '';
            document.getElementById('notas').value = '';
        }

        // Inicializar
        mostrarRegistros();
        actualizarGraficaYEstadisticas();
    </script>
</body>
</html>