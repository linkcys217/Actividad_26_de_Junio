# Integración_Datos.md

## Parte 1: Evaluación Conceptual y Buenas Prácticas

### Tabla Comparativa de Formatos Masivos

| Formato | Ventajas | Desventajas |
| :--- | :--- | :--- |
| **CSV** | - Consumo minimo de almacenamiento.<br>- Lectura y procesamiento extremadamente rapido.<br>- Estructura simple y universal. | - Carece de metadatos o tipado nativo.<br>- No soporta estructuras jerárquicas complejas.<br>- Propenso a errores por caracteres de separación. |
| **XML** | - Estructura jerarquica y altamente organizada.<br>- Permite validacion estricta mediante esquemas (XSD).<br>- Excelente soporte para metadatos. | - Alta redundancia de datos (archivos muy pesados).<br>- Mayor consumo de memoria y CPU para su análisis.<br>- Sintaxis más compleja y verbosa. |

---

### 1. Diferenciación de Procesos (System.Text.Json)
* **Serializacion:** Es el proceso tecnico de transformar un objeto en memoria de C# (un objeto fuertemente tipado) en una cadena de texto en formato JSON (`JsonSerializer.Serialize`). Esto permite el transporte o almacenamiento del estado del objeto.
* **Deserializacion:** Es el proceso inverso, donde se toma una cadena de texto en formato JSON y se reconstruye como un objeto estructurado en memoria dentro de C# (`JsonSerializer.Deserialize`), permitiendo manipular nuevamente sus propiedades de forma nativa.

---

### 2. El Antipatron del Rendimiento (Problema N+1 y Batching)
El antipatron **"N+1"** ocurre durante la lectura de un archivo masivo cuando, por cada registro leido de la fuente (1 consulta principal), el sistema ejecuta de manera individual una petición o inserción separada a la base de datos (N consultas secundarias). Si el archivo contiene 10,000 filas, se realizarán 10,001 interacciones con el servidor de base de datos, destruyendo el rendimiento por la latencia de red.

**Estrategia de Optimizacion (Batching):** consiste en agrupar los registros mapeados en una coleccion en memoria intermedia (un lote o *batch*) durante el ciclo de lectura del archivo masivo. En lugar de guardar uno por uno, se realiza una única operación masiva de insercion (`AddRange`) y se consolida todo en una sola llamada de persistencia (`SaveChangesAsync`), reduciendo drasticamente los viajes de ida y vuelta al servidor de datos.

---

## Parte 2: Implementación Practica en C#

### Desafío 1: Consumo de Endpoints y Deserializacion

```csharp
using System;
using System.Net.Http;
using System.Text.Json;
using System.Threading.Tasks;

public class AlumnoService
{
    private readonly HttpClient _httpClient;

    public AlumnoService(HttpClient httpClient)
    {
        _httpClient = httpClient;
    }

    public async Task<Alumno?> ObtenerAlumnoAsync()
    {
        string url = "https://usac.edu";

        try
        {
            // Realizar petición segura GET
            HttpResponseMessage response = await _httpClient.GetAsync(url);
            
            // Validar codigo de estado (lanza HttpRequestException si no es exitoso 2xx)
            response.EnsureSuccessStatusCode();

            // Leer el payload JSON de la respuesta
            string jsonResponse = await response.Content.ReadAsStringAsync();

            // Configurar opciones de deserialización solicitadas
            var options = new JsonSerializerOptions
            {
                PropertyNameCaseInsensitive = true
            };

            // Deserializar el payload JSON al objeto Alumno
            Alumno? alumno = JsonSerializer.Deserialize<Alumno>(jsonResponse, options);
            return alumno;
        }
        catch (HttpRequestException httpEx)
        {
            Console.WriteLine(\$"Error de comunicacion HTTP: {httpEx.Message}");
            throw;
        }
        catch (JsonException jsonEx)
        {
            Console.WriteLine(\$"Error al procesar el formato JSON: {jsonEx.Message}");
            throw;
        }
        catch (Exception ex)
        {
            Console.WriteLine(\$"Error inesperado: {ex.Message}");
            throw;
        }
    }
}

// Clase de entidad ejemplo para el mapeo
public class Alumno
{
    public int Id { get; set; }
    public string Carnet { get; set; } = string.Empty;
    public string Nombre { get; set; } = string.Empty;
}
```

---

### Desafio 2: Endpoint para Carga Masiva CSV

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using System;
using System.Collections.Generic;
using System.IO;
using System.Threading.Tasks;

[ApiController]
[Route("api/[controller]")]
public class ControlAcademicoController : ControllerBase
{
    private readonly DbContext _context; // Reemplazar por tu AppDbContext real

    public ControlAcademicoController(DbContext context)
    {
        _context = context;
    }

    [HttpPost("carga-masiva-csv")]
    public async Task<IActionResult> CargarMasivaCsv(IFormFile archivo)
    {
        if (archivo == null || archivo.Length == 0)
        {
            return BadRequest("El archivo no es valido o esta vacio.");
        }

        // Lista intermedia para almacenar los registros mapeados en memoria (Batching)
        var alumnosPorLote = new List<Alumno>();

        try
        {
            // Utilizar StreamReader para procesar el archivo linea por linea de forma asincrona
            using (var stream = archivo.OpenReadStream())
            using (var reader = new StreamReader(stream))
            {
                string? linea;
                
                // Opcional: Saltar la línea de encabezados si el CSV los incluye
                // await reader.ReadLineAsync();

                while ((linea = await reader.ReadLineAsync()) != null)
                {
                    if (string.IsNullOrWhiteSpace(linea)) continue;

                    // Mapear linea CSV (ejemplo simple asumiendo separacion por comas: Carnet,Nombre)
                    string[] columnas = linea.Split(',');
                    if (columnas.Length >= 2)
                    {
                        var nuevoAlumno = new Alumno
                        {
                            Carnet = columnas[0].Trim(),
                            Nombre = columnas[1].Trim()
                        };
                        
                        alumnosPorLote.Add(nuevoAlumno);
                    }
                }
            }

            // Realizar insercion completa en la base de datos en un solo bloque por lotes
            if (alumnosPorLote.Count > 0)
            {
                await _context.Set<Alumno>().AddRangeAsync(alumnosPorLote);
                await _context.SaveChangesAsync(); // Una única llamada al finalizar el ciclo
            }

            return Ok(new { Mensaje = \$"Carga masiva exitosa. Registros procesados: {alumnosPorLote.Count}" });
        }
        catch (Exception ex)
        {
            return StatusCode(500, \$"Error interno durante la carga masiva: {ex.Message}");
        }
    }
}
```

---

## Parte 3: Referencias Bibliograficas

* Facultad de Ingeniería, USAC. (2026). *Sesión 20: Integración de Datos. Consumo de APIs Externas y Carga Masiva (CSV/XML)*. Laboratorio del curso Introducción a la Programación y Computación 2. Guatemala.
